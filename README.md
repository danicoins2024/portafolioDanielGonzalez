Portfolio Profesional - Agustín Daniel González

Este repositorio contiene el desarrollo de mi portfolio web personal, creado para presentar mis proyectos, conocimientos técnicos y experiencia como desarrollador Frontend.

El objetivo principal del sitio es ofrecer una navegación rápida, una interfaz moderna y una estructura escalable que permita incorporar nuevos proyectos y tecnologías a medida que continúo creciendo profesionalmente.

El portfolio fue desarrollado priorizando buenas prácticas de desarrollo web, accesibilidad, rendimiento y una experiencia de usuario clara tanto para reclutadores como para potenciales clientes.

Tecnologías utilizadas
HTML5
CSS3
JavaScript (ES6+)
Bootstrap 5 (personalizado)
Web Components
LocalStorage
Responsive Design
Funcionalidades
Diseño responsive adaptable a dispositivos móviles, tablets y escritorio.
Navegación mediante componentes reutilizables.
Página de proyectos con sistema de búsqueda y filtrado.
Vista individual para cada proyecto utilizando parámetros en la URL.
Formulario de contacto con validaciones y almacenamiento local.
Arquitectura modular para facilitar el mantenimiento y futuras mejoras.
Optimización de estilos mediante un sistema centralizado de variables CSS.
Estructura del proyecto
portfolio/
│
├── index.html
├── about.html
├── projects.html
├── project.html
├── contact.html
├── 404.html
│
├── css/
│   ├── design-system.css
│   ├── components.css
│   └── main.css
│
├── js/
│   ├── app.js
│   ├── utils.js
│   └── components/
│       ├── Navbar.js
│       ├── Footer.js
│       ├── ProjectCard.js
│       └── ContactForm.js
│
├── data/
│   └── portfolioData.js
│
└── assets/
Decisiones de desarrollo

Durante el desarrollo opté por una arquitectura basada en JavaScript Vanilla y Web Components para mantener el proyecto liviano, sin depender de frameworks externos.

Bootstrap se utilizó únicamente como base para la grilla y algunos componentes, personalizando completamente su apariencia mediante variables CSS para construir una identidad visual propia.

Toda la información del portfolio se encuentra centralizada en un único archivo de datos, lo que simplifica la incorporación de nuevos proyectos y facilita el mantenimiento del sitio.

Objetivos del proyecto

Este portfolio busca mostrar:

capacidad para desarrollar interfaces modernas;
organización de código;
reutilización de componentes;
buenas prácticas de HTML semántico;
conocimientos de JavaScript moderno;
diseño responsive;
escalabilidad del proyecto.
Cómo ejecutar el proyecto

Clonar el repositorio:

git clone https://github.com/danicoins2024/portafolioDanielGonzalez.git

Ingresar al proyecto:

cd portafolioDanielGonzalez

Iniciar un servidor local:

npx http-server -p 8080

Abrir en el navegador:

http://localhost:8080
Próximas mejoras
Integración con un servicio de envío de correos.
Panel de administración para proyectos.
Modo claro/oscuro.
Internacionalización (ES / EN).
Optimización SEO.
Animaciones avanzadas.
Autor

Agustín Daniel González

Desarrollador Frontend

GitHub:
https://github.com/danicoins2024
