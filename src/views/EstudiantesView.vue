<template>

    <div class="estudiante">

        <div class="components">

            <FormularioEstudiantes/>
            <TablaEstudiantes/>

        </div>

    </div>

</template>

<script>

import FormularioEstudiantes from '@/components/FormularioEstudiantes.vue';
import TablaEstudiantes from '@/components/TablaEstudiantes.vue';

export default {

    name: "EstudiantesView",

    components: {
        FormularioEstudiantes,
        TablaEstudiantes
    }

}

</script>

<style>

</style>