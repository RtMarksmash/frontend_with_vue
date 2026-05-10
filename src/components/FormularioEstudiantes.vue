<template>

    <div class="container">
        <h1>Formulario Estudiantes</h1>

        <form action="" id="student-form">

            <div class="form-group">
                <label for="codigo">Codigo:</label>
                <input type="text" id="codigo" name="codigo" required>
            </div>

            <div class="form-group">
                <label for="nombre">nombre:</label>
                <input type="text" id="nombre" name="nombre" required>
            </div>

            <div class="form-group">
                <label for="apellido">apellido:</label>
                <input type="text" id="apellido" name="apellido" required>
            </div>

            <div class="form-group">
                <label for="edad">edad:</label>
                <input type="text" id="edad" name="edad" required>
            </div>

            <button type="submit">Guardar</button>
            <button type="button">Eliminar</button>
            <button type="button">Actualizar</button>
            <button type="button">Consul</button>

        </form>
    </div>

</template>

<script>
</script>