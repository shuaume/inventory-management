<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen && backlogItem" class="modal-overlay" @click="close">
        <div class="modal-container" @click.stop>
          <div class="modal-header">
            <h3 class="modal-title">Inventory Shortage Details</h3>
            <button class="close-button" @click="close">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <path d="M15 5L5 15M5 5L15 15" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>

          <div class="modal-body">
            <div class="shortage-header">
              <div class="shortage-icon">
                <svg width="48" height="48" viewBox="0 0 48 48" fill="none">
                  <path d="M24 8L24 28M24 34L24 36" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
                  <circle cx="24" cy="24" r="18" stroke="currentColor" stroke-width="3"/>
                </svg>
              </div>
              <div class="shortage-title-section">
                <h4 class="item-name">{{ translateProductName(backlogItem.item_name) }}</h4>
                <div class="item-sku">SKU: {{ backlogItem.item_sku }}</div>
              </div>
              <span class="priority-badge" :class="backlogItem.priority">
                {{ backlogItem.priority }} Priority
              </span>
            </div>

            <div class="shortage-summary">
              <div class="summary-card danger">
                <div class="summary-label">Shortage Amount</div>
                <div class="summary-value">{{ shortage }} units</div>
              </div>
              <div class="summary-card warning">
                <div class="summary-label">Days Delayed</div>
                <div class="summary-value">{{ backlogItem.days_delayed }} days</div>
              </div>
            </div>

            <div class="info-grid">
              <div class="info-item">
                <div class="info-label">Order ID</div>
                <div class="info-value order-id">{{ backlogItem.order_id }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Item SKU</div>
                <div class="info-value sku">{{ backlogItem.item_sku }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Quantity Needed</div>
                <div class="info-value">{{ backlogItem.quantity_needed }} units</div>
              </div>

              <div class="info-item">
                <div class="info-label">Quantity Available</div>
                <div class="info-value">{{ backlogItem.quantity_available }} units</div>
              </div>

              <div class="info-item">
                <div class="info-label">Expected Date</div>
                <div class="info-value">{{ formatDate(backlogItem.expected_date) }}</div>
              </div>

              <div class="info-item">
                <div class="info-label">Status</div>
                <div class="info-value">
                  <span class="badge danger">Backordered</span>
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

const { translateProductName } = useI18n()

const props = defineProps({
  isOpen: {
    type: Boolean,
    default: false
  },
  backlogItem: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['close'])

const shortage = computed(() => {
  if (!props.backlogItem) return 0
  return props.backlogItem.quantity_needed - props.backlogItem.quantity_available
})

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

.shortage-header {
  display: flex;
  align-items: center;
  gap: var(--ds-space-4);
  padding-bottom: var(--ds-space-6);
  border-bottom: 1px solid var(--ds-border);
  margin-bottom: var(--ds-space-6);
}

.shortage-icon {
  width: 64px;
  height: 64px;
  border-radius: var(--ds-radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  background: var(--ds-danger-soft);
  color: var(--ds-danger);
}

.shortage-title-section {
  flex: 1;
  min-width: 0;
}

.shortage-name {
  font-size: var(--ds-text-lg);
  font-weight: 600;
  color: var(--ds-text);
  margin: 0 0 var(--ds-space-1) 0;
}

.shortage-sku {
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
.priority-badge.high { background: var(--ds-danger-soft); color: var(--ds-danger); }
.badge.danger { background: var(--ds-danger-soft); color: var(--ds-danger); }
.priority-badge.medium { background: var(--ds-warning-soft); color: var(--ds-warning); }
.priority-badge.low { background: var(--ds-info-soft); color: var(--ds-info); }

.shortage-summary {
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

.summary-card.danger { background: var(--ds-danger-soft); border-color: var(--ds-danger-soft); }
.summary-card.warning { background: var(--ds-warning-soft); border-color: var(--ds-warning-soft); }
.summary-card.danger .summary-value,
.summary-card.danger .summary-label { color: var(--ds-danger); }
.summary-card.warning .summary-value,
.summary-card.warning .summary-label { color: var(--ds-warning); }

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

.info-value.order-id,
.info-value.sku {
  color: var(--ds-data);
}
</style>
