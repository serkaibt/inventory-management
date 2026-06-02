<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Recommendations</h2>
      <p>Set a budget and get prioritized restocking recommendations based on current inventory levels and demand.</p>
    </div>

    <!-- Success banner, auto-dismisses after 5s -->
    <div v-if="successMessage" class="banner success-banner">
      {{ successMessage }}
    </div>

    <!-- Error banner -->
    <div v-if="submitError" class="banner error-banner">
      {{ submitError }}
    </div>

    <!-- Budget control card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Budget</h3>
      </div>

      <div class="budget-section">
        <div class="budget-display">${{ budget.toLocaleString() }}</div>

        <input
          type="range"
          class="budget-slider"
          :min="0"
          :max="500000"
          :step="5000"
          :value="budget"
          @input="onSliderInput"
        />

        <!-- Budget utilisation bar -->
        <div class="utilisation-track">
          <div
            class="utilisation-fill"
            :style="{ width: utilisationPct + '%' }"
          ></div>
        </div>
        <div class="utilisation-labels">
          <span class="muted">Budget used: <strong>${{ totalCost.toLocaleString() }}</strong></span>
          <span class="muted">Remaining: <strong>${{ budgetRemaining.toLocaleString() }}</strong></span>
        </div>
      </div>
    </div>

    <!-- Recommendations table card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Recommended Items</h3>
        <span v-if="!loading && items.length" class="muted item-count">{{ items.length }} items</span>
      </div>

      <div v-if="loading" class="loading">Calculating recommendations...</div>
      <div v-else-if="!items.length" class="loading">No restocking needed within this budget.</div>
      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th>Item Name</th>
              <th>SKU</th>
              <th>Category</th>
              <th>Warehouse</th>
              <th>In Stock</th>
              <th>Reorder Point</th>
              <th>Unit Cost</th>
              <th>Rec. Qty</th>
              <th>Est. Cost</th>
              <th>Lead Time</th>
              <th>Urgency</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="(item, index) in items"
              :key="item.sku"
              :class="{ 'row-alt': index % 2 !== 0 }"
            >
              <td>{{ item.name }}</td>
              <td class="muted mono">{{ item.sku }}</td>
              <td>{{ item.category }}</td>
              <td>{{ item.warehouse }}</td>
              <td>{{ item.qty_on_hand }}</td>
              <td>{{ item.reorder_point }}</td>
              <td>${{ item.unit_cost.toFixed(2) }}</td>
              <td><strong>{{ item.recommended_qty }}</strong></td>
              <td><strong>{{ formatCurrency(item.estimated_cost) }}</strong></td>
              <td class="muted">{{ item.lead_time_days }} days</td>
              <td>
                <span v-if="item.urgency === 2" class="badge danger">Critical</span>
                <span v-else-if="item.urgency === 1" class="badge warning">High</span>
                <span v-else class="badge info">Normal</span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Sticky footer — only visible when items exist -->
    <div v-if="items.length" class="sticky-footer">
      <span class="footer-summary">
        {{ items.length }} items &middot; {{ formatCurrency(totalCost) }} total
      </span>
      <button
        class="place-order-btn"
        :disabled="!items.length || submitting"
        @click="placeOrder"
      >
        {{ submitting ? 'Placing Order...' : 'Place Order' }}
      </button>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(100000)
    const items = ref([])
    const loading = ref(false)
    const submitting = ref(false)
    const successMessage = ref(null)
    const submitError = ref(null)

    // Raw totals returned by the API
    const totalCost = ref(0)
    const budgetRemaining = ref(0)

    // Debounce handle for the slider
    let debounceTimer = null

    // Percentage of budget consumed, capped at 100 for the bar width
    const utilisationPct = computed(() => {
      if (!budget.value) return 0
      return Math.min((totalCost.value / budget.value) * 100, 100)
    })

    const formatCurrency = (value) => {
      return '$' + value.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 })
    }

    const fetchRecommendations = async () => {
      loading.value = true
      submitError.value = null
      try {
        const response = await api.getRestockingRecommendations(budget.value)
        items.value = response.items
        totalCost.value = response.total_recommended_cost
        budgetRemaining.value = response.budget_remaining
      } catch (err) {
        submitError.value = 'Failed to load recommendations. Please try again.'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    // Debounce slider: wait 400ms after the user stops dragging before calling API
    const onSliderInput = (event) => {
      budget.value = Number(event.target.value)
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(() => {
        fetchRecommendations()
      }, 400)
    }

    const placeOrder = async () => {
      submitting.value = true
      submitError.value = null
      try {
        const payload = {
          budget: budget.value,
          items: items.value.map((item) => ({
            sku: item.sku,
            name: item.name,
            category: item.category,
            warehouse: item.warehouse,
            quantity: item.recommended_qty,
            unit_cost: item.unit_cost
          }))
        }
        const order = await api.submitRestockingOrder(payload)

        // Format the expected delivery date for the banner
        const deliveryDate = order.expected_delivery
          ? new Date(order.expected_delivery).toLocaleDateString('en-US', {
              year: 'numeric', month: 'short', day: 'numeric'
            })
          : 'TBD'

        successMessage.value = `Restocking order ${order.id} placed successfully. Expected delivery: ${deliveryDate}`

        // Auto-dismiss after 5 seconds
        setTimeout(() => {
          successMessage.value = null
        }, 5000)

        // Refresh recommendations with the same budget
        await fetchRecommendations()
      } catch (err) {
        submitError.value = 'Failed to submit order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => {
      fetchRecommendations()
    })

    return {
      budget,
      items,
      loading,
      submitting,
      successMessage,
      submitError,
      totalCost,
      budgetRemaining,
      utilisationPct,
      formatCurrency,
      onSliderInput,
      placeOrder
    }
  }
}
</script>

