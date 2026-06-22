<template>
  <div id="royal-app">
    <AppHeader />
    <router-view />
    <AppFooter />
    <WhatsAppFab />
  </div>
</template>

<script setup>
import AppHeader from './components/AppHeader.vue'
import AppFooter from './components/AppFooter.vue'
import WhatsAppFab from './components/WhatsAppFab.vue'
</script>

<style>
#royal-app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
</style>
