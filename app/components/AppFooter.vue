<script setup lang="ts">
import { site } from '~/data/site'

const { t } = useI18n()
const localePath = useLocalePath()
const year = new Date().getFullYear()
</script>

<template>
  <UFooter>
    <template #left>
      <p class="text-sm text-muted">
        © {{ year }} {{ site.name }} ·
        <NuxtLink
          :to="localePath('/company')"
          class="underline-offset-4 hover:underline"
        >
          {{ t('footer.company') }}
        </NuxtLink>
      </p>
    </template>

    <p class="text-sm text-dimmed font-mono">
      {{ t('footer.tagline') }}
    </p>

    <template #right>
      <a
        :href="`mailto:${site.contactEmail}`"
        class="mr-3 inline-flex min-h-11 items-center gap-2 text-[15px] font-medium text-highlighted underline-offset-4 hover:underline active:underline focus-visible:outline-2 focus-visible:outline-offset-2"
      >
        <UIcon name="i-lucide-mail" class="size-[17px]" aria-hidden="true" />
        {{ site.contactEmail }}
      </a>
      <UButton
        :to="site.github"
        target="_blank"
        icon="i-simple-icons-github"
        color="neutral"
        variant="ghost"
        :aria-label="t('nav.github')"
      />
    </template>
  </UFooter>
</template>
