<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Allocate budget and place demand-driven restocking orders.</p>
    </div>

    <!-- Success Banner -->
    <div v-if="successMessage" class="success-banner">
      {{ successMessage }}
    </div>

    <!-- Budget Slider Card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Available Budget</h3>
      </div>
      <div class="budget-section">
        <div class="budget-display">
          <span class="budget-value">{{ formatCurrency(budget) }}</span>
        </div>
        <input
          type="range"
          class="budget-slider"
          min="0"
          max="100000"
          step="1000"
          v-model.number="budget"
        />
        <div class="budget-scale">
          <span>$0</span>
          <span>$25,000</span>
          <span>$50,000</span>
          <span>$75,000</span>
          <span>$100,000</span>
        </div>
        <div class="budget-summary">
          Using {{ formatCurrency(budgetConsumed) }} of {{ formatCurrency(budget) }}
          <span v-if="budget > 0">({{ Math.round((budgetConsumed / budget) * 100) }}%)</span>
          <span v-else>(0%)</span>
        </div>
      </div>
    </div>

    <!-- Recommendations Table Card -->
    <div class="card">
      <div class="card-header">
        <div>
          <h3 class="card-title">Recommended Restocking</h3>
          <p class="card-subtitle">Items selected based on demand forecast within your budget.</p>
        </div>
      </div>

      <div v-if="forecastLoading" class="loading">Loading demand forecasts...</div>
      <div v-else-if="forecastError" class="error">{{ forecastError }}</div>
      <div v-else>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th class="col-check"></th>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Suggested Qty</th>
                <th>Unit Cost</th>
                <th>Line Total</th>
                <th>Lead Time</th>
                <th>Est. Delivery</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in sortedForecasts"
                :key="item.id"
                :class="{ 'row-selected': selectedSkus.has(item.item_sku) }"
              >
                <td class="col-check">
                  <input
                    type="checkbox"
                    :checked="selectedSkus.has(item.item_sku)"
                    @change="toggleItem(item)"
                  />
                </td>
                <td><code class="sku">{{ item.item_sku }}</code></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.suggested_restock_qty.toLocaleString() }}</td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td><strong>{{ formatCurrency(item.suggested_restock_qty * item.unit_cost) }}</strong></td>
                <td>{{ item.lead_time_days }} days</td>
                <td>{{ estimatedDelivery(item.lead_time_days) }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="order-footer">
          <div class="order-summary" v-if="selectedSkus.size > 0">
            {{ selectedSkus.size }} item(s) selected &mdash; Total: <strong>{{ formatCurrency(budgetConsumed) }}</strong>
          </div>
          <div class="order-summary" v-else>
            No items selected.
          </div>
          <button
            class="btn-primary"
            :disabled="selectedSkus.size === 0 || placing"
            @click="placeOrder"
          >
            {{ placing ? 'Placing Order...' : 'Place Order' }}
          </button>
        </div>

        <div v-if="placeError" class="error" style="margin-top: 1rem;">{{ placeError }}</div>
      </div>
    </div>

    <!-- Submitted Restocking Orders Card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Submitted Restocking Orders</h3>
      </div>

      <div v-if="ordersLoading" class="loading">Loading submitted orders...</div>
      <div v-else-if="ordersError" class="error">{{ ordersError }}</div>
      <div v-else-if="restockingOrders.length === 0" class="empty-state">
        No restocking orders submitted yet.
      </div>
      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th>Order #</th>
              <th>Order Date</th>
              <th>Items</th>
              <th>Total Cost</th>
              <th>Est. Delivery</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="order in restockingOrders" :key="order.id">
              <td><strong>{{ order.order_number }}</strong></td>
              <td>{{ formatDate(order.order_date) }}</td>
              <td>{{ order.items.length }}</td>
              <td><strong>{{ formatCurrency(order.total_cost) }}</strong></td>
              <td>{{ formatDate(order.estimated_delivery) }}</td>
              <td><span class="badge info">{{ order.status }}</span></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(25000)
    const forecasts = ref([])
    const forecastLoading = ref(false)
    const forecastError = ref(null)

    const restockingOrders = ref([])
    const ordersLoading = ref(false)
    const ordersError = ref(null)

    // Skus of items the user has manually checked/unchecked
    // We track the full set of currently selected skus
    const selectedSkus = ref(new Set())

    const placing = ref(false)
    const placeError = ref(null)
    const successMessage = ref(null)

    // Sort: increasing trend first, then stable, then decreasing
    const trendOrder = { increasing: 0, stable: 1, decreasing: 2 }

    const sortedForecasts = computed(() => {
      return [...forecasts.value].sort((a, b) => {
        const ta = trendOrder[a.trend] ?? 1
        const tb = trendOrder[b.trend] ?? 1
        return ta - tb
      })
    })

    // Greedy auto-selection based on current budget
    const autoSelect = () => {
      const newSelected = new Set()
      let remaining = budget.value

      for (const item of sortedForecasts.value) {
        const lineTotal = item.suggested_restock_qty * item.unit_cost
        if (lineTotal <= remaining) {
          newSelected.add(item.item_sku)
          remaining -= lineTotal
        }
      }
      selectedSkus.value = newSelected
    }

    // Total cost of selected items
    const budgetConsumed = computed(() => {
      return sortedForecasts.value
        .filter(item => selectedSkus.value.has(item.item_sku))
        .reduce((sum, item) => sum + item.suggested_restock_qty * item.unit_cost, 0)
    })

    // Re-run auto-selection when budget changes
    watch(budget, () => {
      autoSelect()
    })

    const toggleItem = (item) => {
      const newSet = new Set(selectedSkus.value)
      if (newSet.has(item.item_sku)) {
        newSet.delete(item.item_sku)
      } else {
        newSet.add(item.item_sku)
      }
      selectedSkus.value = newSet
    }

    const formatCurrency = (value) => {
      return '$' + Number(value).toLocaleString('en-US', { minimumFractionDigits: 0, maximumFractionDigits: 0 })
    }

    const formatDate = (dateString) => {
      const d = new Date(dateString)
      if (isNaN(d.getTime())) return dateString
      return d.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
    }

    const estimatedDelivery = (leadTimeDays) => {
      const d = new Date()
      d.setDate(d.getDate() + leadTimeDays)
      return d.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
    }

    const loadForecasts = async () => {
      forecastLoading.value = true
      forecastError.value = null
      try {
        forecasts.value = await api.getDemandForecasts()
        // Auto-select after forecasts load
        autoSelect()
      } catch (err) {
        forecastError.value = 'Failed to load demand forecasts.'
        console.error(err)
      } finally {
        forecastLoading.value = false
      }
    }

    const loadRestockingOrders = async () => {
      ordersLoading.value = true
      ordersError.value = null
      try {
        restockingOrders.value = await api.getRestockingOrders()
      } catch (err) {
        ordersError.value = 'Failed to load restocking orders.'
        console.error(err)
      } finally {
        ordersLoading.value = false
      }
    }

    const placeOrder = async () => {
      if (selectedSkus.value.size === 0 || placing.value) return

      placing.value = true
      placeError.value = null
      successMessage.value = null

      const selectedItems = sortedForecasts.value
        .filter(item => selectedSkus.value.has(item.item_sku))
        .map(item => ({
          sku: item.item_sku,
          name: item.item_name,
          quantity: item.suggested_restock_qty,
          unit_cost: item.unit_cost,
          lead_time_days: item.lead_time_days
        }))

      try {
        const result = await api.placeRestockingOrder({ items: selectedItems })
        successMessage.value = `Restocking order ${result.order_number} placed successfully. Estimated delivery: ${formatDate(result.estimated_delivery)}`
        // Reset selections and reload orders
        selectedSkus.value = new Set()
        await loadRestockingOrders()
        // Auto-dismiss success message after 8 seconds
        setTimeout(() => { successMessage.value = null }, 8000)
      } catch (err) {
        placeError.value = 'Failed to place restocking order. Please try again.'
        console.error(err)
      } finally {
        placing.value = false
      }
    }

    onMounted(() => {
      loadForecasts()
      loadRestockingOrders()
    })

    return {
      budget,
      forecasts,
      sortedForecasts,
      forecastLoading,
      forecastError,
      restockingOrders,
      ordersLoading,
      ordersError,
      selectedSkus,
      budgetConsumed,
      placing,
      placeError,
      successMessage,
      toggleItem,
      formatCurrency,
      formatDate,
      estimatedDelivery,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 2rem;
}

.page-header {
  margin-bottom: 1.5rem;
}

.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.375rem;
  letter-spacing: -0.025em;
}