<style scoped>
/* ---- Banner alerts ---- */
.banner {
  padding: 0.875rem 1.25rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 500;
  margin-bottom: 1rem;
}

.success-banner {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #6ee7b7;
}

.error-banner {
  background: #fef2f2;
  color: #991b1b;
  border: 1px solid #fecaca;
}

/* ---- Budget section ---- */
.budget-section {
  padding: 0.5rem 0 0.25rem;
}

.budget-display {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  margin-bottom: 0.75rem;
}

/* Full-width slider with primary blue accent */
.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  cursor: pointer;
  margin-bottom: 0.875rem;
  height: 6px;
}

/* Utilisation bar */
.utilisation-track {
  width: 100%;
  height: 8px;
  background: #e2e8f0;
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 0.5rem;
}

.utilisation-fill {
  height: 100%;
  background: #2563eb;
  border-radius: 4px;
  transition: width 0.3s ease;
}

.utilisation-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.875rem;
}

/* ---- Table helpers ---- */
.muted {
  color: #64748b;
}

.mono {
  font-family: 'SFMono-Regular', Consolas, monospace;
  font-size: 0.813rem;
}

/* Alternating row stripe */
.row-alt {
  background: #f8fafc;
}

.item-count {
  font-size: 0.875rem;
}

/* ---- Sticky footer ---- */
.sticky-footer {
  position: fixed;
  bottom: 0;
  left: var(--sidebar-width);
  right: 0;
  background: white;
  border-top: 1px solid #e2e8f0;
  padding: 1rem 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  z-index: 50;
  box-shadow: 0 -2px 8px rgba(0, 0, 0, 0.06);
}

.footer-summary {
  font-size: 0.938rem;
  color: #334155;
  font-weight: 500;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.625rem 1.5rem;
  font-weight: 600;
  font-size: 0.938rem;
  cursor: pointer;
  transition: background 0.2s ease;
  font-family: inherit;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

/* Add bottom padding so sticky footer doesn't overlap table content */
.restocking {
  padding-bottom: 5rem;
}
</style>
