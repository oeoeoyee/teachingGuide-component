<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue';

type Step = {
  title: string;
  description?: string;
};

type TooltipStep = Step & {
  target: string;
  placement?: 'top' | 'bottom' | 'left' | 'right';
};

type Props = {
  title: string;
  description?: string;
  steps: Step[];
  tooltipSteps?: TooltipStep[];
  ctaText?: string;
  showList?: boolean;
  startAt?: number;
};

const props = withDefaults(defineProps<Props>(), {
  description: '',
  ctaText: '',
  tooltipSteps: () => [],
  showList: true,
  startAt: 0,
});

const emit = defineEmits<{
  (event: 'cta-click'): void;
  (event: 'start'): void;
  (event: 'finish'): void;
}>();

const isTourOpen = ref(false);
const activeIndex = ref(0);
const tooltipStyle = ref<Record<string, string>>({});
const highlightStyle = ref<Record<string, string>>({});

const currentTooltip = computed(() => props.tooltipSteps[activeIndex.value]);
const hasTooltip = computed(() => props.tooltipSteps.length > 0);
const isLast = computed(() => activeIndex.value >= props.tooltipSteps.length - 1);

const updatePosition = () => {
  const step = currentTooltip.value;
  if (!step) return;
  const target = document.querySelector(step.target) as HTMLElement | null;
  if (!target) return;

  const rect = target.getBoundingClientRect();
  const padding = 8;
  const tooltipWidth = 280;
  const tooltipHeight = 140;

  let top = rect.bottom + padding;
  let left = rect.left;

  if (step.placement === 'top') top = rect.top - tooltipHeight - padding;
  if (step.placement === 'left') {
    top = rect.top;
    left = rect.left - tooltipWidth - padding;
  }
  if (step.placement === 'right') {
    top = rect.top;
    left = rect.right + padding;
  }

  top = Math.max(padding, Math.min(top, window.innerHeight - tooltipHeight - padding));
  left = Math.max(padding, Math.min(left, window.innerWidth - tooltipWidth - padding));

  tooltipStyle.value = {
    top: `${top}px`,
    left: `${left}px`,
  };

  highlightStyle.value = {
    top: `${rect.top - 6}px`,
    left: `${rect.left - 6}px`,
    width: `${rect.width + 12}px`,
    height: `${rect.height + 12}px`,
  };
};

const startTour = () => {
  if (!hasTooltip.value) return;
  isTourOpen.value = true;
  activeIndex.value = props.startAt;
  emit('start');
  updatePosition();
};

const finishTour = () => {
  isTourOpen.value = false;
  emit('finish');
};

const next = () => {
  if (isLast.value) {
    finishTour();
  } else {
    activeIndex.value += 1;
  }
};

const prev = () => {
  if (activeIndex.value > 0) activeIndex.value -= 1;
};

const onResizeOrScroll = () => {
  if (isTourOpen.value) updatePosition();
};

onMounted(() => {
  window.addEventListener('resize', onResizeOrScroll);
  window.addEventListener('scroll', onResizeOrScroll, true);
});

onBeforeUnmount(() => {
  window.removeEventListener('resize', onResizeOrScroll);
  window.removeEventListener('scroll', onResizeOrScroll, true);
});

watch(activeIndex, () => updatePosition());
</script>

<template>
  <section class="guide">
    <header class="guide-header">
      <div>
        <h2>{{ title }}</h2>
        <p v-if="description" class="desc">{{ description }}</p>
      </div>
      <button
        v-if="ctaText"
        class="cta"
        type="button"
        @click="hasTooltip ? startTour() : emit('cta-click')"
      >
        {{ ctaText }}
      </button>
    </header>

    <ol v-if="showList" class="step-list">
      <li v-for="(step, index) in steps" :key="`${step.title}-${index}`" class="step">
        <div class="badge">{{ index + 1 }}</div>
        <div>
          <h3>{{ step.title }}</h3>
          <p v-if="step.description">{{ step.description }}</p>
        </div>
      </li>
    </ol>
  </section>

  <teleport to="body">
    <div v-if="isTourOpen && currentTooltip" class="tour-overlay">
      <div class="highlight" :style="highlightStyle" />
      <div class="tooltip" :style="tooltipStyle">
        <div class="tooltip-header">
          <strong>{{ currentTooltip.title }}</strong>
          <button type="button" class="close" @click="finishTour">×</button>
        </div>
        <p v-if="currentTooltip.description" class="tooltip-desc">{{ currentTooltip.description }}</p>
        <div class="tooltip-actions">
          <button type="button" class="ghost" :disabled="activeIndex === 0" @click="prev">
            上一步
          </button>
          <button type="button" class="primary" @click="next">
            {{ isLast ? '完成' : '下一步' }}
          </button>
        </div>
      </div>
    </div>
  </teleport>
</template>

<style scoped>
.guide {
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  padding: 24px;
  background: #ffffff;
  display: grid;
  gap: 20px;
}

.guide-header {
  display: flex;
  justify-content: space-between;
  gap: 16px;
}

.desc {
  color: #667085;
  margin-top: 4px;
}

.cta {
  align-self: start;
  background: #2563eb;
  color: #ffffff;
  border: none;
  padding: 8px 16px;
  border-radius: 10px;
  cursor: pointer;
}

.step-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 16px;
}

.step {
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 12px;
  align-items: start;
}

.badge {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: #e0e7ff;
  color: #3730a3;
  display: grid;
  place-items: center;
  font-weight: 600;
}

.step h3 {
  margin: 0;
  font-size: 16px;
}

.step p {
  margin: 4px 0 0;
  color: #667085;
}

.tour-overlay {
  position: fixed;
  inset: 0;
  z-index: 50;
  background: rgba(15, 23, 42, 0.35);
}

.highlight {
  position: fixed;
  border-radius: 10px;
  border: 2px solid #2563eb;
  box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.25);
  background: rgba(255, 255, 255, 0.08);
}

.tooltip {
  position: fixed;
  width: 280px;
  background: #ffffff;
  border-radius: 12px;
  padding: 16px;
  box-shadow: 0 16px 40px rgba(15, 23, 42, 0.2);
}

.tooltip-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.tooltip-desc {
  color: #475467;
  margin-bottom: 12px;
}

.tooltip-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

.tooltip-actions .ghost,
.tooltip-actions .primary {
  border-radius: 8px;
  padding: 6px 12px;
  border: none;
  cursor: pointer;
}

.tooltip-actions .ghost {
  background: #f1f5f9;
  color: #0f172a;
}

.tooltip-actions .primary {
  background: #2563eb;
  color: #ffffff;
}

.tooltip-actions .ghost:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.close {
  border: none;
  background: transparent;
  font-size: 18px;
  cursor: pointer;
}
</style>
