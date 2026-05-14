<template>

<div class="container">
    <h1>Tabla Estudiantes</h1>

    <table>

        <thead>
            <tr>
                <th>codigo</th>
                <th>nombre</th>
                <th>apellido</th>
                <th>edad</th>
            </tr>
        </thead>

        <tbody>

            <tr v-for="estudiante in estudiantes" :key="estudiante.codigo">
                <td>{{ estudiante.codigo }}</td>
                <td>{{ estudiante.nombre }}</td>
                <td>{{ estudiante.apellido }}</td>
                <td>{{ estudiante.edad }}</td>
            </tr>
        </tbody>

    </table>
</div>

</template>

<script>
import axios from 'axios';

export default {
    name: 'TablaEstudiantes',
    data() {
        return {
            estudiantes: []
        }
    },
    methods: {
        obtenerEstudiantes() {
            axios.get('http://localhost:8080/api/estudiantes/listar')
                .then(response => {
                    this.estudiantes = response.data;
                })
                .catch(error => {
                    console.error('Error al obtener los estudiantes:', error);
                });
        }
    },
    mounted() {
        this.obtenerEstudiantes();
    }
}

</script>