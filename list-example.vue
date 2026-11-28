<script setup lang="ts">
  // import { ref, computed, onMounted } from 'vue'
  // type Status =
  // type Appointment = {
  // 'scheduled' | 'completed' | 'cancelled'
  // id: string; patientName: string; startsAt: string; status: Status }
  // _
  // const props = defineProps<{ providerId: string }>()
  // const appointments = ref<Appointment[]>([])
  // const search = ref('')
  // const status = ref<'all' | Status>('all')
  // const loading = ref(true)
  // const error = ref<string | null>(null)
  // onMounted(async () => {
  // try {
  // const res = await fetch(`/api/appointments?providerId=${props.providerId}&from=2026-12-01&to=2026-12-
  // 31`)
  // if (!res.ok) throw new Error(`Request failed: ${res.status}`)
  // appointments.value = (await res.json()).items
  // } catch (e) {
  // error.value = (e as Error).message
  // } finally {
  // loading.value = false // always stop the spinner
  // }
  // })
  // // derived list: recalculates when search, status or data change
  // const filtered = computed(() => {
  // const q = search.value.trim().toLowerCase()
  // return appointments.value.filter(a =>
  // (status.value ===
  // 'all' || a.status === status.value) &&
  // a.patientName.toLowerCase().includes(q))
  // })
</script>
<template>
  <input v-model="search" placeholder="Search patient" />
  <select v-model="status">
    <option value="all">All</option>
    <option value="scheduled">Scheduled</option>
    <option value="completed">Completed</option>
    <option value="cancelled">Cancelled</option>
  </select>
  <p v-if="loading">Loading...</p>
  <p v-else-if="error">Could not load appointments: {{ error }}</p>
  <p v-else-if="filtered.length === 0">No appointments match.</p>
  <ul v-else>
    <li
      v-for="a in filtered"
      :key="a.
id"
    >
      _ {{ a.patientName }} · {{ new Date(a.startsAt).toLocaleString() }} · {{
      a.status }}
    </li>
  </ul>
</template>
