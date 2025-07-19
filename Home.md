¿Qué hace este mini proyecto web?
Descripción general

Este es un pequeño sitio web que muestra un mensaje de bienvenida y un botón. Cuando haces clic en el botón, el color de fondo de la página cambia a un color aleatorio.

Componentes principales
HTML: Define la estructura de la página, incluyendo un encabezado, un párrafo y un botón.
CSS: Estiliza la página, estableciendo la fuente, el color de fondo y el estilo del texto y botones.
JavaScript: Añade interactividad. Cuando haces clic en el botón, genera un color aleatorio y cambia el fondo de la página a ese color.
¿Cómo funciona?
El usuario ve un mensaje de bienvenida y un botón que dice "Cambiar color de fondo".
Al hacer clic en el botón, se ejecuta una función JavaScript que genera un color hexadecimal aleatorio.
Luego, ese color se aplica como el nuevo color de fondo de la página, creando un efecto dinámico y divertido.
Resumen del código
<button id="colorButton">Cambiar color de fondo</button>

<script>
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
</script>
        

¡Y eso es todo! Es un ejemplo sencillo pero efectivo para aprender cómo HTML, CSS y JavaScript trabajan juntos para crear páginas web interactivas.