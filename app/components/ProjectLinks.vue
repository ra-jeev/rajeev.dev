<script setup lang="ts">
defineProps<{
  project: {
    repoUrl?: string
    storeUrl?: string
    iosStoreUrl?: string
    androidStoreUrl?: string
    writeupUrl?: string
  }
}>()
</script>

<template>
  <div class="flex flex-wrap items-center gap-1.5">
    <a
      v-if="project.repoUrl"
      :href="project.repoUrl"
      target="_blank"
      rel="noopener noreferrer"
      title="Source"
      aria-label="Open repository"
      class="inline-flex size-8 items-center justify-center rounded-md border border-zinc-200 text-zinc-600 no-underline transition hover:border-zinc-300 hover:text-zinc-950 dark:border-zinc-800 dark:text-zinc-400 dark:hover:border-zinc-700 dark:hover:text-white"
    >
      <Icon name="lucide:github" class="size-4" />
    </a>
    <a
      v-if="project.storeUrl"
      :href="project.storeUrl"
      target="_blank"
      rel="noopener noreferrer"
      title="Get the app"
      aria-label="Open app store listing"
      class="inline-flex size-8 items-center justify-center rounded-md border border-zinc-200 text-zinc-600 no-underline transition hover:border-zinc-300 hover:text-zinc-950 dark:border-zinc-800 dark:text-zinc-400 dark:hover:border-zinc-700 dark:hover:text-white"
    >
      <Icon name="lucide:smartphone" class="size-4" />
    </a>
    <a
      v-if="project.iosStoreUrl"
      :href="project.iosStoreUrl"
      target="_blank"
      rel="noopener noreferrer"
      title="App Store"
      aria-label="Open iPhone App Store listing"
      class="inline-flex h-8 items-center justify-center rounded-md border border-zinc-200 px-2 text-xs font-medium text-zinc-600 no-underline transition hover:border-zinc-300 hover:text-zinc-950 dark:border-zinc-800 dark:text-zinc-400 dark:hover:border-zinc-700 dark:hover:text-white"
    >iOS</a>
    <a
      v-if="project.androidStoreUrl"
      :href="project.androidStoreUrl"
      target="_blank"
      rel="noopener noreferrer"
      title="Google Play"
      aria-label="Open Android Google Play listing"
      class="inline-flex h-8 items-center justify-center rounded-md border border-zinc-200 px-2 text-xs font-medium text-zinc-600 no-underline transition hover:border-zinc-300 hover:text-zinc-950 dark:border-zinc-800 dark:text-zinc-400 dark:hover:border-zinc-700 dark:hover:text-white"
    >Android</a>
    <NuxtLink
      v-if="project.writeupUrl"
      :to="project.writeupUrl"
      title="Write-up"
      aria-label="Read project write-up"
      class="inline-flex size-8 items-center justify-center rounded-md border border-zinc-200 text-zinc-600 no-underline transition hover:border-zinc-300 hover:text-zinc-950 dark:border-zinc-800 dark:text-zinc-400 dark:hover:border-zinc-700 dark:hover:text-white"
    >
      <Icon name="lucide:file-text" class="size-4" />
    </NuxtLink>
  </div>
</template>
