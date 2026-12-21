<script setup lang="ts">
import { company, site } from '~/data/site'

const { t, locale } = useI18n()

const title = computed(() => `${t('company.page.title')} — ${site.name}`)

useSeoMeta({
  title,
  description: () => t('company.page.description'),
  ogTitle: title,
  ogDescription: () => t('company.page.description'),
  twitterTitle: title,
  twitterDescription: () => t('company.page.description')
})

const country = computed(() =>
  new Intl.DisplayNames([locale.value], { type: 'region' }).of(company.countryCode) ?? company.countryCode
)

const rows = computed(() => [
  { key: 'legalName', lines: [company.legalName] },
  { key: 'address', lines: [company.street, `${company.postalCode} ${company.city}`, country.value] },
  { key: 'taxId', lines: [company.taxId] },
  { key: 'regon', lines: [company.regon] }
])
</script>

<template>
  <UContainer class="py-16 sm:py-24">
    <div class="max-w-3xl">
      <p class="section-eyebrow enter">
        {{ t('company.page.eyebrow') }}
      </p>
      <h1
        class="enter mt-3 text-4xl sm:text-6xl font-semibold tracking-tight text-balance text-highlighted"
        style="--enter-delay: 100ms"
      >
        {{ t('company.page.title') }}
      </h1>
      <p
        class="enter mt-5 text-lg text-muted text-balance"
        style="--enter-delay: 200ms"
      >
        {{ t('company.page.description') }}
      </p>

      <dl
        class="enter mt-10 divide-y divide-default rounded-lg border border-default"
        style="--enter-delay: 300ms"
      >
        <div
          v-for="row in rows"
          :key="row.key"
          class="grid gap-1 px-5 py-4 sm:grid-cols-3 sm:gap-4"
        >
          <dt class="text-sm text-muted">
            {{ t(`company.fields.${row.key}`) }}
          </dt>
          <dd class="sm:col-span-2 text-highlighted">
            <span
              v-for="line in row.lines"
              :key="line"
              class="block"
            >{{ line }}</span>
          </dd>
        </div>

        <div class="grid gap-1 px-5 py-4 sm:grid-cols-3 sm:gap-4">
          <dt class="text-sm text-muted">
            {{ t('company.fields.email') }}
          </dt>
          <dd class="sm:col-span-2">
            <a
              v-for="email in company.emails"
              :key="email"
              :href="`mailto:${email}`"
              class="block text-highlighted underline underline-offset-4 break-all"
            >{{ email }}</a>
          </dd>
        </div>

        <div class="grid gap-1 px-5 py-4 sm:grid-cols-3 sm:gap-4">
          <dt class="text-sm text-muted">
            {{ t('company.fields.website') }}
          </dt>
          <dd class="sm:col-span-2">
            <a
              :href="site.url"
              class="text-highlighted underline underline-offset-4"
            >{{ company.domain }}</a>
          </dd>
        </div>

        <div class="grid gap-1 px-5 py-4 sm:grid-cols-3 sm:gap-4">
          <dt class="text-sm text-muted">
            {{ t('company.fields.registry') }}
          </dt>
          <dd class="sm:col-span-2">
            <a
              :href="company.registry"
              target="_blank"
              rel="noopener"
              class="text-highlighted underline underline-offset-4"
            >{{ t('company.registryLink') }}</a>
          </dd>
        </div>
      </dl>
    </div>
  </UContainer>
</template>
