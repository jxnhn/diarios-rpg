<template>
  <div
    v-if="src"
    ref="containerRef"
    :class="[
      'diary-cover-header',
      `diary-cover-${variant}`,
      { 'is-repositioning': isRepositioning || isPreviewMode, 'is-dragging': isDragging }
    ]"
    @click.stop="handleCoverClick"
    @pointerdown="onPointerDown"
    @pointermove="onPointerMove"
    @pointerup="onPointerUp"
    @pointercancel="onPointerUp"
  >
    <img
      :src="src"
      :alt="alt || 'Capa do manuscrito'"
      class="diary-cover-img"
      :style="{ objectPosition: `50% ${localPosition}%` }"
      draggable="false"
      loading="lazy"
    />

    <div class="diary-cover-vignette" aria-hidden="true"></div>

    <!-- Live Drag Hint when Repositioning or in Preview Mode -->
    <div v-if="isRepositioning || isPreviewMode" class="diary-cover-drag-hint">
      <i class="fas fa-arrows-up-down"></i>
      <span>Arraste para enquadrar a capa ({{ localPosition }}%)</span>
    </div>

    <!-- Top-Right Action Controls -->
    <div v-if="!isPreviewMode" class="diary-cover-controls" @click.stop @pointerdown.stop>
      <template v-if="isRepositioning">
        <button
          type="button"
          class="cover-pill-btn cover-pill-save"
          :disabled="saving"
          @click="savePosition"
        >
          <i :class="saving ? 'fas fa-spinner fa-spin' : 'fas fa-check'"></i>
          <span>{{ saving ? 'Salvando...' : 'Salvar posição' }}</span>
        </button>
        <button
          type="button"
          class="cover-pill-btn"
          :disabled="saving"
          @click="cancelReposition"
        >
          <i class="fas fa-xmark"></i>
          <span>Cancelar</span>
        </button>
      </template>

      <template v-else>
        <button
          v-if="canReposition && entryId"
          type="button"
          class="cover-pill-btn"
          title="Reposicionar capa do manuscrito"
          @click="startReposition"
        >
          <i class="fas fa-arrows-up-down"></i>
          <span>Reposicionar capa</span>
        </button>
        <button
          type="button"
          class="cover-pill-btn cover-pill-icon"
          title="Ampliar imagem"
          @click="$emit('expand')"
        >
          <i class="fas fa-expand"></i>
        </button>
      </template>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, watch } from 'vue';
import { apiFetch } from '../services/api.js';

const props = defineProps({
  entryId: {
    type: [Number, String],
    default: null
  },
  src: {
    type: String,
    default: ''
  },
  alt: {
    type: String,
    default: ''
  },
  position: {
    type: Number,
    default: 50
  },
  canReposition: {
    type: Boolean,
    default: false
  },
  variant: {
    type: String,
    default: 'card' // 'card' | 'reader' | 'compact' | 'preview'
  }
});

const emit = defineEmits(['updated', 'update:position', 'expand']);

const containerRef = ref(null);
const isPreviewMode = computed(() => props.variant === 'preview');
const isRepositioning = ref(false);
const isDragging = ref(false);
const saving = ref(false);
const localPosition = ref(clamp(props.position));

let startY = 0;
let startPos = 50;

watch(
  () => props.position,
  (next) => {
    if (!isRepositioning.value && !isDragging.value) {
      localPosition.value = clamp(next);
    }
  }
);

function clamp(v) {
  const n = Number(v);
  if (Number.isNaN(n)) return 50;
  return Math.max(0, Math.min(100, Math.round(n)));
}

function startReposition() {
  localPosition.value = clamp(props.position);
  isRepositioning.value = true;
}

function cancelReposition() {
  localPosition.value = clamp(props.position);
  isRepositioning.value = false;
  isDragging.value = false;
}

function onPointerDown(e) {
  if (!isRepositioning.value && !isPreviewMode.value) return;
  if (e.button !== undefined && e.button !== 0 && e.pointerType === 'mouse') return;
  isDragging.value = true;
  startY = e.clientY;
  startPos = localPosition.value;
  if (containerRef.value && typeof containerRef.value.setPointerCapture === 'function') {
    try {
      containerRef.value.setPointerCapture(e.pointerId);
    } catch {
      // Ignore pointer capture errors
    }
  }
}

function onPointerMove(e) {
  if (!isDragging.value) return;
  const height = containerRef.value?.clientHeight || 200;
  const deltaY = e.clientY - startY;
  // Natural Notion-like pan: dragging image down reveals top (decreases Y%), dragging up reveals bottom (increases Y%)
  const deltaPercent = (deltaY / height) * 100;
  const next = clamp(startPos - deltaPercent);
  localPosition.value = next;
  if (isPreviewMode.value) {
    emit('update:position', next);
  }
}

function onPointerUp(e) {
  if (!isDragging.value) return;
  isDragging.value = false;
  if (containerRef.value && typeof containerRef.value.releasePointerCapture === 'function') {
    try {
      containerRef.value.releasePointerCapture(e.pointerId);
    } catch {
      // Ignore release errors
    }
  }
}

function handleCoverClick() {
  if (!isRepositioning.value && !isPreviewMode.value) {
    emit('expand');
  }
}

async function savePosition() {
  if (!props.entryId) return;
  saving.value = true;
  try {
    const res = await apiFetch(`/api/diaries/${props.entryId}`, {
      method: 'PUT',
      body: {
        image_position: localPosition.value
      }
    });
    isRepositioning.value = false;
    emit('update:position', res.entry.image_position);
    emit('updated', res.entry);
  } catch (err) {
    window.alert(err.message || 'Não foi possível salvar a posição da capa.');
  } finally {
    saving.value = false;
  }
}
</script>
