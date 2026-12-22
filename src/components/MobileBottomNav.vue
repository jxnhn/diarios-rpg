<template>
  <nav v-if="authState.user" class="mobile-bottom-nav" aria-label="Navegação principal mobile">
    <router-link to="/" class="mobile-bottom-item" exact-active-class="router-link-active">
      <i class="fas fa-house-chimney mobile-bottom-icon"></i>
      <span>{{ t('nav.home') }}</span>
    </router-link>

    <router-link to="/tables" class="mobile-bottom-item">
      <svg
        class="mobile-bottom-svg"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="1.85"
        stroke-linecap="round"
        stroke-linejoin="round"
        aria-hidden="true"
      >
        <polygon points="12 2 21 7.2 21 16.8 12 22 3 16.8 3 7.2 12 2" />
        <polygon points="12 7 17.5 15.5 6.5 15.5 12 7" />
        <line x1="12" y1="2" x2="12" y2="7" />
        <line x1="21" y1="7.2" x2="17.5" y2="15.5" />
        <line x1="3" y1="7.2" x2="6.5" y2="15.5" />
        <line x1="12" y1="22" x2="17.5" y2="15.5" />
        <line x1="12" y1="22" x2="6.5" y2="15.5" />
      </svg>
      <span>Mesas</span>
    </router-link>

    <router-link to="/characters" class="mobile-bottom-item">
      <svg
        class="mobile-bottom-svg"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="1.9"
        stroke-linecap="round"
        stroke-linejoin="round"
        aria-hidden="true"
      >
        <polyline points="14.5 17.5 3 6 3 3 6 3 17.5 14.5" />
        <line x1="13" y1="19" x2="19" y2="13" />
        <line x1="16" y1="16" x2="20" y2="20" />
        <line x1="19" y1="21" x2="21" y2="19" />
        <polyline points="14.5 6.5 18 3 21 3 21 6 17.5 9.5" />
        <line x1="5" y1="14" x2="9" y2="18" />
        <line x1="7" y1="17" x2="4" y2="20" />
        <line x1="3" y1="19" x2="5" y2="21" />
      </svg>
      <span>Heróis</span>
    </router-link>

    <router-link to="/chronicles" class="mobile-bottom-item">
      <i class="fas fa-book-journal-whills mobile-bottom-icon"></i>
      <span>{{ t('nav.chronicles') }}</span>
    </router-link>

    <router-link to="/account" class="mobile-bottom-item">
      <i class="fas fa-user-gear mobile-bottom-icon"></i>
      <span>{{ t('nav.account') }}</span>
    </router-link>
  </nav>
</template>

<script setup>
import { authState } from '../services/api.js';
import { t } from '../i18n/index.js';
</script>
