<script setup></script>

<template>
  <div class="layout-container">
    <header class="header">
      <h1>Portal Ciudadano RedNorte</h1>
      <p>Agenda tu cita médica de forma rápida y sencilla</p>
    </header>

    <div class="content-grid">
      <ListaDoctores />
      <FormularioReserva />
    </div>
  </div>
</template>

<style>
  body {
    font-family: var(--p-font-family, system-ui, sans-serif);
    background-color: var(--p-surface-50);
    color: var(--p-text-color);
    margin: 0;
    padding: 2rem;
  }
  .layout-container {
    max-width: 800px;
    margin: 0 auto;
  }
  .header {
    text-align: center;
    margin-bottom: 2.5rem;
  }
  .header h1 {
    color: var(--p-primary-color);
    margin-bottom: 0.5rem;
  }
  .header p {
    color: var(--p-text-muted-color);
  }
  .content-grid {
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }
</style>
