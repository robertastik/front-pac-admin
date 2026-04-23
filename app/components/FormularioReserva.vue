<script setup>
import { ref } from "vue";

const enviando = ref(false);
const mensajeExito = ref("");

const formulario = ref({
  idPaciente: 1,
  idDoctor: "",
  fechaHora: "",
});

const agendarHora = async () => {
  enviando.value = true;
  mensajeExito.value = "";

  try {
    const fechaFormateada = formulario.value.fechaHora + ":00";

    await $fetch("http://localhost:8000/portal/tomar-hora", {
      method: "POST",
      body: {
        idDoctor: formulario.value.idDoctor,
        idPaciente: formulario.value.idPaciente,
        fechaHora: fechaFormateada,
      },
    });

    mensajeExito.value = "¡Tu solicitud ha sido enviada al sistema con éxito!";
    formulario.value.idDoctor = "";
    formulario.value.fechaHora = "";
    setTimeout(() => {
      mensajeExito.value = "";
    }, 4000);
  } catch (err) {
    alert("Hubo un error al enviar la solicitud");
    console.error(err);
  } finally {
    enviando.value = false;
  }
};
</script>

<template>
  <Card>
    <template #title>Solicitar Hora</template>
    <template #content>
      <form @submit.prevent="agendarHora" style="display: flex; flex-direction: column; gap: 1.5rem;">
        
        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem;">
          <div style="display: flex; flex-direction: column; gap: 0.5rem;">
            <label for="idPaciente" style="font-weight: 500;">Tu ID de Paciente</label>
            <InputText id="idPaciente" v-model="formulario.idPaciente" type="number" required />
          </div>
          
          <div style="display: flex; flex-direction: column; gap: 0.5rem;">
            <label for="idDoctor" style="font-weight: 500;">ID del Doctor</label>
            <InputText id="idDoctor" v-model="formulario.idDoctor" type="number" required />
          </div>
        </div>

        <div style="display: flex; flex-direction: column; gap: 0.5rem;">
          <label for="fecha" style="font-weight: 500;">Fecha y Hora</label>
          <InputText id="fecha" v-model="formulario.fechaHora" type="datetime-local" required />
        </div>

        <Button type="submit" label="Confirmar Cita" :loading="enviando" style="margin-top: 1rem;" />
      </form>

      <Message v-if="mensajeExito" severity="success" :closable="false" style="margin-top: 1.5rem;">
        {{ mensajeExito }}
      </Message>
    </template>
  </Card>
</template>
