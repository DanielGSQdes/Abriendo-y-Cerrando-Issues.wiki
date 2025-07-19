<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <title>Explicación de mi Mini Proyecto Web</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f8ff;
            padding: 20px;
            line-height: 1.6;
        }
        h1 {
            color: #333;
        }
        pre {
            background-color: #eef;
            padding: 10px;
            border-radius: 5px;
            overflow-x: auto;
        }
        .section {
            margin-bottom: 20px;
        }
    </style>
</head>
<body>
    <h1>¿Qué hace este mini proyecto web?</h1>
    
    <div class="section">
        <h2>Descripción general</h2>
        <p>Este es un pequeño sitio web que muestra un mensaje de bienvenida y un botón. Cuando haces clic en el botón, el color de fondo de la página cambia a un color aleatorio.</p>
    </div>
    
    <div class="section">
        <h2>Componentes principales</h2>
        <ul>
            <li><strong>HTML:</strong> Define la estructura de la página, incluyendo un encabezado, un párrafo y un botón.</li>
            <li><strong>CSS:</strong> Estiliza la página, estableciendo la fuente, el color de fondo y el estilo del texto y botones.</li>
            <li><strong>JavaScript:</strong> Añade interactividad. Cuando haces clic en el botón, genera un color aleatorio y cambia el fondo de la página a ese color.</li>
        </ul>
    </div>
    
    <div class="section">
        <h2>¿Cómo funciona?</h2>
        <ol>
            <li>El usuario ve un mensaje de bienvenida y un botón que dice "Cambiar color de fondo".</li>
            <li>Al hacer clic en el botón, se ejecuta una función JavaScript que genera un color hexadecimal aleatorio.</li>
            <li>Luego, ese color se aplica como el nuevo color de fondo de la página, creando un efecto dinámico y divertido.</li>
        </ol>
    </div>
    
    <div class="section">
        <h2>Resumen del código</h2>
        <pre>
&lt;button id="colorButton"&gt;Cambiar color de fondo&lt;/button&gt;

&lt;script&gt;
document.getElementById('colorButton').addEventListener('click', function() {
    document.body.style.backgroundColor = getRandomColor();
});

function getRandomColor() {
    const letters = '0123456789ABCDEF';
    let color = '#';
    for (let i = 0; i < 6; i++) {
        color += letters[Math.floor(Math.random() * 16)];
    }
    return color;
}
&lt;/script&gt;
        </pre>
    </div>
    
    <p>¡Y eso es todo! Es un ejemplo sencillo pero efectivo para aprender cómo HTML, CSS y JavaScript trabajan juntos para crear páginas web interactivas.</p>
</body>
</html>
