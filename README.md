<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Formulario</title>
</head>
<body>

    <h1>Inscripción a curso</h1>

    <form action="#" method="post">

        <h2>Datos Generales</h2>

        <label>Nombre(s):</label><br>
        <input type="text" name="nombre" required><br><br>

        <label>Apellidos:</label><br>
        <input type="text" name="apellidos" required><br><br>

        <label>Correo:</label><br>
        <input type="email" name="correo" required><br><br>

        <label>Edad:</label><br>
        <input type="number" name="edad" min="1" max="100" required><br><br>

        <label>Contraseña:</label><br>
        <input type="password" name="password" required><br><br>

        <h3>Género</h3>
        <input type="radio" name="genero" value="masculino"> Masculino<br>
        <input type="radio" name="genero" value="femenino"> Femenino<br><br>

        <h2>Cursos</h2>

        <input type="checkbox" name="curso" value="programacion_estructurada">
        Programación Estructurada<br>

        <input type="checkbox" name="curso" value="matematicas_discretas">
        Matemáticas Discretas<br>

        <input type="checkbox" name="curso" value="programacion_web">
        Programación Web Estática<br>

        <input type="checkbox" name="curso" value="historia_computacion">
        Historia de la Computación<br><br>

        <h2>Comentarios</h2>
        <textarea name="comentarios" rows="5" cols="40" placeholder="Escribe aquí tus comentarios..."></textarea>
        <br><br>

        <input type="submit" value="Enviar">
        <input type="reset" value="Limpiar">

    </form>

</body>
</html>
