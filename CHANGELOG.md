# Historial de cambios

Este archivo recoge los cambios más relevantes de la tarjeta digital. El formato sigue las recomendaciones de [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).

## [1.1.0] - 2026-12-30

### Añadido

- Acceso «Mi CV» debajo de «Mi portfolio» para consultar el [currículum web](https://daniabe98.github.io/cv/) y descargarlo en PDF ([daniabe98/cv#8](https://github.com/daniabe98/cv/issues/8)).

## [1.0.0] - 2026-12-25

### Añadido

- Publicación automática en GitHub Pages al integrar cambios en `main` ([#1](https://github.com/daniabe98/tarjeta/issues/1)).
- Accesos directos al portfolio, GitHub, LinkedIn, RELAY y correo electrónico desde la tarjeta ([#2](https://github.com/daniabe98/tarjeta/issues/2)).
- Modo oscuro automático según las preferencias del sistema ([#5](https://github.com/daniabe98/tarjeta/issues/5)).
- Indicadores de foco para navegar con el teclado y compatibilidad con la preferencia de movimiento reducido ([#6](https://github.com/daniabe98/tarjeta/issues/6)).
- Vista previa al compartir el enlace, favicon con las iniciales DA y página 404 con acceso de vuelta a la tarjeta ([#7](https://github.com/daniabe98/tarjeta/issues/7)).
- Guía de ejecución local, comparativa visual de las dos tarjetas y documentación del flujo de trabajo en GitHub ([#9](https://github.com/daniabe98/tarjeta/issues/9)).

### Cambiado

- La fotografía de perfil pasa de PNG a WebP con un tamaño de 224 × 224 píxeles para reducir el peso del archivo ([#3](https://github.com/daniabe98/tarjeta/issues/3)).
- La tarjeta adopta los colores y las tipografías del portfolio. Los enlaces se distribuyen en una columna que se adapta al ancho de la pantalla ([#4](https://github.com/daniabe98/tarjeta/issues/4)).

### Corregido

- Se eliminó una advertencia de Nu HTML Checker al reformular el comentario que explicaba el doble guion de SUIT CSS. El nombre de la clase `enlace--destacado` se mantiene intacto ([#8](https://github.com/daniabe98/tarjeta/issues/8)).
