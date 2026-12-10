<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen && product" class="modal-overlay" @click="close">
        <div class="modal-container" @click.stop>
          <div class="modal-header">
            <h3 class="modal-title">Product Details</h3>
            <button class="close-button" @click="close">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <path d="M15 5L5 15M5 5L15 15" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>

          <div class="modal-body">
            <div class="product-header">
              <div class="product-icon">
                <svg width="48" height="48" viewBox="0 0 48 48" fill="none">
                  <rect x="8" y="12" width="32" height="28" rx="2" stroke="currentColor" stroke-width="2.5"/>
                  <path d="M16 8V16M32 8V16M8 20H40" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"/>
                </svg>
              </div>
              <div class="product-title-section">
                <h4 class="product-name">{{ product.name }}</h4>
                <div class="product-sku">SKU: {{ product.sku }}</div>
              </div>
              <span class="stock-badge" :class="getStockBadgeClass(product.stockLevel)">
                {{ product.stockLevel }}
              </span>
            </div>

            <div class="info-grid">
              <div class="info-item">
                <div class="info-label">Category</div>
                <div class="info-value">{{ product.category }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Warehouse</div>
                <div class="info-value">{{ product.warehouse }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Units Ordered</div>
                <div class="info-value">{{ product.unitsOrdered }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Total Revenue</div>
                <div class="info-value">{{ currencySymbol }}{{ product.revenue.toLocaleString() }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Current Stock</div>
                <div class="info-value">{{ product.quantityOnHand }} units</div>
              </div>

              <div class="info-item">
                <div class="info-label">Reorder Point</div>
                <div class="info-value">{{ product.reorderPoint }} units</div>
              </div>

              <div class="info-item">
                <div class="info-label">First Order Date</div>
                <div class="info-value">{{ formatDate(product.firstOrderDate) }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Stock Status</div>
                <div class="info-value">
                  <span :class="['badge', getStockBadgeClass(product.stockLevel)]">
                    {{ product.stockLevel }}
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

const { currentCurrency } = useI18n()

const currencySymbol = computed(() => {
  return currentCurrency.value === 'JPY' ? '¥' : '$'
})

const props = defineProps({
  isOpen: {
    type: Boolean,
    default: false
  },
  product: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['close'])

const close = () => {
  emit('close')
}

const formatDate = (dateString) => {
  if (!dateString) return 'N/A'
  const date = new Date(dateString)
  return date.toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
}

const getStockBadgeClass = (stockLevel) => {
  if (stockLevel === 'In Stock') return 'success'
  if (stockLevel === 'Low Stock') return 'warning'
  if (stockLevel === 'Out of Stock') return 'danger'
  return 'info'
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

.product-header {
  display: flex;
  align-items: center;
  gap: var(--ds-space-4);
  padding-bottom: var(--ds-space-6);
  border-bottom: 1px solid var(--ds-border);
  margin-bottom: var(--ds-space-6);
}

.product-icon {
  width: 64px;
  height: 64px;
  border-radius: var(--ds-radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  background: var(--ds-data-soft);
  color: var(--ds-data);
}

.product-title-section {
  flex: 1;
  min-width: 0;
}

.product-name {
  font-size: var(--ds-text-lg);
  font-weight: 600;
  color: var(--ds-text);
  margin: 0 0 var(--ds-space-1) 0;
}

.product-sku {
  font-size: var(--ds-text-sm);
  color: var(--ds-text-muted);
}

.product-header { margin-bottom: var(--ds-space-6); }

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
.stock-badge.info { background: var(--ds-info-soft); color: var(--ds-info); }
.badge.info { background: var(--ds-info-soft); color: var(--ds-info); }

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
</style>
