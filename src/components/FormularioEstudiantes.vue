<template>

    <div class="container">
        <h1>Formulario Estudiantes</h1>

        <form action="" id="student-form" @submit.prevent="guardar">

            <div class="form-group">
                <label for="codigo">Codigo:</label>
                <input type="text" id="codigo" v-model="codigo" name="codigo" required>
            </div>

            <div class="form-group">
                <label for="nombre">nombre:</label>
                <input type="text" id="nombre" v-model="nombre" name="nombre" required>
            </div>

            <div class="form-group">
                <label for="apellido">apellido:</label>
                <input type="text" id="apellido" v-model="apellido" name="apellido" required>
            </div>

            <div class="form-group">
                <label for="edad">edad:</label>
                <input type="text" id="edad" v-model="edad" name="edad" required>
            </div>

            <button type="submit">Guardar</button><br>
            <button type="button" @click="eliminar">Eliminar</button><br>
            <button type="button" @click="actualizar">Actualizar</button><br>
            <button type="button" @click="consultar">Consultar</button><br>

        </form>
    </div>

</template>

<script>
import axios from 'axios';

export default {
    name: 'FormularioEstudiantes',
    data() {
        return {
            codigo: '',
            nombre: '',
            apellido: '',
            edad: ''
        }
    },
    methods: {
        guardar() {
            const estudiante = {
                codigo: this.codigo,
                nombre: this.nombre,
                apellido: this.apellido,
                edad: this.edad
            };

            axios.post('http://localhost:8080/api/estudiantes', estudiante)
                .then(response => {
                    console.log('Estudiante guardado:', response.data);
                    alert('Estudiante guardado exitosamente');
                    this.codigo = '';
                    this.nombre = ''; 
                    this.apellido = '';
                    this.edad = '';
                    this.$emit('actualizar-tabla');  
                   
                })
                .catch(error => {
                    console.error('Error al guardar el estudiante:', error);
                    alert('Error al guardar el estudiante');
                    
                });
        },
        consultar() {
            axios.get('http://localhost:8080/api/estudiantes/' + this.codigo)
                .then(response => {
                    console.log('Estudiantes consultados:', response.data);
                    this.nombre = response.data.nombre;
                    this.apellido = response.data.apellido;
                    this.edad = response.data.edad;
                    
                })
                .catch(error => {
                    console.error('Error al consultar los estudiantes:', error);
                    alert('Error al consultar los estudiantes');
                    
                });
        },
        actualizar() {
            const estudiante = {
                codigo: this.codigo,
                nombre: this.nombre,
                apellido: this.apellido,
                edad: this.edad
            };

            axios.put('http://localhost:8080/api/estudiantes/' + this.codigo, estudiante)
                .then(response => {
                    console.log('Estudiante actualizado:', response.data);
                    alert('Estudiante actualizado exitosamente');
                    this.$emit('actualizar-tabla');
                })
                .catch(error => {
                    console.error('Error al actualizar el estudiante:', error);
                    alert('Error al actualizar el estudiante');
                    
                });
        },
        eliminar() {
            axios.delete('http://localhost:8080/api/estudiantes/' + this.codigo)
                .then(response => {
                    console.log('Estudiante eliminado:', response.data);
                    alert('Estudiante eliminado exitosamente');
                    this.codigo = '';
                    this.nombre = ''; 
                    this.apellido = '';
                    this.edad = '';
                    this.$emit('actualizar-tabla');
                    
                })
                .catch(error => {
                    console.error('Error al eliminar el estudiante:', error);
                    alert('Error al eliminar el estudiante');
                    
                });
        }
    }
}

</script>