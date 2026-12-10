<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen && inventoryItem" class="modal-overlay" @click="close">
        <div class="modal-container" @click.stop>
          <div class="modal-header">
            <h3 class="modal-title">Inventory Item Details</h3>
            <button class="close-button" @click="close">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <path d="M15 5L5 15M5 5L15 15" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>

          <div class="modal-body">
            <div class="item-header">
              <div class="item-icon" :class="getStockIconClass()">
                <svg width="48" height="48" viewBox="0 0 48 48" fill="none">
                  <rect x="8" y="12" width="32" height="28" rx="2" stroke="currentColor" stroke-width="2.5"/>
                  <path d="M16 8V16M32 8V16M8 20H40" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"/>
                  <path d="M16 28H32M16 34H24" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"/>
                </svg>
              </div>
              <div class="item-title-section">
                <h4 class="item-name">{{ translateProductName(inventoryItem.name) }}</h4>
                <div class="item-sku">SKU: {{ inventoryItem.sku }}</div>
              </div>
              <span class="stock-badge" :class="getStockStatusClass()">
                {{ getStockStatus() }}
              </span>
            </div>

            <div class="stock-summary">
              <div class="summary-card primary">
                <div class="summary-label">Quantity on Hand</div>
                <div class="summary-value">{{ inventoryItem.quantity_on_hand }} units</div>
              </div>
              <div class="summary-card" :class="getSummaryCardClass()">
                <div class="summary-label">Stock Level</div>
                <div class="summary-value">{{ stockPercentage }}%</div>
                <div class="summary-subtitle">vs. reorder point</div>
              </div>
            </div>

            <div class="info-grid">
              <div class="info-item">
                <div class="info-label">Category</div>
                <div class="info-value">{{ inventoryItem.category }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Location</div>
                <div class="info-value">{{ inventoryItem.location }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Reorder Point</div>
                <div class="info-value">{{ inventoryItem.reorder_point }} units</div>
              </div>

              <div class="info-item">
                <div class="info-label">Units Remaining</div>
                <div class="info-value">
                  <span :style="{ color: inventoryItem.quantity_on_hand <= inventoryItem.reorder_point ? 'var(--ds-danger)' : 'var(--ds-success)' }">
                    {{ inventoryItem.quantity_on_hand - inventoryItem.reorder_point }} units
                  </span>
                </div>
              </div>

              <div class="info-item">
                <div class="info-label">Unit Cost</div>
                <div class="info-value">{{ currencySymbol }}{{ inventoryItem.unit_cost.toFixed(2) }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Total Value</div>
                <div class="info-value total-value">
                  {{ currencySymbol }}{{ totalValue.toLocaleString(undefined, {minimumFractionDigits: 2, maximumFractionDigits: 2}) }}
                </div>
              </div>

              <div class="info-item">
                <div class="info-label">Warehouse</div>
                <div class="info-value">{{ translateWarehouse(inventoryItem.location) }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Status</div>
                <div class="info-value">
                  <span :class="['badge', getStockStatusClass()]">
                    {{ getStockStatus() }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <div class="modal-footer">
            <button class="btn-secondary" @click="close">Close</button>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { computed } from 'vue'
import { useI18n } from '../composables/useI18n'

const { currentCurrency, translateProductName, translateWarehouse } = useI18n()

const currencySymbol = computed(() => {
  return currentCurrency.value === 'JPY' ? '¥' : '$'
})

const props = defineProps({
  isOpen: {
    type: Boolean,
    default: false
  },
  inventoryItem: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['close'])

const totalValue = computed(() => {
  if (!props.inventoryItem) return 0
  return props.inventoryItem.quantity_on_hand * props.inventoryItem.unit_cost
})

const stockPercentage = computed(() => {
  if (!props.inventoryItem || props.inventoryItem.reorder_point === 0) return 0
  return Math.round((props.inventoryItem.quantity_on_hand / props.inventoryItem.reorder_point) * 100)
})

const close = () => {
  emit('close')
}

const getStockStatus = () => {
  if (!props.inventoryItem) return 'Unknown'
  if (props.inventoryItem.quantity_on_hand <= props.inventoryItem.reorder_point) {
    return 'Low Stock'
  } else if (props.inventoryItem.quantity_on_hand <= props.inventoryItem.reorder_point * 1.5) {
    return 'Adequate'
  } else {
    return 'In Stock'
  }
}

const getStockStatusClass = () => {
  const status = getStockStatus()
  if (status === 'Low Stock') return 'danger'
  if (status === 'Adequate') return 'warning'
  return 'success'
}

const getStockIconClass = () => {
  const status = getStockStatus()
  if (status === 'Low Stock') return 'danger-icon'
  if (status === 'Adequate') return 'warning-icon'
  return 'success-icon'
}

const getSummaryCardClass = () => {
  const status = getStockStatus()
  if (status === 'Low Stock') return 'danger-card'
  if (status === 'Adequate') return 'warning-card'
  return 'success-card'
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: var(--ds-overlay);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: var(--ds-space-4);
  font-family: var(--ds-font);
}

.modal-container {
  background: var(--ds-surface);
  border: 1px solid var(--ds-border);
  border-radius: var(--ds-radius-lg);
  box-shadow: var(--ds-shadow-lg);
  color: var(--ds-text);
  width: 100%;
  max-height: 90vh;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--ds-space-5) var(--ds-space-6);
  border-bottom: 1px solid var(--ds-border);
}

.modal-title {
  margin: 0;
  font-size: var(--ds-text-lg);
  font-weight: 600;
  color: var(--ds-heading);
}

.close-button {
  background: transparent;
  border: none;
  color: var(--ds-text-muted);
  cursor: pointer;
  width: 32px;
  height: 32px;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--ds-radius-md);
  transition: background var(--ds-transition), color var(--ds-transition);
}

.close-button:hover {
  background: var(--ds-surface-raised);
  color: var(--ds-text);
}

.close-button:focus-visible {
  outline: none;
  box-shadow: var(--ds-ring);
}

.modal-body {
  flex: 1;
  overflow-y: auto;
  padding: var(--ds-space-6);
}

.modal-footer {
  padding: var(--ds-space-4) var(--ds-space-6);
  border-top: 1px solid var(--ds-border);
  background: var(--ds-surface-muted);
  display: flex;
  justify-content: flex-end;
  gap: var(--ds-space-3);
}

.btn-secondary {
  height: var(--ds-control-height);
  padding: 0 var(--ds-space-4);
  background: var(--ds-surface);
  border: 1px solid var(--ds-border-strong);
  border-radius: var(--ds-radius-md);
  color: var(--ds-text);
  font-family: var(--ds-font);
  font-weight: 500;
  font-size: var(--ds-text-sm);
  cursor: pointer;
  transition: background var(--ds-transition), box-shadow var(--ds-transition);
}

.btn-secondary:hover {
  background: var(--ds-surface-raised);
}

.btn-secondary:focus-visible {
  outline: none;
  box-shadow: var(--ds-ring);
}

/* Modal transition animations */
@media (prefers-reduced-motion: no-preference) {
  .modal-enter-active,
  .modal-leave-active {
    transition: opacity 0.2s ease;
  }

  .modal-enter-active .modal-container,
  .modal-leave-active .modal-container {
    transition: transform 0.2s ease;
  }
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-from .modal-container,
.modal-leave-to .modal-container {
  transform: scale(0.98);
}

.modal-container { max-width: 700px; }

.item-header {
  display: flex;
  align-items: center;
  gap: var(--ds-space-4);
  padding-bottom: var(--ds-space-6);
  border-bottom: 1px solid var(--ds-border);
  margin-bottom: var(--ds-space-6);
}

.item-icon {
  width: 64px;
  height: 64px;
  border-radius: var(--ds-radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  background: var(--ds-info-soft);
  color: var(--ds-info);
}

.item-title-section {
  flex: 1;
  min-width: 0;
}

.item-name {
  font-size: var(--ds-text-lg);
  font-weight: 600;
  color: var(--ds-text);
  margin: 0 0 var(--ds-space-1) 0;
}

.item-sku {
  font-size: var(--ds-text-sm);
  color: var(--ds-text-muted);
}

.item-name {
  font-size: var(--ds-text-lg);
  font-weight: 600;
  color: var(--ds-text);
  margin: 0 0 var(--ds-space-1) 0;
}

.item-sku {
  font-size: var(--ds-text-sm);
  color: var(--ds-text-muted);
}

.item-icon.success-icon { background: var(--ds-success-soft); color: var(--ds-success); }
.item-icon.warning-icon { background: var(--ds-warning-soft); color: var(--ds-warning); }
.item-icon.danger-icon { background: var(--ds-danger-soft); color: var(--ds-danger); }

.badge,
.priority-badge,
.stock-badge {
  display: inline-block;
  padding: 2px var(--ds-space-2);
  border: none;
  border-radius: var(--ds-radius-full);
  font-size: var(--ds-text-xs);
  font-weight: 500;
  line-height: 1.5;
  flex-shrink: 0;
  white-space: nowrap;
}
.stock-badge.success { background: var(--ds-success-soft); color: var(--ds-success); }
.badge.success { background: var(--ds-success-soft); color: var(--ds-success); }
.stock-badge.warning { background: var(--ds-warning-soft); color: var(--ds-warning); }
.badge.warning { background: var(--ds-warning-soft); color: var(--ds-warning); }
.stock-badge.danger { background: var(--ds-danger-soft); color: var(--ds-danger); }
.badge.danger { background: var(--ds-danger-soft); color: var(--ds-danger); }

.stock-summary {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--ds-space-4);
  margin-bottom: var(--ds-space-6);
}

.summary-card {
  padding: var(--ds-space-4);
  border-radius: var(--ds-radius-md);
  border: 1px solid var(--ds-border);
  background: var(--ds-surface-muted);
}

.summary-label {
  font-size: var(--ds-text-xs);
  font-weight: 500;
  color: var(--ds-text-muted);
  margin-bottom: var(--ds-space-1);
}

.summary-value {
  font-size: var(--ds-text-xl);
  font-variant-numeric: tabular-nums;
  font-weight: 600;
  color: var(--ds-text);
}

.summary-card.primary { background: var(--ds-data-soft); border-color: var(--ds-data-soft); }
.summary-card.primary .summary-value { color: var(--ds-data); }
.summary-card.success-card { background: var(--ds-success-soft); border-color: var(--ds-success-soft); }
.summary-card.warning-card { background: var(--ds-warning-soft); border-color: var(--ds-warning-soft); }
.summary-card.danger-card { background: var(--ds-danger-soft); border-color: var(--ds-danger-soft); }
.summary-card.success-card .summary-value { color: var(--ds-success); }
.summary-card.warning-card .summary-value { color: var(--ds-warning); }
.summary-card.danger-card .summary-value { color: var(--ds-danger); }

.summary-subtitle {
  font-size: var(--ds-text-xs);
  color: var(--ds-text-muted);
  margin-top: var(--ds-space-1);
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--ds-space-4);
}

.info-item {
  display: flex;
  flex-direction: column;
  gap: var(--ds-space-1);
  padding: var(--ds-space-4);
  background: var(--ds-surface-muted);
  border: 1px solid var(--ds-border);
  border-radius: var(--ds-radius-md);
}

.info-label {
  font-size: var(--ds-text-xs);
  font-weight: 500;
  color: var(--ds-text-muted);
}

.info-value {
  font-size: var(--ds-text-base);
  color: var(--ds-text);
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

.info-value.total-value {
  font-size: var(--ds-text-lg);
  color: var(--ds-data);
}
</style>
