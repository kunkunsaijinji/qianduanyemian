<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import { stylesCatalog } from './data/stylesCatalog.js'
import GalleryHub from './pages/GalleryHub.vue'
import StyleSwitcher from './components/StyleSwitcher.vue'

import Page01Editorial from './pages/Page01Editorial.vue'
import Page02NeoBrutalist from './pages/Page02NeoBrutalist.vue'
import Page03ArtDeco from './pages/Page03ArtDeco.vue'
import Page04SwissBauhaus from './pages/Page04SwissBauhaus.vue'
import Page05Y2KChrome from './pages/Page05Y2KChrome.vue'
import Page06OrganicBotanical from './pages/Page06OrganicBotanical.vue'
import Page07RetroTerminal from './pages/Page07RetroTerminal.vue'
import Page08SoftClay from './pages/Page08SoftClay.vue'
import Page09WabiSabi from './pages/Page09WabiSabi.vue'
import Page10CyberHUD from './pages/Page10CyberHUD.vue'
import Page11RisoPop from './pages/Page11RisoPop.vue'
import Page12ExecutiveGlass from './pages/Page12ExecutiveGlass.vue'
import Page13ClinicBooking from './pages/Page13ClinicBooking.vue'
import Page14MedLabDashboard from './pages/Page14MedLabDashboard.vue'
import Page15RxSafe from './pages/Page15RxSafe.vue'
import Page16FirstAid from './pages/Page16FirstAid.vue'
import Page17MindHaven from './pages/Page17MindHaven.vue'
import Page18HelixLab from './pages/Page18HelixLab.vue'

const pageMap = {
  '01': Page01Editorial,
  '02': Page02NeoBrutalist,
  '03': Page03ArtDeco,
  '04': Page04SwissBauhaus,
  '05': Page05Y2KChrome,
  '06': Page06OrganicBotanical,
  '07': Page07RetroTerminal,
  '08': Page08SoftClay,
  '09': Page09WabiSabi,
  '10': Page10CyberHUD,
  '11': Page11RisoPop,
  '12': Page12ExecutiveGlass,
  '13': Page13ClinicBooking,
  '14': Page14MedLabDashboard,
  '15': Page15RxSafe,
  '16': Page16FirstAid,
  '17': Page17MindHaven,
  '18': Page18HelixLab,
}

const currentId = ref('')

const syncFromHash = () => {
  const raw = window.location.hash.replace(/^#\/?/, '').trim()
  if (pageMap[raw]) {
    currentId.value = raw
  } else {
    currentId.value = ''
  }
  window.scrollTo({ top: 0, behavior: 'instant' })
}

const navigateTo = (id) => {
  const targetHash = id ? `#/${id}` : '#/'
  if (window.location.hash === targetHash) {
    syncFromHash()
  } else {
    window.location.hash = targetHash
  }
}

const activeComponent = computed(() => {
  return currentId.value ? pageMap[currentId.value] : GalleryHub
})

const handleKeydown = (e) => {
  if (['INPUT', 'TEXTAREA', 'SELECT'].includes(document.activeElement?.tagName)) return
  if (e.altKey && e.key === 'ArrowRight' && currentId.value) {
    const idx = stylesCatalog.findIndex((s) => s.id === currentId.value)
    navigateTo(stylesCatalog[(idx + 1) % stylesCatalog.length].id)
  } else if (e.altKey && e.key === 'ArrowLeft' && currentId.value) {
    const idx = stylesCatalog.findIndex((s) => s.id === currentId.value)
    navigateTo(stylesCatalog[(idx - 1 + stylesCatalog.length) % stylesCatalog.length].id)
  } else if (e.key === 'Escape' && currentId.value) {
    navigateTo('')
  }
}

onMounted(() => {
  syncFromHash()
  window.addEventListener('hashchange', syncFromHash)
  window.addEventListener('keydown', handleKeydown)
})

onBeforeUnmount(() => {
  window.removeEventListener('hashchange', syncFromHash)
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <div class="app-host">
    <Transition name="page-fade" mode="out-in">
      <GalleryHub v-if="!currentId" key="gallery" @select="navigateTo" />
      <component
        :is="activeComponent"
        v-else
        :key="currentId"
        @select="navigateTo"
      />
    </Transition>

    <StyleSwitcher :current-id="currentId" @navigate="navigateTo" />
  </div>
</template>

<style scoped>
.app-host {
  min-height: 100vh;
  width: 100%;
}
</style>
