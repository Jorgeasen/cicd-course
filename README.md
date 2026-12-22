# Dominar CI/CD

Curso de formación en CI/CD en una sola página web. Va de los fundamentos a la seguridad de la cadena de suministro, los quality gates y las plataformas, con un caso práctico, ejercicios, un cuestionario y la preparación de certificaciones. Explica cada concepto como la cocina de un restaurante: el código es la receta, el pipeline la cocina y el quality gate el jefe de cocina en el pase.

**Curso relacionado:** [Dominar Docker](https://jorgeasen.github.io/docker-course/)

## Contenido

| Sección | Qué cubre |
|---|---|
| Fundamentos | Qué es integración, entrega y despliegue continuos |
| Anatomía de un pipeline | Disparadores, jobs, runners y artefactos; el principio que separa a un junior de un senior |
| Los 8 pilares | Build, tests y cobertura, análisis, seguridad… y qué herramienta cubre cada uno |
| Seguridad | DevSecOps y cadena de suministro |
| Quality gates | Qué debe bloquear un buen gate |
| Plataformas | GitHub Actions, Bitbucket Pipelines y GitLab CI: qué cambia entre ellas |
| Caso de estudio | Una pipeline de grado producción para un producto regulado |
| Ejercicios | Lista con progreso que se guarda |
| Para el CV | Qué puedes afirmar al terminar los ejercicios |
| Errores frecuentes | Preguntas trampa |
| Quiz | Autoevaluación |
| Glosario y chuleta | Referencia rápida |
| Certificaciones | Cuatro pistas: plataforma CI/CD, DevOps en la nube, DevSecOps y contenedores |

## Arquitectura y tecnologías

**Lenguajes:** HTML con CSS y JavaScript embebidos (100 % en `index.html`).

| Capa | Tecnología |
|---|---|
| Contenido | HTML5 semántico, una `<section>` por tema |
| Estilos | CSS propio con tema claro/oscuro (`data-theme` y `prefers-color-scheme`); fuentes Space Grotesk, Inter y JetBrains Mono de Google Fonts |
| Interacción | JavaScript vanilla en un IIFE, sin dependencias: menú móvil, scrollspy con `IntersectionObserver`, ejercicios con barra de progreso y quiz |
| Persistencia | `localStorage`: tema (`cicd-theme`), ejercicios hechos (`cicd-ex`) y respuestas del quiz (`cicd-quiz`) |

```
index.html
 ├─ <style>     tema, maquetación, barra lateral
 ├─ <nav>       índice de secciones (scrollspy)
 ├─ <main>      14 secciones del curso
 └─ <script>    tema · menú · scrollspy · progreso · quiz  ↔ localStorage
```

Es un sitio estático de un único fichero, sin compilación ni servidor. Para verlo basta con abrir `index.html` en el navegador o publicarlo en GitHub Pages (rama `master`, carpeta raíz).
