<script setup lang="ts">
useHead({
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' }
  ],
  link: [
    { rel: 'icon', href: '/favicon.ico' }
  ],
  htmlAttrs: {
    lang: 'en'
  }
})

const title = 'My App'
const description = 'A Nuxt 4 + NuxtUI 4 application.'

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
})
</script>

<template>
  <UApp>
    <UDashboardGroup>
      <UDashboardSidebar>
        <template #header>
          <NuxtLink to="/" class="flex items-center gap-2 px-1">
            <span class="font-bold text-lg bg-gradient-to-r from-primary-500 to-primary-400 bg-clip-text text-transparent tracking-wide">My App</span>
          </NuxtLink>
        </template>

        <UNavigationMenu
          :items="[
            { label: 'Home', icon: 'i-lucide-home', to: '/' }
          ]"
          orientation="vertical"
        />

        <template #footer>
          <UColorModeButton size="xs" />
        </template>
      </UDashboardSidebar>

      <UDashboardPanel>
        <template #body>
          <NuxtPage />
        </template>
      </UDashboardPanel>
    </UDashboardGroup>
  </UApp>
</template>
