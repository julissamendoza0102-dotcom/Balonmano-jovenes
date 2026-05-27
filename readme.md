# 🤾‍♂️ ¡Aprende Balonmano! — Infografía Interactiva PWA para Niños

Una Aplicación Web Progresiva (PWA) de código abierto y autocontenida en un único archivo HTML, diseñada específicamente como recurso educativo interactivo para niños y niñas de **8 a 12 años** (Educación Primaria). El objetivo del proyecto es transmitir las reglas fundamentales del balonmano de forma lúdica, accesible y veloz.

---

## 📚 Fuentes de Información y Atribución

Este recurso digital fue desarrollado recopilando datos técnicos, históricos y pedagógicos de las siguientes fuentes oficiales de investigación y divulgación periodística:

1. **Stanford University Open Virtual Assistant Lab (STORM Project)** * **Documento de Referencia:** *Handball, originating in Greece, became a 7-player sport after WWI. Barcelona is its most successful team, winning six European Cups.* * **URL Oficial:** [https://storm.genie.stanford.edu/article/1594149](https://storm.genie.stanford.edu/article/1594149)  
   * **Aporte Técnico:** Datos de la evolución histórica del deporte desde la Antigua Grecia, la transición post-Primera Guerra Mundial hacia el formato actual de 7 jugadores en cancha, y el registro de hitos globales (como las Copas de Europa obtenidas por el FC Barcelona).

2. **Infografía Gráfica y Reportajes de "EL MUNDO"** * **Coordinación y Autoría:** F.A. Anguis / Textos de Carolina G. Miranda / Gráficos de EL MUNDO.  
   * **Aporte Técnico:** Dimensiones reglamentarias de la pista de juego (40m x 20m), la delimitación del área crítica de 6 metros, las mecánicas de lanzamiento (suspensión, apoyo y cadera) y el perfil reglamentario del portero y los defensores según las directrices institucionales de la IHF.

---

## 🎓 Fundamentos Pedagógicos (Criterios de Richard Mayer)

El diseño de la interfaz y la disposición de los bloques de información se estructuraron de manera estricta bajo los **Principios de Diseño Multimedia de Richard Mayer** enfocados en la neuroeducación infantil:

* **Principio de Coherencia:** Se eliminó cualquier elemento decorativo superfluo, música de fondo innecesaria o animaciones complejas que pudieran generar una sobrecarga cognitiva en el alumno. Cada tarjeta contiene un máximo de 2 a 3 líneas de texto directo.
* **Principio de Contigüidad Espacial:** Los textos explicativos están integrados directamente al lado de los iconos y números de referencia para que el cerebro infantil procese la información en un solo golpe de vista.
* **Principio de Redundancia:** Las explicaciones visuales (como el mapa interactivo en SVG y el avatar de "Leo el León") actúan en redundancia armoniosa con el texto escrito para consolidar el aprendizaje significativo de la regla de los 3 pasos y la zona de portería.
* **Estructura Lineal:** No existen menús de navegación complejos que desvíen la atención. La aplicación se recorre exclusivamente de arriba hacia abajo (scroll vertical), garantizando un flujo narrativo claro.

---

## 🛠️ Especificaciones Técnicas y Arquitectura

* **Tecnologías:** HTML5, CSS3 Moderno, JavaScript Vanilla (ES6) y componentes grid/flexbox mediante Bootstrap 5.3 (vía CDN distribuido).
* **Gráficos Autónomos:** La cancha de juego está renderizada nativamente mediante un elemento **SVG** adaptativo con iconos emoji incrustados, garantizando nitidez perfecta en pantallas Retina, 4K y dispositivos móviles pequeños sin ralentizar la carga física de imágenes pesadas.
* **Sistema de Quiz Dinámico:** Un mini-juego de evaluación formativa de 4 preguntas rotativas con validación inmediata de respuestas por cambio de estado de color CSS (`correct` / `wrong`) con un sistema acumulativo de 100 puntos totales.
* **Accesibilidad (A11y):** * Diámetros y objetivos táctiles garantizados superiores a `44x44px` para dedos pequeños sobre pantallas táctiles.
  * Respeto estricto a las preferencias del usuario que tengan activa la directiva CSS `@media (prefers-reduced-motion: reduce)`, desactivando transiciones automáticas o rebotes de pantalla.
* **Capacidades PWA (Progressive Web App):** * **Manifest Embebido:** Configurado directamente mediante una cadena Base64 en la cabecera para posibilitar la instalación nativa como aplicación móvil en Android, iOS y Escritorio.
  * **Service Worker Inline:** Incluido dinámicamente mediante un contenedor `Blob` de JavaScript. Maneja el almacenamiento en caché local de las fuentes del sistema y estilos para que la infografía y su sistema de juegos sigan operando **100% offline** (sin conexión a Internet) en entornos rurales o escuelas con conectividad limitada.

---

## ✏️ Datos del Desarrollador / Créditos de Autoría

Este recurso digital fue empaquetado bajo los requerimientos técnicos de la asignatura de Recursos Digitales en la Educación:

* **Autor / Estudiante:** Amelia Mendoza
* **Institución:** Institución Educativa Superior
* **Año de Elaboración:** 2026
* **Licencia:** Material con fines estrictamente educativos y de divulgación escolar.