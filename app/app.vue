<template>
  <div class="min-h-screen bg-gray-50 flex items-center justify-center p-4">
    <UCard class="w-full max-w-2xl">
      <template #header>
        <h1 class="text-2xl font-bold text-gray-900">Website ROI Calculator</h1>
        <p class="text-gray-500 mt-1">See how much a new high-converting website could add to your bottom line.</p>
      </template>

      <div class="space-y-6">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <UFormGroup label="Monthly Website Visitors" help="Average visitors per month">
            <UInput v-model.number="visitors" type="number" placeholder="1000" />
          </UFormGroup>
          
          <UFormGroup label="Current Conversion Rate (%)" help="Visitors who contact you">
            <UInput v-model.number="conversionRate" type="number" step="0.1" placeholder="2.0" />
          </UFormGroup>
          
          <UFormGroup label="Lead-to-Client Rate (%)" help="Leads that become paying clients">
            <UInput v-model.number="closeRate" type="number" step="1" placeholder="25" />
          </UFormGroup>
          
          <UFormGroup label="Average Client Value (£)" help="Lifetime value of a new client">
            <UInput v-model.number="clientValue" type="number" placeholder="1500" />
          </UFormGroup>
        </div>

        <UDivider />

        <div class="bg-primary-50 p-6 rounded-lg text-center">
          <h2 class="text-lg font-semibold text-primary-900 mb-2">Projected Monthly Revenue</h2>
          <div class="text-4xl font-bold text-primary-700">£{{ monthlyRevenue.toLocaleString() }}</div>
          <p class="text-sm text-primary-600 mt-2">With a new Launch Site website, we target a <strong>{{ targetConversionRate }}%</strong> conversion rate.</p>
          <div class="text-xl font-semibold text-green-600 mt-4">+£{{ additionalRevenue.toLocaleString() }} / month increase</div>
        </div>
      </div>
    </UCard>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const visitors = ref(2000)
const conversionRate = ref(1.5)
const closeRate = ref(20)
const clientValue = ref(2000)

const targetConversionRate = computed(() => {
  return Math.min((conversionRate.value * 2).toFixed(1), 10)
})

const currentLeads = computed(() => visitors.value * (conversionRate.value / 100))
const currentClients = computed(() => currentLeads.value * (closeRate.value / 100))
const currentRevenue = computed(() => currentClients.value * clientValue.value)

const projectedLeads = computed(() => visitors.value * (targetConversionRate.value / 100))
const projectedClients = computed(() => projectedLeads.value * (closeRate.value / 100))
const monthlyRevenue = computed(() => Math.round(projectedClients.value * clientValue.value))

const additionalRevenue = computed(() => monthlyRevenue.value - Math.round(currentRevenue.value))
</script>
