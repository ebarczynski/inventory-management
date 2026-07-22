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
  /* Overlay tinted with --dxc-navy-900 (#0a1a35); no rgba() form of a CSS var */
  background: rgba(10, 26, 53, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: var(--dxc-space-4);
}

.modal-container {
  background: var(--dxc-white);
  border-radius: var(--dxc-radius-md);
  box-shadow: var(--dxc-shadow-lg);
  max-width: 700px;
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
  padding: var(--dxc-space-5);
  border-bottom: 1px solid var(--dxc-border);
}

.modal-title {
  font-size: var(--dxc-text-lg);
  font-weight: 700;
  color: var(--dxc-charcoal-900);
  letter-spacing: -0.025em;
}

.close-button {
  background: none;
  border: none;
  color: var(--dxc-charcoal-600);
  cursor: pointer;
  padding: var(--dxc-space-2);
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--dxc-radius-sm);
  transition: all 0.15s ease;
}

.close-button:hover {
  background: var(--dxc-bg);
  color: var(--dxc-charcoal-900);
}

.modal-body {
  flex: 1;
  overflow-y: auto;
  padding: var(--dxc-space-6);
}

.shortage-header {
  display: flex;
  align-items: center;
  gap: var(--dxc-space-5);
  padding-bottom: var(--dxc-space-5);
  border-bottom: 1px solid var(--dxc-border);
  margin-bottom: var(--dxc-space-5);
}

.shortage-icon {
  width: 64px;
  height: 64px;
  /* Original two-stop red gradient flattened to the single danger token */
  background: var(--dxc-danger);
  border-radius: var(--dxc-radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--dxc-white);
  flex-shrink: 0;
}

.shortage-title-section {
  flex: 1;
  min-width: 0;
}

.item-name {
  font-size: var(--dxc-text-xl);
  font-weight: 700;
  color: var(--dxc-charcoal-900);
  margin: 0 0 var(--dxc-space-2) 0;
}

.item-sku {
  font-size: var(--dxc-text-sm);
  color: var(--dxc-charcoal-600);
  font-family: 'Monaco', 'Courier New', monospace;
}

.priority-badge {
  padding: var(--dxc-space-2) var(--dxc-space-4);
  border-radius: var(--dxc-radius-sm);
  font-size: var(--dxc-text-sm);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
  flex-shrink: 0;
}

.priority-badge.high {
  background: var(--dxc-danger-bg);
  color: var(--dxc-danger);
}

.priority-badge.medium {
  background: var(--dxc-warning-bg);
  color: var(--dxc-warning);
}

.priority-badge.low {
  background: var(--dxc-info-bg);
  color: var(--dxc-info);
}

.shortage-summary {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--dxc-space-4);
  margin-bottom: var(--dxc-space-6);
}

.summary-card {
  padding: var(--dxc-space-5);
  border-radius: var(--dxc-radius-md);
  border: 2px solid;
}

.summary-card.danger {
  border-color: var(--dxc-danger);
  background: var(--dxc-danger-bg);
}

.summary-card.warning {
  border-color: var(--dxc-warning);
  background: var(--dxc-warning-bg);
}

.summary-label {
  font-size: var(--dxc-text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--dxc-charcoal-600);
  margin-bottom: var(--dxc-space-2);
}

.summary-value {
  font-size: var(--dxc-text-2xl);
  font-weight: 700;
  color: var(--dxc-charcoal-900);
}

.summary-card.danger .summary-value {
  color: var(--dxc-danger);
}

.summary-card.warning .summary-value {
  color: var(--dxc-warning);
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--dxc-space-5);
}

.info-item {
  display: flex;
  flex-direction: column;
  gap: var(--dxc-space-2);
}

.info-label {
  font-size: var(--dxc-text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--dxc-charcoal-600);
}

.info-value {
  font-size: var(--dxc-text-sm);
  color: var(--dxc-charcoal-900);
  font-weight: 500;
}

.info-value.order-id,
.info-value.sku {
  font-family: 'Monaco', 'Courier New', monospace;
  color: var(--dxc-blue-600);
}

.modal-footer {
  padding: var(--dxc-space-5);
  border-top: 1px solid var(--dxc-border);
  display: flex;
  justify-content: flex-end;
  gap: var(--dxc-space-3);
}

.btn-secondary {
  padding: var(--dxc-space-3) var(--dxc-space-5);
  background: var(--dxc-bg);
  border: 1px solid var(--dxc-border);
  border-radius: var(--dxc-radius-pill);
  font-weight: 500;
  font-size: var(--dxc-text-sm);
  color: var(--dxc-charcoal-600);
  cursor: pointer;
  transition: all 0.15s ease;
  font-family: inherit;
}

.btn-secondary:hover {
  background: var(--dxc-border);
  border-color: var(--dxc-border);
}

/* Modal transition animations */
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.2s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active .modal-container,
.modal-leave-active .modal-container {
  transition: transform 0.2s ease;
}

.modal-enter-from .modal-container,
.modal-leave-to .modal-container {
  transform: scale(0.95);
}
</style>
