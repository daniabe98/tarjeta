# Tarjeta digital · Daniel Abellán

> Mi tarjeta de presentación digital. Un espacio donde conocer mi perfil profesional, explorar mis proyectos y acceder a mis principales canales de contacto.

[Ver tarjeta digital](https://daniabe98.github.io/tarjeta/) · [Historial de cambios](CHANGELOG.md)

[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-0047FF?style=for-the-badge&logo=github&logoColor=white)](https://daniabe98.github.io/tarjeta/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)

| Modo claro | Modo oscuro |
| :---: | :---: |
| ![Tarjeta de Daniel Abellán a 360 px en modo claro](capturas/movil.png) | ![Tarjeta de Daniel Abellán a 360 px en modo oscuro](capturas/movil-oscuro.png) |

## Evolución del proyecto

Esta tarjeta digital nace de una primera versión de mi tarjeta de perfil. El objetivo de esta evolución ha sido trasladar mi identidad visual a un formato de presentación profesional, accesible y preparado para compartir.

He mantenido la esencia de la propuesta original, incorporando la identidad visual de mi portfolio, el modo oscuro automático, mejoras de accesibilidad y una metodología de desarrollo basada en GitHub.

| Antes · Tarjeta de perfil | Ahora · Tarjeta digital |
| :---: | :---: |
| ![Tarjeta original con mis tecnologías y un botón de contacto](capturas/antes.png) | ![Tarjeta actual con cinco enlaces a mi trabajo y mis canales de contacto](capturas/ordenador.png) |

He tomado ambas capturas en modo claro con una ventana de 1280 px de ancho. [Ver la versión actual en modo oscuro](capturas/ordenador-oscuro.png).

## Características

- Diseño responsive adaptado a dispositivos móviles y de escritorio.
- Identidad visual coherente con mi portfolio personal.
- Modo claro y oscuro automático según las preferencias del sistema.
- Acceso directo a mi portfolio, GitHub, LinkedIn, RELAY y correo electrónico.
- Navegación con teclado, foco visible y respeto por las preferencias de movimiento reducido.
- Metadatos Open Graph para compartir la tarjeta en redes sociales.
- Favicon personalizado y página de error 404 con enlace de regreso a la tarjeta.
- Publicación mediante GitHub Pages.

## Identidad visual y decisiones de diseño

He diseñado la tarjeta como una extensión de mi portfolio. Además de las tipografías y los colores, he conservado dos detalles de mi marca personal. Mi nombre termina con un punto azul y un pequeño cuadrado del mismo color precede a mi perfil profesional.

### Paleta de colores

He partido de los tres colores principales de mi portfolio. En [la hoja de estilos](css/estilos.css) los defino una sola vez y les asigno distintas funciones según el tema.

| Color | Código | Uso |
| --- | --- | --- |
| Carbón | `#101010` | Texto principal en modo claro y fondo de la página en modo oscuro. |
| Crema | `#f4f1e8` | Fondo de la página en modo claro, texto principal en modo oscuro y texto del botón del portfolio en ambos temas. |
| Azul eléctrico | `#0047ff` | Borde de la fotografía y fondo del botón del portfolio. En modo claro también lo uso para el punto y el cuadrado. |

### Tipografía

- **Space Grotesk** en negrita da protagonismo a mi nombre. Su tamaño se adapta al ancho de la pantalla para conservar la jerarquía en móvil.
- **Geist** sirve para la presentación y los enlaces. Uso un peso algo mayor en los enlaces para distinguir las acciones del texto descriptivo.
- **IBM Plex Mono** diferencia el perfil profesional y el pie de la tarjeta. La combinación de letras monoespaciadas y mayúsculas permite reconocer el rol de un vistazo.

### Composición y jerarquía visual

He colocado la fotografía circular en color sobre mi nombre para que quien reciba el enlace pueda identificarme antes de leer la presentación. Después del perfil, organizo los cinco enlaces en una sola columna. Destaco «Mi portfolio» con un fondo azul porque es donde presento mi trabajo con más detalle.

Limito el ancho de la tarjeta a `26rem` para mantener los enlaces cerca del centro en pantallas grandes. En móvil, cada enlace ocupa todo el ancho disponible y tiene una altura mínima de 48 px. Dejo `0.75rem` entre ellos para facilitar la pulsación y el doble de espacio entre los bloques principales.

### Modo oscuro

Con `prefers-color-scheme` adapto la tarjeta a la preferencia del sistema. Sobre el fondo carbón utilizo un gris ligeramente más claro (`#1b1b1b`) para distinguir la tarjeta del resto de la página.

He separado el azul de los detalles del azul del botón. Al aclarar el punto y el cuadrado a `#809fff`, su contraste sobre la tarjeta oscura pasa de 2,74:1 a 6,83:1. En el botón conservo el azul eléctrico porque el texto crema ya alcanza un contraste de 5,56:1 en ambos temas.

## Tecnologías utilizadas

| Tecnología o herramienta | Uso en el proyecto |
| --- | --- |
| HTML5 | Organizo el perfil y los enlaces con etiquetas semánticas y defino la vista previa de la tarjeta con metadatos Open Graph. |
| CSS3 | Distribuyo los bloques con Grid, alineo el contenido de cada enlace con Flexbox y adapto los colores mediante variables CSS. |
| SUIT CSS | Adapto esta convención a minúsculas. Uso un guion para identificar las partes de un componente (`perfil-foto`) y dos para sus modificadores (`enlace--destacado`). |
| Google Fonts | Cargo Space Grotesk, Geist e IBM Plex Mono en la tarjeta y en la página 404. |
| Bootstrap Icons | Integro los cinco iconos como SVG dentro del HTML para que hereden el color del texto con `currentColor`. Incluyo su [licencia MIT](BOOTSTRAP-ICONS-LICENSE.txt). |
| Git y GitHub | Registro los cambios en Git, organizo las tareas con issues en GitHub Projects y reviso cada entrega mediante una pull request de `dev` a `main`. |
| GitHub Pages | Publico la tarjeta desde la raíz de la rama `main`. |
| Lighthouse y Nu HTML Checker | Con Lighthouse evalúo el rendimiento, la accesibilidad, las buenas prácticas y el SEO en móvil. Con Nu HTML Checker valido los dos documentos HTML. |

### Por qué he usado solo HTML y CSS

La tarjeta reúne enlaces que el navegador ya permite abrir con el ratón, el teclado o una pantalla táctil. Con CSS resalto el enlace que recibe el foco y adapto el tema y las animaciones a las preferencias del sistema. Como estas funciones cubren las interacciones que necesito, he podido prescindir de JavaScript y de un framework de interfaz.

## Calidad y accesibilidad

### Lighthouse en móvil

Me propuse alcanzar al menos 95 puntos en cada categoría. Al analizar la [tarjeta publicada](https://daniabe98.github.io/tarjeta/) con Lighthouse en modo móvil, obtuve los siguientes resultados.

| Rendimiento | Accesibilidad | Buenas prácticas | SEO |
| :---: | :---: | :---: | :---: |
| 98 | 100 | 100 | 100 |

![Informe de Lighthouse en modo móvil con las cuatro puntuaciones](capturas/lighthouse.png)

### Validación del HTML

Validé la tarjeta y la página de error con Nu HTML Checker, el validador HTML del W3C, ejecutado en local. El primer análisis detectó una advertencia por el doble guion de `enlace--destacado` dentro de un comentario HTML. Reformulé el comentario y conservé el nombre de la clase. Al repetir la validación, ambos documentos quedaron sin errores ni advertencias.

[Ver validación de index.html](capturas/validacion-index.png) · [Ver validación de 404.html](capturas/validacion-404.png)

### Pruebas de navegación

Complementé la auditoría automática con pruebas de uso en Chrome.

- **Teclado.** Recorrí los cinco enlaces con `Tab` y `Mayús + Tab` en ambos temas. Comprobé que el contorno del foco se distinguía también sobre el botón azul del portfolio.
- **Movimiento reducido.** Verifiqué que las flechas permanecían quietas y que el subrayado seguía indicando qué enlace estaba bajo el puntero.
- **Pantallas pequeñas.** Probé anchos de 320, 360, 375, 390 y 412 px en modo claro y oscuro. En todos los casos pude consultar la tarjeta sin desplazarme horizontalmente.
- **Enlaces.** Comprobé el acceso al portfolio, GitHub y RELAY. Abrí LinkedIn manualmente y revisé el formato del enlace de correo.
- **Página 404.** Probé una dirección inexistente en GitHub Pages y comprobé que cargaba los estilos. En la prueba local, activé «Volver a mi tarjeta» con `Enter` desde una ruta anidada.

## Estructura del proyecto

```text
tarjeta/
├── index.html                    # Perfil profesional y enlaces de contacto
├── 404.html                      # Página de error con enlace de regreso
├── css/                          # Estilos compartidos por ambas páginas
│   └── estilos.css               # Colores, tipografías, distribución y temas
├── img/                          # Imágenes que utiliza la tarjeta
│   ├── avatar.webp               # Fotografía de perfil
│   ├── favicon.svg               # Icono de la pestaña con mis iniciales
│   └── og.png                    # Vista previa al compartir el enlace
├── capturas/                     # Evolución visual e informes de calidad
├── .gitignore                    # Reglas para excluir archivos locales de Git
├── BOOTSTRAP-ICONS-LICENSE.txt   # Licencia de los iconos
├── CHANGELOG.md                  # Historial de cambios por versión
├── LICENSE                       # Licencia MIT del proyecto
└── README.md                     # Presentación y documentación del proyecto
```

## Ejecución en local

Si ya tienes una copia del proyecto, abre la carpeta y elige una de las dos opciones. Para descargarlo con Git, ejecuta estos comandos en una terminal.

```bash
git clone https://github.com/daniabe98/tarjeta.git
cd tarjeta
```

### Opción 1. Visual Studio Code y Live Server

1. Abre la carpeta `tarjeta` en Visual Studio Code.
2. Instala la extensión **Live Server** de Ritwick Dey si aún no la tienes.
3. En el explorador de archivos del editor, haz clic derecho sobre `index.html` y selecciona **Open with Live Server**.

Esta opción resulta útil al editar el proyecto porque el navegador se actualiza al guardar los cambios.

### Opción 2. Apertura directa

Abre `index.html` con tu navegador. Puedes consultar la tarjeta sin instalar extensiones ni iniciar un servidor.

En ambos casos necesitas conexión a Internet para cargar las tipografías de Google Fonts. Sin conexión, el navegador utiliza las fuentes alternativas definidas en el CSS.

> **Página 404.** Las rutas de los estilos, el favicon y el enlace de regreso parten de `/tarjeta/`. Para comprobar cómo responde GitHub Pages ante una dirección inexistente, abre [esta ruta de prueba](https://daniabe98.github.io/tarjeta/a/b) y pulsa «Volver a mi tarjeta».

## Metodología de trabajo con Git y GitHub

### Estrategia de ramas

He trabajado en `dev` para poder probar cada cambio antes de publicarlo. GitHub Pages toma los archivos de `main`, así que he utilizado las pull requests para decidir qué cambios estaban listos para llegar a la tarjeta pública.

```mermaid
flowchart TD
    A[Defino la issue y sus criterios] --> B[Desarrollo y pruebo en dev]
    B --> C[Abro una pull request de dev a main]
    C --> D{¿Supera la revisión?}
    D -->|No| B
    D -->|Sí| E[Integro los cambios en main]
    E --> F[GitHub cierra la issue vinculada]
    E --> G[Sincronizo dev con main]
    E --> H[Compruebo el despliegue en GitHub Pages]
```

### Planificación mediante issues

Dividí el proyecto en diez tareas. En cada issue describí el objetivo y preparé una lista de criterios para comprobar el resultado. Por ejemplo, en la [issue #8](https://github.com/daniabe98/tarjeta/issues/8) fijé un mínimo de 95 puntos en cada categoría de Lighthouse antes de hacer la auditoría.

Utilicé las etiquetas para distinguir la configuración (`chore`), las mejoras (`enhancement`), el diseño (`design`), la accesibilidad (`accessibility`), la calidad (`quality`), la documentación (`documentation`) y la publicación (`release`). Una tarea podía llevar varias etiquetas. La del modo oscuro combinaba `design` y `enhancement`.

[Ver la captura de las ocho primeras issues cerradas](capturas/issues.png)

### Milestone de la primera versión

Agrupé las diez issues en el [milestone v1.0.0](https://github.com/daniabe98/tarjeta/milestone/1), con fecha objetivo del 28 de diciembre de 2026. Así pude consultar qué faltaba para publicar la primera versión estable, incluida la documentación.

### Tablero de GitHub Projects

Organicé el trabajo en un tablero Kanban con cuatro columnas.

| Estado | Cuándo sitúo ahí la tarea |
| --- | --- |
| Pendiente | He definido el objetivo y los criterios de aceptación. |
| En desarrollo | Empiezo a trabajar en la tarea en `dev`. |
| En revisión | Abro la pull request y reviso los cambios y las pruebas. |
| Completado | Los cambios se han integrado en `main` y la issue está cerrada. |

Tomé esta captura mientras preparaba la documentación. La issue #9 estaba en desarrollo y la #10, dedicada a la primera versión estable, seguía pendiente.

![Tablero con ocho tareas completadas, una en desarrollo y una pendiente](capturas/proyecto.png)

### Conventional Commits

Para que el historial se pueda leer de un vistazo, utilizo el formato `tipo(ámbito): descripción`. El tipo indica el propósito del cambio y el ámbito identifica la parte del proyecto afectada. Estos son tres ejemplos del [historial de commits](capturas/commits.png).

```text
chore(repo): Configura los archivos ignorados
feat(css): Implementa el modo oscuro automático
test(html): Valida la calidad de la tarjeta
```

### Pull requests y cierre de issues

La [PR #12](https://github.com/daniabe98/tarjeta/pull/12) reunió dos tareas relacionadas, la estructura HTML y la optimización de la fotografía. Al integrarla en `main`, se cerraron las issues #2 y #3.

En cambio, para la [issue #7](https://github.com/daniabe98/tarjeta/issues/7) separé los metadatos y el favicon de la página 404 en dos commits. En ambos escribí `Refs #7` para vincularlos a la tarea. Reservé `Closes #7` para la descripción de la [PR #16](https://github.com/daniabe98/tarjeta/pull/16), de modo que GitHub cerró la issue al integrar los dos cambios.

Después de cada integración, sincronizo `dev` con `main` y compruebo el despliegue. En la PR #16 también probé una ruta inexistente en la web publicada para verificar que la página 404 cargaba sus estilos y permitía volver a la tarjeta.

[Ver la captura de las pull requests integradas](capturas/pull-requests.png)

## Uso de inteligencia artificial

Durante el desarrollo de este proyecto he utilizado ChatGPT y Codex, de OpenAI, como herramientas de apoyo al aprendizaje y al desarrollo.

Su utilización ha abarcado la planificación y organización del repositorio, la revisión de código HTML y CSS, la explicación de conceptos técnicos, la evaluación de alternativas de diseño, las pruebas de calidad y la elaboración de documentación.

He trabajado de forma progresiva, revisando las propuestas, solicitando explicaciones sobre las decisiones técnicas y participando en la definición de la identidad visual, la estructura y el comportamiento de la tarjeta.

## Aprendizajes

Este proyecto me ha permitido profundizar en el desarrollo de interfaces web, prestando especial atención a aspectos que van más allá de la presentación visual, como la accesibilidad, el rendimiento y la experiencia de usuario.

He aprendido a organizar los estilos mediante variables CSS, implementar un modo oscuro automático, mejorar la accesibilidad de los elementos interactivos y evaluar la calidad de una página mediante herramientas de auditoría y validación.

Uno de los aprendizajes más importantes ha sido incorporar una metodología de trabajo profesional con Git y GitHub, planificando las tareas mediante issues, gestionando el desarrollo mediante ramas y manteniendo un historial de cambios organizado y trazable.

## Autoría

**Daniel Abellán**<br>
Desarrollador Backend · DevOps

[Portfolio](https://daniabe98.github.io/) · [GitHub](https://github.com/daniabe98)

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE).

Los iconos utilizados pertenecen a Bootstrap Icons y se distribuyen bajo su correspondiente [licencia MIT](BOOTSTRAP-ICONS-LICENSE.txt).
