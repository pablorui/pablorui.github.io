# Portfolio de Pablo Ruiz Villagordo

![El PC encendido sobre el escritorio](og.jpg)

Portfolio interactivo en 3D: una torre de ordenador que se enciende, se abre y se desmonta. Cada componente presenta una parte de mi trayectoria profesional.

**Enlace:** https://pablorui.github.io/

## Funcionalidades

- Encender el PC y pulsar cada pieza: CPU (sobre mí), RAM (trayectoria), SSD (aprendizajes), NPU (inteligencia artificial), GPU (proyectos) y fuente (contacto).
- Seguir la visita guiada.
- Escribir en la terminal del monitor. Empieza por `ayuda`.
- Cambiar entre español e inglés, y entre noche y día.
- Descargar el CV en PDF, en los dos idiomas.
- Leerlo todo como texto, también sin WebGL.

## Desarrollo técnico

Una sola página, `index.html`, con [three.js](https://threejs.org/) y JavaScript, sin compilación. El CV se genera con [jsPDF](https://github.com/parallax/jsPDF). Desarrollado con el apoyo de herramientas de inteligencia artificial.

Para verlo en local, abra `index.html` en el navegador (necesita conexión para cargar three.js).