.page-header p {
  color: #64748b;
  font-size: 0.938rem;
}

/* Success Banner */
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
  font-weight: 500;
}

/* Budget Section */
.budget-section {
  padding: 0.5rem 0;
}

.budget-display {
  margin-bottom: 1rem;
}

.budget-value {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
  margin-bottom: 0.5rem;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.budget-scale {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-bottom: 0.875rem;
}

.budget-summary {
  font-size: 0.875rem;
  color: #475569;
}

/* Card subtitle */
.card-subtitle {
  font-size: 0.813rem;
  color: #64748b;
  margin-top: 0.25rem;
}

/* SKU code */
.sku {
  font-family: 'Courier New', Courier, monospace;
  font-size: 0.813rem;
  background: #f1f5f9;
  padding: 0.125rem 0.375rem;
  border-radius: 4px;
  color: #334155;
}

/* Row highlight when selected */
.row-selected {
  background: #eff6ff;
}

/* Order footer */
.order-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1.25rem;
  padding-top: 1rem;
  border-top: 1px solid #e2e8f0;
}

.order-summary {
  font-size: 0.875rem;
  color: #475569;
}

/* Primary button */
.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.625rem 1.5rem;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #93c5fd;
  cursor: not-allowed;
}

/* Empty state */
.empty-state {
  text-align: center;
  padding: 2rem;
  color: #64748b;
  font-size: 0.938rem;
}

/* Checkbox column */
.col-check {
  width: 40px;
  text-align: center;
}

.col-check input[type="checkbox"] {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #2563eb;
}
</style>
