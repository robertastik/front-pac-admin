<script setup>
const { data: doctores, pending, error } = useFetch('http://localhost:8000/portal/doctores')
</script>

<template>
  <Card>
    <template #title>Doctores Disponibles</template>
    <template #content>
      <div v-if="pending" style="color: var(--p-text-muted-color)">Cargando doctores desde el portal...</div>
      <div v-else-if="error" style="color: red">Error al cargar los doctores.</div>
      
      <div v-else style="display: grid; gap: 1rem; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));">
        <Card v-for="doc in doctores" :key="doc.id" style="background: var(--p-surface-100); box-shadow: none; border: 1px solid var(--p-surface-200);">
          <template #content>
            <h3 style="margin: 0 0 0.5rem 0;">{{ doc.nombre }}</h3>
            <p style="margin: 0 0 1rem 0; color: var(--p-primary-color); font-weight: 500;">{{ doc.especialidad }}</p>
            <Badge :value="'ID: ' + doc.id" severity="secondary"></Badge>
          </template>
        </Card>
      </div>
    </template>
  </Card>
</template>
