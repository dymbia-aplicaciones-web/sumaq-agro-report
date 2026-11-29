# Capítulo IV: Product Design

## 4.1. Style Guidelines

### 4.1.1. General Style Guidelines
El diseño visual
de la plataforma **SumaqAgro** se inclina hacia una estética moderna, limpia e intuitiva, en línea con nuestro compromiso de ofrecer soluciones agrotecnológicas que transmitan innovación, sostenibilidad, confianza y cercanía. Nuestro objetivo es crear una experiencia digital que sea tanto eficiente como cercana y profesional para los agricultores, cooperativas e ingenieros agrónomos.

En esta sección, detallaremos cada uno de los elementos visuales y de estilo que guían el desarrollo de la aplicación SumaqAgro, siempre siguiendo los principios de Diseño de Experiencia de Usuario (UX) e Interfaz de Usuario (UI) para garantizar la máxima usabilidad, legibilidad y accesibilidad (a11y).

**Branding**

El logo principal de **SumaqAgro**, un nombre que evoca la unión entre la naturaleza y la tecnología aplicada al sector agrícola. Nuestro propósito es ser un puente tecnológico para el campo, ofreciendo una solución integral de monitoreo satelital de precisión para agricultores, cooperativas e ingenieros agrónomos. El branding se enfoca en transmitir innovación, sostenibilidad, confianza y cercanía, valores esenciales para quienes buscan integrar la tecnología en el desarrollo del sector agrotecnológico.

![SumaqAgro-Logo](assets/img/chapter-IV/logo-sumaqagro.png)

**Imagotipo Horizontal (Versión Web / Sidebar):** Diseñado específicamente para integrarse en la barra lateral (*sidebar*) e interfaz principal de la plataforma web, esta versión organiza de manera lineal el isotipo de la marca, el tipograma **SumaqAgro** y el eslogan *"Cultivando un mejor mañana"*, optimizando el espacio horizontal para garantizar máxima legibilidad, elegancia y un reconocimiento de marca inmediato en pantallas de alta resolución.
![SumaqAgroaa-LogoWeb](assets/img/chapter-IV/logo SumaqAgro Web.png)

**Typography**

La identidad tipográfica de SumaqAgro utiliza fuentes sans-serif seleccionadas de Google Fonts, elegidas por su alta legibilidad, apariencia moderna y óptima compatibilidad con entornos digitales navegables. La combinación de **Poppins** como tipografía principal e **Inter** como tipografía secundaria permite establecer una jerarquía visual clara e intuitiva entre títulos, contenidos informativos y elementos de interfaz, garantizando el cumplimiento de los estándares de accesibilidad web (a11y).

**Fuente principal: Poppins**

Se utiliza principalmente en encabezados y títulos, aportando un estilo geométrico y contemporáneo que refuerza la identidad visual de SumaqAgro:
- **Títulos principales (H1 / Sección heading):** Poppins Bold, 40 px en versión de escritorio / 28 px en móvil (Ejemplo: “Cultiva con Información”).
- **Títulos de secciones (H2 / Sub-headings):** Poppins SemiBold, 32 px en escritorio / 24 px en móvil (Ejemplo: “Nuestro Impacto en el Campo”).
- **Títulos de tarjetas o bloques (H3):** Poppins Medium, 20 px.
- **Subtítulos internos (H4):** Poppins Medium o SemiBold, entre 18 px y 20 px según el contexto.

**Fuente secundaria: Inter**

Se utiliza en bloques de lectura, etiquetas, botones, formularios y componentes de la interfaz gráfica debido a su extraordinaria claridad y rendimiento de lectura en pantallas de diversas resoluciones:
- **Párrafos principales (Body 1):** Inter Regular, 16 px.
- **Textos secundarios, subtítulos y Footer (Body 2):** Inter Regular, 14 px.
- **Botones y llamadas a la acción (Button Text / CTA):** Inter SemiBold, 16 px.
- **Etiquetas de formularios o elementos de interfaz (Labels):** Inter Medium, 14 px.

![typography-poppins](assets/img/chapter-IV/typography-poppins.png)
![typography-inter](assets/img/chapter-IV/typography-inter.png)

Esta combinación y jerarquía tipográfica permite mantener una experiencia de usuario consistente, altamente accesible, clara y profesional a través de los distintos dispositivos y secciones de la plataforma.

**Colors**

La interfaz web utilizará una paleta de colores basada principalmente en tonos **teal, verdes y neutros**, complementados con colores de estado para comunicar acciones, advertencias y errores.

- **Color primario:** se utilizarán tonos teal como color principal de identidad visual. Estos colores estarán presentes en elementos destacados de la interfaz, estados activos, componentes principales y elementos interactivos.

- **Color secundario:** los tonos verdes se emplearán como complemento del color principal, especialmente en botones, indicadores positivos, elementos relacionados con el estado de los cultivos y acciones secundarias.

- **Colores neutros:** se utilizarán tonos grises y blancos para mantener una interfaz limpia y facilitar la lectura del contenido. El fondo general de las vistas empleará tonos claros, mientras que componentes como el **sidebar utilizarán un fondo blanco** para diferenciar claramente la navegación del área principal de trabajo.

- **Superficies y tarjetas:** las tarjetas y contenedores de información utilizarán principalmente fondos blancos o tonos neutros claros. Algunos componentes importantes podrán utilizar fondos oscuros pertenecientes a la paleta principal para generar mayor jerarquía visual.

- **Navegación:** el menú lateral mantendrá una apariencia clara, utilizando fondo blanco y colores verdes o teal para identificar opciones seleccionadas, iconos y elementos interactivos.

- **Estados del sistema:** se utilizarán colores específicos para comunicar información importante:
  - **Rojo:** errores, acciones incorrectas o situaciones que requieren atención inmediata.
  - **Amarillo:** advertencias o situaciones que necesitan precaución.
  - **Verde:** estados correctos, disponibles, saludables o confirmaciones exitosas.

- **Contraste y legibilidad:** los colores oscuros serán utilizados principalmente para textos y elementos destacados, mientras que los tonos claros servirán como fondos y superficies, buscando mantener un contraste adecuado y una lectura sencilla en toda la aplicación.

![color-pallete](assets/img/chapter-IV/colors.png)

**Spacing**

SumaqAgro utiliza un sistema de espaciado basado en múltiplos de 8 px, permitiendo mantener una interfaz ordenada, consistente y fácil de adaptar a diferentes tamaños de pantalla. Este sistema se aplica en márgenes, paddings, separación entre componentes y distribución de contenido.

*   **4 px – Extra Small (XS):** Separaciones mínimas entre elementos relacionados, como iconos y texto.
*   **8 px – Small (S):** Espaciado interno pequeño, utilizado en botones, etiquetas y elementos compactos.
*   **16 px – Medium (M):** Espaciado estándar entre textos, campos de formulario y elementos dentro de una tarjeta.
*   **24 px – Large (L):** Separación entre grupos de contenido, tarjetas o bloques relacionados.
*   **32 px – Extra Large (XL):** Espaciado entre secciones internas o componentes principales.
*   **48 px – 2XL:** Utilizado para separar bloques importantes dentro de una misma sección.
*   **64 px – 3XL:** Recomendado para la separación vertical entre secciones principales de la página.
*   **80 px – 4XL:** Puede utilizarse en secciones amplias como Hero, Features o Call to Action en versión Desktop.

**Tono de Comunicación**

La voz y el tono de SumaqAgro están diseñados para ser tan claros, cercanos y confiables como nuestra plataforma. Nuestro objetivo es conectar con agricultores, cooperativas y profesionales del sector agrícola de manera empática, accesible y profesional.

* **Tono: Empático y cercano.** Buscamos reconocer y comprender las principales dificultades del trabajo agrícola, como heladas, sequías, plagas, estrés hídrico o la toma de decisiones basada en información limitada, transmitiendo comprensión y apoyo frente a estos desafíos.

* **Actitud: Profesional y confiable.** Explicamos conceptos técnicos —como el índice NDVI, monitoreo satelital o análisis de cultivos— de manera sencilla pero precisa, relacionándolos con beneficios concretos como la reducción de pérdidas, la optimización de recursos y la mejora de la productividad.

* **Lenguaje: Claro y directo.** Evitamos términos innecesariamente complejos y empleamos mensajes breves orientados a la acción. Las llamadas a la acción (CTAs) indican claramente lo que el usuario puede realizar mediante frases como “Registrar mi parcela”, “Ver estado del cultivo” o “Consultar alertas”.

* **Voz: Experta y facilitadora.** Posicionamos a SumaqAgro como una herramienta moderna para la transformación agrícola, manteniendo siempre una comunicación accesible que prioriza los beneficios prácticos que la plataforma ofrece en el día a día.

**Dimensiones del tono de voz**

Siguiendo las cuatro dimensiones del tono de voz, SumaqAgro se ubica de la siguiente manera:

* **Divertido / Serio → Serio.** Las decisiones del productor afectan su cosecha y sus ingresos, por lo que se evitan los chistes y el lenguaje informal en alertas, costos y recomendaciones.
* **Formal / Casual → Casual.** Se usa un trato cercano y en segunda persona (“Tu cultivo tiene buen vigor”, “¡Buen día, Guillermo!”), con frases cortas y sin tecnicismos innecesarios.
* **Respetuoso / Irreverente → Respetuoso.** Se reconoce el conocimiento y la experiencia del agricultor, y los mensajes de error explican cómo corregir el problema sin culpar al usuario.
* **Entusiasta / Sereno → Sereno.** Las alertas de helada o plaga se comunican con calma y con pasos claros a seguir; el entusiasmo se reserva para confirmar logros, como un registro exitoso o un cultivo en estado “Óptimo”.

Este enfoque comunicacional busca generar confianza y lealtad, asegurando a los productores y organizaciones agrícolas que cuentan con un aliado tecnológico claro y efectivo para optimizar la gestión de sus cultivos.

### 4.1.2. Web Style Guidelines

Esta sección define las pautas visuales, de maquetación y de componentes de interfaz para el desarrollo del sitio web estático (**Landing Page en HTML5/CSS3/JS**) y la aplicación web orientada a la gestión agrícola en **Vue**, utilizando **Vue** como biblioteca principal de componentes de UI.

El enfoque está centrado en garantizar una experiencia visual y de interacción consistente, accesible (**a11y**) y adaptable a cualquier dispositivo utilizado en campo u oficina.

#### Responsive Design

La interfaz de **SumaqAgro** se adapta de forma fluida a las pantallas de teléfonos móviles, tabletas y computadoras de escritorio mediante un sistema de cuadrícula (*Grid System*) y puntos de interrupción (*breakpoints*) estandarizados:

- **Extra Small (xs ≤ 576px):** Smartphones en orientación vertical utilizados por agricultores en campo.

- **Small (sm 577px – 768px):** Tabletas y dispositivos móviles en orientación horizontal.

- **Medium (md 769px – 1024px):** Laptops y pantallas compactas de oficina cooperativa.

- **Large (lg > 1024px):** Monitores de escritorio para análisis detallado de mapas satelitales y reportes.

Para el **Landing Page**, la adaptabilidad se logra mediante *CSS Flexbox*, *CSS Grid* y *Media Queries* nativas.

Para la **Web Application en Vue**, la maquetación se gestiona mediante directivas de diseño responsivo y bibliotecas de componentes adaptables.

#### Componentes y patrones compatibles

- **Navegación (*Navbar / Menu*):** En la aplicación web se utiliza `<mat-toolbar>` en combinación con `<mat-menu>` o `<mat-sidenav>` para la barra lateral responsiva, integrada con el módulo de enrutamiento mediante `routerLink`. En el Landing Page se emplea una barra superior fija (*sticky*) construida con elementos semánticos `<header>` y `<nav>`.

- **Tarjetas (*Cards*):** Implementación de `<mat-card>` para estructurar contenedores de información clave como el resumen de lotes, mapas de vigor foliar (*NDVI*), estados de alertas fitosanitarias y balances financieros de campaña.

- **Botones de acción:** Uso de variantes de Vue según la jerarquía del elemento:
  - `<button mat-raised-button>` para llamadas a la acción principales, como **“Registrar Parcela”** y **“Consultar al Asesor”**.
  - `<button mat-button>` para acciones secundarias.
  - `<button mat-icon-button>` para controles en visores de mapas satelitales.

- **Diálogos y Notificaciones:** Uso de `MatSnackBar` para la confirmación de registros de gastos o avisos preventivos, y `MatDialog` para el despliegue contextual de fichas técnicas de lotes, recetas fitosanitarias o vista previa de certificados de cosecha en PDF.

#### Accesibilidad (a11y)

Con el fin de asegurar que la plataforma sea inclusiva para todos los perfiles de usuario, incluyendo agricultores, dirigentes de cooperativas y agrónomos, se consideran las siguientes pautas:

- **Soporte ARIA:** Integración explícita de atributos `aria-label`, `aria-expanded` y `aria-live` en componentes interactivos y dinámicos.

- **Navegación por teclado:** Compatibilidad completa de foco e interacción mediante secuencias de teclado estándar como `Tab`, `Enter`, `Space` y `Escape`.

- **Contraste y escalabilidad:** Cumplimiento de los niveles de contraste de color según la norma **WCAG 2.1 AA**, con un ratio mínimo de **4.5:1** para texto normal, y uso de unidades relativas como `rem` y `em` para garantizar el escalado de tipografías sin distorsión de la interfaz.

### 4.1.3. Mobile Style Guidelines

Esta sección define las pautas de la aplicación móvil de **SumaqAgro**, diseñada en Figma para Android (frame de 360 × 800 px) y pensada para el uso en campo con una sola mano. Hereda la identidad visual de las secciones anteriores. [Ver diseño en Figma](https://www.figma.com/design/ISAgMtqNOAucizqd3eXYzR/UI-DESIGN?node-id=898-10332).

**a) Patrones de navegación:** Se emplea una *Bottom Navigation Bar* fija con cinco destinos (Inicio, Monitoreo, Finanzas, Alertas y Perfil), con íconos y etiquetas visibles, complementada con un botón de acción flotante (*FAB*) para la acción principal de Finanzas (“Anotar gasto”). Las vistas de detalle y los formularios usan una flecha de retroceso en la barra superior.

![bottom-navigation.png](assets/img/chapter-IV/mobile-style-guidelines/bottom-navigation.png)

**b) Componentes nativos:**
- Botones primarios rellenos en teal (`#00796B`) con texto blanco y ancho completo en formularios; botones secundarios con borde teal.
- Tarjetas (*cards*) de 16 px de radio para los indicadores clave, con la tarjeta de *Salud Foliar* en teal oscuro (`#004D40`) para dar jerarquía.
- *Bottom sheets* para selectores (*Cambiar Parcela*, *Enviar foto de plaga*) y modales o diálogos para confirmaciones (guardar gasto, finalizar plan, cerrar sesión).
- Chips de selección (*Insumos y Abono*, *Mano de Obra / Jornal*, *Flete*) y banners ámbar para avisos de sincronización pendiente.

**c) Tipografía:** Poppins para títulos y cifras clave (Display 32 px, H1 28 px, H2 24 px, H3 20 px) e Inter para texto e interfaz (cuerpo 16 px, texto secundario 14 px, etiquetas y *captions* 12 px).

![typography.png](assets/img/chapter-IV/mobile-style-guidelines/typography.png)

**d) Colores:** Escala Material en teal (primario), verde (confirmaciones y estado “Óptimo”) y grises (fondos y bordes); rojo `#D32F2F` para errores y alertas críticas y ámbar `#FFC107` para avisos. El texto blanco solo se usa sobre teal `#00796B` o más oscuro (contraste AA ≥ 4.5:1).

![mobile-colors.png](assets/img/chapter-IV/mobile-style-guidelines/mobile-colors.png)

**e) Espaciado:** Base de 8 px (4, 8, 16, 24, 32 y 48 px), con márgenes laterales de 16 px y radios de 8, 12, 16 y 24 px.

**f) Gestos y accesibilidad:** Solo se usan toques simples (*tap*), sin gestos complejos. Las áreas táctiles son de al menos 48 × 48 px, y los estados se comunican con ícono y texto, no solo con color.

**g) Iconografía:** Se utilizan íconos *Material Symbols Rounded* de 24 × 24 px, siempre acompañados de una etiqueta.

![iconography.png](assets/img/chapter-IV/mobile-style-guidelines/iconography.png)

## 4.2. Information Architecture

### 4.2.1. Organization Systems

La organización jerárquica del Landing Page de "SumaqAgro" ha sido diseñada con el propósito de guiar al usuario de manera lógica y efectiva desde su primer contacto con la solución hasta su conversión en cliente. Esta estructura responde a principios de arquitectura de la información que priorizan la claridad, la relevancia y la progresión natural del contenido, permitiendo que los usuarios comprendan de inmediato el valor del producto, cómo funciona, sus beneficios, y los pasos para adquirirlo.

**Inicio**

- **Propósito**: Captar la atención del visitante con un mensaje claro y directo orientado al sector agrícola.

- **Contenido**: Propuesta de valor en el banner principal y llamadas a la acción directas.

**Información explicativa**

- **Nosotros:** Presentación del propósito de la plataforma y el equipo detrás de la solución.

- **¿A quién ayudamos?:** Segmentación explícita del valor para los tres públicos objetivo (agricultores independientes, líderes de cooperativas y asesores técnicos/agrónomos).

- **Soluciones y Características:** Detalle de las capacidades tecnológicas clave como monitoreo satelital (NDVI), contabilidad de costos, certificación digital y prescripciones con alertas.

- **Demo del Producto:** Video demostrativo sobre el funcionamiento en campo de la plataforma.

**Conversión y Validación**

- **Planes:** Detalle de las opciones de suscripción diseñadas para cada perfil (Plan Semilla, Cooperativa Pro y Plan Asesor Técnico).

- **Impacto y Testimonios:** Presentación de métricas de alcance y testimonios reales de clientes que validan la experiencia.

![organization-landing-page](assets/img/chapter-IV/organization-landing-page.png)

> Organización en el landing page

Además, la arquitectura jerárquica en la interfaz de la aplicación web de "SumaqAgro" ha sido diseñada para facilitar el acceso y gestión eficiente de las múltiples funcionalidades del sistema. Esta estructura permite una distribución lógica del contenido, reduciendo la carga cognitiva del usuario en campo y mejorando su capacidad para encontrar rápidamente las herramientas que necesita.

![organization-web-app](assets/img/chapter-IV/organization-web-app.png)

> Organización en la aplicación

**Pantalla de inicio (Mi Parcela)**

Una vista general tipo dashboard que presenta:

- Tarjetas resumen de vigor vegetal (NDVI), costos acumulados de la campaña y punto de equilibrio financiero.

- Avisos destacados de alertas fitosanitarias activas o riesgos climáticos.

- Accesos rápidos para explorar lotes y consultar datos clave de la parcela.

**Navegación principal**

Sistema jerárquico accesible desde un menú lateral con iconografía clara. Incluye las siguientes pestañas:

- Mi Parcela

- Salud del Cultivo

- Mis Gastos y Ganancias

- Consulta al Asesor

- Mis Certificados de Cosecha

- Alertas Agrícolas

- Configuración y Ayuda

- Modo Sin Conexión

**Filtrado y organización avanzada**

**a. Para Agricultores Independientes**

- **Filtros por:** Parcelas, lotes y capas satelitales (Vigor del Follaje / Humedad).

- **Funcionalidades destacadas:** Visor satelital (NDVI), registro de gastos y solicitudes de asistencia al asesor.

**b. Para Líderes de Cooperativas**

- **Filtros por:** Lotes comunitarios, categorías de gastos acumulados e historial de cosechas.

- **Funcionalidades destacadas:** Emisión de certificados de calidad con código QR, fichas PDF exportables y métricas de rendimiento por lote.

**c. Para Asesores Técnicos y Agrónomos**

- **Filtros por:** Parcelas asignadas, estado de consultas fitosanitarias y nivel de riesgo/alerta.

- **Funcionalidades destacadas:** Revisión de fotografías de plagas enviadas por agricultores, emisión de recetas técnicas y seguimiento de avisos de riesgo.

**Organización visual del contenido**

- **Jerárquica (*visual hierarchy*):** Se aplica en el Landing Page (de la propuesta de valor a los planes) y en los dashboards, donde el indicador más importante, como la salud foliar, se destaca sobre los demás y los detalles quedan en niveles inferiores.
- **Secuencial (*step-by-step*):** Se aplica en las tareas que se completan en pasos ordenados: el registro de cuenta, la recuperación de contraseña con código OTP, el registro de una parcela (mapa, datos del cultivo y confirmación) y el plan de acción de una alerta.
- **Matricial:** Se aplica en cuadrículas de tarjetas, como las parcelas registradas con sus cupos disponibles, los indicadores clave del dashboard y la comparación de planes de suscripción en el Landing Page.

**Esquemas de categorización del contenido**

- **Por tópicos:** Los módulos de la aplicación se agrupan por tema (Principal, Operación agrícola y Sistema), al igual que los gastos (Insumos y Abono, Mano de Obra y Flete) y las alertas (clima y fitosanitarias).
- **Cronológico:** El historial de gastos, las alertas, las consultas al asesor y los certificados se ordenan del más reciente al más antiguo.
- **Alfabético:** Se aplica en las listas de selección, como parcelas y cultivos, para encontrar un elemento sin esfuerzo.
- **Según audiencia:** Se desarrolla a continuación en *Segmentación por audiencia*.

**Segmentación por audiencia**

**a. Agricultores independientes**

- Enfoque en el control visual de la salud de sus cultivos, manejo contable sencillo de la campaña y prevención ante contingencias climáticas.

- Visualización rápida de métricas clave y acceso directo a canales de ayuda y soporte en campo.

**b. Líderes de cooperativas**

- Enfoque en la estandarización de la producción, respaldo técnico comercial de la cosecha colectiva y la gestión eficiente de costos.

- Herramientas para la generación de documentos oficiales con código QR que facilitan la venta transparente a acopiadores y compradores.

**c. Asesores técnicos y agrónomos**

- Enfoque en la asistencia técnica distribuida, optimización de visitas a terreno e intervención precisa ante plagas o heladas.

- Canal de comunicación directo para dictar diagnósticos, recomendar dosificación de insumos y mantener un historial clínico por cada parcela.

### 4.2.2. Labeling Systems

El sistema de etiquetado de **SumaqAgro** ha sido diseñado para ser claro, directo y fácil de entender por agricultores, cooperativas y agrónomos, usando palabras clave con un número mínimo de términos sin perder precisión. Las etiquetas evitan tecnicismos innecesarios y buscan reducir la carga cognitiva del usuario en el campo.

#### Principios

- **Consistencia:** Se usan las mismas etiquetas en botones, menús y mensajes relacionados. Por ejemplo: **“Ver todos mis lotes”**, **“Consultar con el Asesor”** y **“Descargar Ficha PDF”**.

- **Simplicidad:** Se evita el uso de jergas técnicas complejas, empleando términos agrícolas cotidianos. Ejemplos: **“Vigor del Follaje (NDVI)”**, **“Déficit de Humedad”** y **“Precio para no perder”**.

#### Etiquetado en el Landing Page

- **Inicio:** Es la primera sección que el usuario ve al entrar. Presenta la propuesta de valor **“Cultiva con Información. Decide con Precisión”** y botones directos.

- **Nosotros:** Muestra el propósito de **SumaqAgro** y la presentación del equipo detrás de la plataforma.

- **¿A quién ayudamos?:** Segmenta la información para **“Agricultores independientes”**, **“Líderes de cooperativas”** y **“Asesores técnicos y agrónomos”**.

- **Soluciones y Características:** Presenta los módulos de **“Monitoreo satelital (NDVI)”**, **“Contabilidad de costos”**, **“Certificación digital”** y **“Prescripciones y alertas”**.

- **Demo del Producto:** Incluye la sección de **“Video demostrativo”** para conocer la plataforma en acción.

- **Planes:** Presenta las opciones de suscripción: **“Plan Semilla”**, **“Cooperativa Pro”** y **“Plan Asesor Técnico”**.

- **Impacto:** Muestra **“Métricas”** y datos estadísticos de alcance en hectáreas monitoreadas y rendimiento de cultivos.

- **Testimonios:** Muestra **“Testimonios de Clientes”** y opiniones de productores que validan el uso de la solución.

- **Footer:** Contiene el logotipo de **SumaqAgro**, enlaces de navegación, redes sociales y accesos a información de soporte y aspectos legales.
#### Etiquetado en la Aplicación Web

- **Mi Parcela:** Vista principal del dashboard con métricas clave como **“Salud Foliar”**, **“Gasto Total”**, **“Precio para no perder”** y accesos a **“Ver todos mis lotes”**.

- **Salud del Cultivo:** Visor con mapas de **“Vigor del Follaje (NDVI)”**, **“Humedad del Suelo”** y opciones como **“Cambiar Parcela”**, **“Consultar con el Asesor”** y **“Descargar Ficha PDF”**.

- **Mis Gastos y Ganancias:** Sección financiera que etiqueta **“Finanzas de la Campaña”**, **“Anotar nuevo gasto”**, **“Historial de desembolsos”** y **“Filtrar Historial”**.

- **Consulta al Asesor:** Canal fitosanitario con etiquetas como **“Asistencia Fitosanitaria y Recetas”**, **“Enviar foto de plaga”**, **“Ver receta técnica”** e **“Historial de consultas”**.

- **Mis Certificados de Cosecha:** Módulo oficial con botones e indicadores como **“Generar código QR”**, **“Descargar certificado PDF”** y **“Ver ficha web”**.

- **Alertas Agrícolas:** Panel de notificaciones etiquetado con **“Avisos de riesgo”**, **“Boletín Fitosanitario”** y acciones como **“Medidas Detalladas”**.

- **Configuración y Ayuda:** Sección para gestionar **“Datos de mi parcela”**, **“Cuenta”**, **“Manuales de ayuda”** y el botón directo **“Llamar a Soporte SumaqAgro”**.

#### Etiquetado en la Aplicación Móvil

La aplicación móvil mantiene las mismas etiquetas del Lenguaje Ubicuo, con textos más cortos para pantallas de 360 px:

- **Barra de navegación inferior:** **Inicio** (*Home*), **Monitoreo** (*Monitoring*), **Finanzas** (*Finances*), **Alertas** (*Alerts*) y **Perfil** (*Profile*).
- **Tarjetas del Inicio:** **Salud Foliar** (*Leaf Health*), **Gasto Total** (*Total Spend*) y **Precio para no perder** (*Break-even Price*).
- **Acciones principales:** **Anotar gasto** (*Log expense*), **Enviar foto de plaga** (*Send pest photo*) y **Registrar parcela** (*Register new plot*).
- **Estados:** **Conectado** (*Connected*), **Óptimo** (*Optimal*) y **pendientes** (*pending*) para los datos por sincronizar.

### 4.2.3. SEO Tags and Meta Tags

Con el objetivo de mejorar la visibilidad de "SumaqAgro" en los motores de búsqueda y facilitar su descubrimiento tanto por agricultores independientes, líderes de cooperativas y asesores técnicos agrónomos interesados en optimizar el rendimiento y la gestión de sus cultivos, se ha establecido una estrategia SEO que incluye el uso adecuado de etiquetas HTML para los principales elementos informativos del sitio web estático (Landing Page) y la aplicación web.

**Landing Page**

- **Title:**  
  `<title>SumaqAgro – Satellite Monitoring and Precision Agriculture Management</title>`

Una frase concisa que refleja la propuesta de valor de la plataforma e integra palabras clave estratégicas como "monitoreo satelital", "gestión agrícola" y "precisión", términos frecuentemente utilizados por productores y profesionales del sector agrotecnológico al buscar soluciones digitales.

- **Meta Description:**  
  `<meta name="description" content="Agrotechnology platform for Peruvian agriculture. Optimize crop performance with NDVI maps, plot cost management, QR traceability, and phytosanitary risk alerts.">`

Esta descripción sintetiza el propósito de la herramienta destacando sus beneficios diferenciadores (salud foliar NDVI, control financiero y certificación digital), incorporando términos de búsqueda de alta relevancia como “agrotecnología”, “alertas fitosanitarias” y “código QR”.

- **Meta Keywords:**  
  `<meta name="keywords" content="SumaqAgro, agricultural satellite monitoring, NDVI index, precision agriculture Peru, agricultural cooperative management, agricultural cost control, QR harvest certification, phytosanitary alerts">`

Un conjunto seleccionado de palabras clave que abarca los perfiles de usuario objetivo (agricultores, cooperativas, agrónomos) y las funcionalidades centrales de la solución (NDVI, control de gastos, trazabilidad y alertas de riesgo).

- **Meta Author:**  
  `<meta name="author" content="Dymbia Team - Aplicacion Web">`

Identifica al equipo responsable del diseño, desarrollo y arquitectura de información del sitio web, reforzando la transparencia y la atribución del proyecto.

**Web Application – Dashboard Principal**

- **Title:**  
  `<title>My Plot – SumaqAgro | Crop Monitoring and Management Dashboard</title>`

Este título complementa la identidad de la plataforma con una llamada a la acción orientada a la gestión operativa, enfocándose en la centralización y monitoreo de predios agrícolas desde la vista principal de la aplicación.

- **Meta Description:**  
  `<meta name="description" content="Access your main SumaqAgro dashboard. View NDVI crop health maps for your plots, record campaign expenses, check the break-even price, and manage phytosanitary requests with your technical advisor.">`

Redactado con un enfoque funcional y operativo que detalla las acciones inmediatas que el usuario puede realizar en la interfaz, destacando la interacción entre agricultor, agrónomo y datos geoespaciales.

- **Meta Keywords:**  
  `<meta name="keywords" content="agricultural dashboard, my plot, NDVI maps, crop health, agricultural cost control, technical prescriptions, risk alerts, SumaqAgro platform">`

Palabras clave orientadas a la experiencia interna de la aplicación, utilizando términos específicos de uso continuo en la plataforma (ej. “agricultural dashboard”, “NDVI maps”, “technical prescriptions”).

- **Meta Author:**  
  `<meta name="author" content="Dymbia Team - Aplicacion Web">`

Especifica el equipo de desarrollo web responsable del proyecto para asegurar la vigencia y atribución tecnológica de la aplicación.

### 4.2.4. Searching Systems

Dentro de la sección **Mi Parcela** de la aplicación web, el sistema de búsqueda está integrado de forma simple pero efectiva para que el usuario pueda localizar lotes, registros o métricas rápidamente. Se utiliza un campo de búsqueda principal centrado en la parte superior del encabezado del dashboard, acompañado de indicadores de estado de conexión y notificaciones.

Este campo permite buscar por nombre de parcela, tipo de cultivo o sector. Por ejemplo: **“Papa Canchán”** o **“Lote 2”**.

![Searching System SumaqAgro](assets/img/chapter-IV/searching-sumaqagro.png)

#### Búsqueda en la parcela

El sistema de búsqueda permite al usuario localizar información específica relacionada con sus parcelas de forma rápida. La búsqueda puede realizarse utilizando términos asociados al nombre del lote, cultivo, variedad o sector registrado dentro de la plataforma.

#### Filtros de Búsqueda

Al realizar una búsqueda, los usuarios pueden refinar los resultados mediante diferentes criterios que permiten adaptar la información mostrada según sus necesidades.

- **Categoría o Cultivo:** Permite filtrar la información según el tipo de producto agrícola, como papa, café, entre otros.

- **Salud Fitosanitaria / Vigor (NDVI):** Permite identificar lotes según su condición actual, diferenciando entre estado óptimo, alerta moderada o riesgo severo.

#### Resultados de Búsqueda

Los resultados se presentan mediante una estructura visual basada en tarjetas y mapas de calor, permitiendo al usuario identificar rápidamente la información más relevante de cada parcela.

Cada resultado puede incluir:

- **Nombre del lote o parcela.**
- **Tipo de cultivo y variedad.**
- **Índice NDVI de salud foliar.**
- **Costo acumulado de la campaña.**
- **Estado de alerta activa.**

Para facilitar la interpretación de la información, se utiliza una codificación visual mediante colores:

- **Verde:** Representa un estado saludable del cultivo y un nivel adecuado de vigor foliar.

- **Amarillo:** Representa una condición de alerta moderada que requiere seguimiento.

- **Rojo:** Representa una situación de riesgo alto o una posible alerta fitosanitaria.

#### Búsqueda Avanzada por Segmento

**SumaqAgro** adapta sus funciones de búsqueda y filtrado según las necesidades de los diferentes perfiles de usuario de la plataforma.

##### Agricultores Independientes

Los agricultores pueden realizar búsquedas rápidas de sus lotes individuales, consultar información asociada a cada parcela y filtrar sus registros de campaña.

Entre las principales opciones se encuentran:

- Búsqueda de lotes o parcelas.
- Filtrado de gastos por categoría.
- Consulta de mano de obra, fertilizantes e insumos.
- Consulta del historial de precios de equilibrio de los cultivos.

##### Líderes de Cooperativas

Los líderes de cooperativas disponen de herramientas de búsqueda orientadas a la gestión consolidada de socios y producción agrícola.

Entre las principales opciones se encuentran:

- Búsqueda y filtrado de socios de la cooperativa.
- Consulta de volúmenes de acopio por sector.
- Seguimiento de certificados de cosecha.
- Búsqueda mediante código QR o número de ficha.

##### Asesores Técnicos Agrónomos

Los asesores técnicos cuentan con funciones de búsqueda enfocadas en el seguimiento y supervisión de las parcelas asignadas.

Entre las principales opciones se encuentran:

- Filtrado de parcelas según nivel de urgencia.
- Filtrado según severidad del riesgo.
- Consulta del historial de diagnósticos.
- Consulta de recetas fitosanitarias emitidas por predio.

#### Búsqueda en la Aplicación Móvil

En la aplicación móvil la búsqueda se simplifica para el uso con una sola mano:

- **Barra de búsqueda** en la parte superior de las pantallas de Inicio y Finanzas (por ejemplo, "Buscar en mi parcela").
- **Chips de filtro** bajo la barra, como **Todos**, **Insumos**, **Mano de obra** y **Flete** en el historial de gastos.
- **Resultados en tarjetas** de una sola columna, con el estado indicado por color, ícono y texto.

### 4.2.5. Navigation Systems

La navegación en **SumaqAgro** está diseñada para facilitar el recorrido del usuario de manera clara y rápida. En la Landing Page se implementa una barra de navegación fija (header) en la parte superior que contiene el isotipo de la marca, enlaces directos a las secciones principales, botones de acción y selector de idioma. Estas secciones son:

- **Home:** Retorno a la sección principal de bienvenida.
- **About Us:** Información sobre la propuesta de valor y el equipo.
- **Solutions:** Explicación técnica del monitoreo satelital y gestión agrícola.
- **Plans:** Detalle de las suscripciones disponibles para el campo.
- **Impact:** Resultados y testimonios de uso en los cultivos.
- **Sign In / Register:** Botones de acceso y registro a la plataforma.
- **Selector de Idioma (EN):** Opción para cambiar la localización del sitio.

![navigation-landing-page](assets/img/chapter-IV/navigation-landing-page.png)

> Navegación del sitio web (Landing Page)

Además, en la aplicación web se implementa un menú lateral fijo (sidenav) organizado por categorías principales, el cual permite el acceso directo a las funcionalidades de gestión y monitoreo del sistema:

- **Principal:**
  - **Mi Parcela:** Vista del panel general del predio.
- **Operación agrícola:**
  - **Salud del Cultivo:** Visor con mapas de vigor foliar y métricas del predio.
  - **Mis Gastos y Ganancias:** Gestión contable e historial financiero de campaña.
  - **Consulta al Asesor:** Canal directo de atención fitosanitaria y recetas técnicas.
  - **Mis Certificados de Cosecha:** Emisión y consulta de certificados trazables con QR.
- **Sistema:**
  - **Alertas Agrícolas:** Centro de avisos de riesgo y boletín fitosanitario.
  - **Configuración y Ayuda:** Ajustes de la cuenta, datos de parcelas y soporte.
  - **Modo Sin Conexión:** Estado operativo para sincronización de datos en campo.
  - **Cerrar Sesión:** Salida segura de la plataforma.

Cada sección está representada con un ícono claro y una etiqueta visible, asegurando una navegación fluida e intuitiva dentro de la consola de trabajo.

![navigation-web-app](assets/img/chapter-IV/navigation-web-app.png)

> Navegación de la aplicación web (Sidenav)

En la **aplicación móvil** el menú lateral se sustituye por una barra de navegación inferior (*Bottom Navigation Bar*) con cinco destinos fijos, ubicada en la zona del pulgar:

- **Inicio:** Panel de Mi Parcela con salud foliar, gasto total y precio para no perder.
- **Monitoreo:** Visor satelital con las capas de vigor foliar (NDVI) y humedad (NDWI).
- **Finanzas:** Gastos y ganancias de la campaña, con acceso al registro de un nuevo gasto.
- **Alertas:** Avisos de riesgo y plan de acción.
- **Perfil:** Configuración, ayuda, modo sin conexión y cierre de sesión.

Las vistas de detalle y los formularios se recorren con una flecha de retroceso en la barra superior, y las acciones frecuentes aparecen como accesos rápidos en el Inicio (*Consultar con el Asesor*, *Mis Certificados* y *Enviar foto de plaga*).

## 4.3. Landing Page UI Design
El landing page representa el primer punto de contacto entre los usuarios y la plataforma, por lo que su diseño debe comunicar de manera clara el propósito y los principales beneficios del servicio. En esta sección se presenta el diseño de la interfaz del landing page, considerando una organización visual atractiva, una navegación sencilla y elementos que faciliten la comprensión de la información y orienten al usuario hacia las acciones principales.

### 4.3.1. Landing Page Wireframe
#### Desktop Web Browser
El wireframe del landing page de **SumaqAgro** muestra la estructura inicial de la página y la forma en que se organizan sus principales elementos antes de aplicar el diseño visual definitivo. Su propósito es definir una distribución ordenada y funcional que sirva como base para el desarrollo posterior de la interfaz.

**Nav y Hero**

La sección Hero de la Landing Page presenta en su cabecera superior (Navbar) el isotipo y nombre de marca a la izquierda, los enlaces de anclaje (*Inicio*, *Nosotros*, *Soluciones*, *Planes*, *Impacto*), los botones de acceso (*Iniciar sesión* y *Registrarse*) y el selector de internacionalización (*ES*); seguidamente, el área principal de impacto despliega el subtítulo en mayúsculas *«AGRICULTURA INTELIGENTE PARA UN MEJOR MAÑANA»*, el encabezado principal (H1) *«Cultiva con Información. Decide con Precisión»*, un párrafo descriptivo que sintetiza la transformación de datos satelitales para el monitoreo de cultivos, costos y valor de la producción, y dos llamados a la acción primarios representados por los botones *Explorar* y *Cómo funciona* sobre un fondo fotográfico agrícola de campo.

![wireframe-heroandnav.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframe-heroandnav.png)

**Features Marquee**

Se incorporó una franja horizontal de color verde oscuro que presenta conceptos relacionados con la plataforma, como monitoreo satelital, papa andina, café de especialidad, costos por parcela y certificación QR. Los elementos aparecen separados por pequeños símbolos decorativos amarillos, creando continuidad visual entre las secciones.

![wireframe-MarqueeandplataformOverview.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframe-MarqueeandplataformOverview.png)

**Problem Section**

Se diseñó una estructura de dos columnas: la primera destinada al título, descripción y beneficios; la segunda reservada para una imagen representativa del dashboard. También se contemplaron pequeñas tarjetas informativas superpuestas para destacar indicadores agrícolas.
![wireframe-problemsection.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframe-problemsection.png)

**Solution**

Se diseñó una cuadrícula de cuatro tarjetas distribuidas en dos filas y dos columnas. Cada tarjeta contiene espacios para un ícono, título, descripción y objetivo. En la parte superior se ubicaron controles de selección para representar el filtrado de herramientas según el perfil del usuario.

![wireframe-solution.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframe-solution.png)

**How it works**

Se planteó una distribución de dos columnas. La primera contiene una secuencia vertical de tres pasos numerados, mientras que la segunda presenta un espacio destinado a una imagen del sistema. Se reservó un botón de acción debajo de la explicación.

![wireframe-howitworks.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframe-howitworks.png)

**Product demo**

Se diseñó una composición centrada con título, descripción y un contenedor rectangular destinado al video. En el centro del contenedor se colocó un botón de reproducción para representar la interacción multimedia.

![wireframes-productdemo.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframes-productdemo.png)

**Community**

Se planteó un selector superior con tres perfiles y un panel de contenido dividido en dos áreas: ilustración a la izquierda y texto descriptivo a la derecha. La estructura permite representar diferentes tipos de usuarios dentro de un mismo espacio visual.

![wireframes-Community.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframes-Community.png)

**Pricing Section**

Se diseñó una estructura de tres tarjetas verticales alineadas horizontalmente. Cada tarjeta contiene un título, precio, lista de características y botón de acción. Se reservó un espacio superior para el selector de modalidad de pago y un tratamiento visual destacado para el plan recomendado.
Se diseñaron tres tarjetas de testimonios alineadas en una fila. Cada una cuenta con espacios destinados a la valoración, comentario, fotografía, nombre y ocupación del usuario, manteniendo una presentación uniforme.

![wireframes-pricingsection.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframes-pricingsection.png)

**Impact / Statistics and Testimonials**

Se planteó una fila horizontal de cuatro tarjetas estadísticas. Cada bloque contiene un espacio para una cifra destacada y una descripción breve, con dimensiones uniformes para facilitar la comparación visual de los indicadores.

![wireframes-impactandtestimonials.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframes-impactandtestimonials.png)

**About us**

Se planteó una estructura de dos columnas: la izquierda destinada a la información institucional, misión y visión, y la derecha reservada para una imagen representativa de la agricultura digital. Las tarjetas se organizaron debajo del texto introductorio.

![wireframes-aboutus.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframes-aboutus.png)

**Our Team**

Se diseñó una cuadrícula horizontal de cinco tarjetas con dimensiones similares. Se reservaron espacios para las fotografías de los integrantes, sus nombres y responsabilidades, manteniendo una jerarquía visual uniforme.

![wireframes-ourteam.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframes-ourteam.png)

**Team viedo**

Se planteó una distribución de dos columnas, con información introductoria en la parte izquierda y un espacio rectangular destinado al video del equipo en la derecha. Se utilizó un contenedor principal para agrupar ambos elementos.

![wireframes-teamvideo.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframes-teamvideo.png)

**FAQ section**

Se diseñó una composición de dos columnas. La izquierda contiene el título y una breve descripción con enlace de contacto; la derecha presenta una lista vertical de preguntas dentro de contenedores desplegables.

![wireframes-faqsection.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframes-faqsection.png)

**Final CTA and footer**

Se planteó una distribución de dos columnas. La izquierda contiene el mensaje principal y una descripción, mientras que la derecha presenta una tarjeta con tres opciones de usuario, información del plan y un botón de acción.
Se diseñó un bloque inferior distribuido en cuatro columnas: información de la marca, productos, empresa y soporte. Se reservó una franja adicional para los derechos de autor y los enlaces legales, manteniendo una estructura ordenada.

![wireframes-ffinalctaandfooter.png](assets/img/chapter-IV/landing-page/wireframe/desktop/wireframes-ffinalctaandfooter.png)

#### Mobile Web Browser
Para garantizar una experiencia de usuario inclusiva y accesible, el diseño responsivo de la Landing Page de SumaqAgro se fundamenta en un sistema de rejilla fluido adaptado a dispositivos móviles (*Mobile Web Browser*), utilizando una retícula de 4 columnas y una escala de espaciado basada en múltiplos de 8 px.

En esta vista, los componentes de escritorio se reorganizan de manera progresiva en una sola columna (*single-column layout*), condensando la barra de navegación superior en un menú colapsable tipo hamburguesa (*nav-toggle*) y apilando los bloques informativos, tarjetas de segmentos, matrices de soluciones y llamados a la acción (CTAs) de forma lineal para facilitar el desplazamiento continuo (*scrolling*) y la interacción con una sola mano sin pérdida de contexto ni funcionalidad.

**Nav and Hero**

Se diseñó una barra superior de distribución horizontal, reservando un espacio para el logotipo y otro para el menú desplegable. Se priorizó una estructura sencilla para facilitar la navegación desde pantallas pequeñas.
Se planteó una composición de una sola columna con el título, texto descriptivo y botones organizados de arriba hacia abajo. Se reservó la parte inferior para una ilustración agrícola que complementa el mensaje principal.

![wireframe-heroandnav.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframe-heroandnav.png)

**Feature Marquee and Platform Overview**

Se diseñó una banda horizontal compacta para presentar las principales características de la plataforma, considerando una visualización parcial del contenido dentro del espacio disponible.
Se planteó una estructura vertical con un bloque superior de información y un espacio inferior destinado a la imagen de la plataforma. Se consideraron elementos informativos superpuestos para representar los indicadores agrícolas.

![wireframes-featuresMarquee-plataformOverview.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-featuresMarquee-plataformOverview.png)

**Problem Section**

Se diseñó una columna de tres tarjetas informativas y una cuadrícula inferior de cuatro indicadores distribuidos en dos filas. Esta estructura permite mantener la legibilidad y el orden de la información.

![wireframes-problemSection.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-problemSection.png)

**Solution **

Se planteó una columna de cuatro tarjetas con espacios para los elementos descriptivos y objetivos. En la parte superior se ubicaron botones de filtrado que pueden distribuirse en más de una fila.

![wireframes-Solution.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-Solution.png)

**How It Works**

Se diseñó una estructura vertical con tres pasos, un botón de acción y un espacio inferior para la captura de la plataforma. Se mantuvieron los indicadores numerados para representar la secuencia del proceso.

![wireframes-howItWorks.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-howItWorks.png)

**Product Demo**

Se diseñó una composición centrada con título, descripción y un contenedor horizontal para el video. Se reservó un espacio central para el botón de reproducción.

![wireframes-ProductDemo.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-ProductDemo.png)

**Target Audience/Community**

Se planteó una estructura con un selector de perfiles en la parte superior y una tarjeta vertical que contiene la ilustración, el título y la información correspondiente al usuario seleccionado.

![wireframes-TargetAudience.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-TargetAudience.png)

**Pricing Section**

Se diseñó una distribución de una sola columna para las tarjetas de precios. Cada plan contiene un espacio para el nombre, precio, características y botón de acción, destacando visualmente el plan recomendado.

![wireframes-PricingSection.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-PricingSection.png)

**Impact and Testimonials**

Se planteó una cuadrícula de cuatro tarjetas estadísticas distribuidas en dos filas, con espacios para cifras destacadas y descripciones breves.
Se diseñó un carrusel de testimonios que permite mostrar una tarjeta principal por vez. Se reservaron espacios para la valoración, el comentario y la identificación del usuario, además de controles para cambiar de testimonio.

![wireframes-ImpactandTestimonials.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-ImpactandTestimonials.png)

**About Us**

Se planteó una composición vertical con un bloque introductorio, dos tarjetas informativas y un espacio inferior destinado a una imagen representativa de la plataforma.

![wireframes-aboutUs.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-aboutUs.png)

**Our Team**

Se diseñó una cuadrícula de dos columnas con tarjetas individuales para los integrantes. Cada tarjeta reserva espacios para fotografía, nombre y responsabilidad dentro del proyecto.

![wireframes-OurTeam.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-OurTeam.png)

**Team Video**

Se planteó una tarjeta de una sola columna con información introductoria y un contenedor inferior destinado al video de presentación del equipo.

![wireframes-TeamVideo.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-TeamVideo.png)

**FAQ Section**

Se diseñó una estructura vertical con un encabezado informativo y una lista de preguntas en formato acordeón. Cada elemento dispone de un espacio para la pregunta y otro para mostrar la respuesta al expandirse.

![wireframes-FAQ-Section.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-FAQ-Section.png)

**Final CTA and Footer**

Se planteó una estructura de una columna con el mensaje principal en la parte superior y una tarjeta inferior para seleccionar el perfil, visualizar el plan y acceder al botón de acción.
Se diseñó un pie de página vertical con un bloque inicial de identidad de marca, espacios para enlaces organizados por categorías y una franja inferior para los derechos de autor y documentos legales.

![wireframes-FinalCTA-Footer.png](assets/img/chapter-IV/landing-page/wireframe/mobile/wireframes-FinalCTA-Footer.png)

### 4.3.2. Landing Page Mock-up
El mock-up de la página de aterrizaje de Dymbia plasma la apariencia visual definitiva, integrando la paleta cromática, los estilos tipográficos, el material gráfico y la iconografía finales. De este modo, traslada de forma coherente la identidad visual de SumaqAgro a lo largo de cada uno de los bloques y componentes del sitio.

**Nav y Hero**

Se implementó una barra de navegación horizontal con el logotipo de SumaqAgro, enlaces a las secciones Home, Solutions, How it works, Plans, Impact y About us. Incorpora un selector de idiomas inglés y español, además de los accesos Sign in y View plans. Presenta un diseño de bordes redondeados, fondo verde oscuro semitransparente y botones que resaltan las acciones principales.
Se desarrolló una sección de bienvenida con el mensaje principal “Cultivate with Information. Decide with Precision.”, acompañado de una descripción de los beneficios de la plataforma y dos botones: View plans y Watch the demo. El diseño utiliza un fondo verde oscuro con ilustraciones de montañas, terrenos agrícolas, un agricultor y un satélite que proyecta un haz de luz. Los títulos combinan blanco y verde menta para destacar la propuesta de valor.

![mockup-heroandnav.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-heroandnav.png)

**Features Marquee**

Se incorporó una franja horizontal de color verde oscuro que presenta conceptos relacionados con la plataforma, como monitoreo satelital, papa andina, café de especialidad, costos por parcela y certificación QR. Los elementos aparecen separados por pequeños símbolos decorativos amarillos, creando continuidad visual entre las secciones.
Se implementó una sección que presenta la plataforma mediante el título “Your plot, seen from space”. A la izquierda se muestra una descripción de sus beneficios y tres características principales. A la derecha aparece una vista del dashboard agrícola con indicadores de vigor, gastos y monitoreo de cultivos. Se incorporaron tarjetas flotantes con valores NDVI y precio de equilibrio, utilizando un fondo verde oscuro y detalles en verde menta.

![mockup-Marqueeeandplataformoveriew.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-Marqueeeandplataformoveriew.png)

**Problem Section**

Se desarrolló una sección titulada “Farming by eye costs too much”, que expone tres problemáticas: detección tardía de riesgos climáticos, registro manual de costos y dificultades para demostrar la calidad de las cosechas. Cada problema se presenta en una tarjeta blanca con íconos amarillos, numeración y descripción. En la parte inferior se incluye una franja verde oscuro con estadísticas sobre la agricultura peruana.

![mockup-problemsection.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-problemsection.png)

**Solution**

Se implementó la sección “Four tools, one platform”, que presenta cuatro soluciones: monitoreo satelital, control de costos, certificación digital de cosechas y alertas agronómicas. Las funcionalidades están organizadas en tarjetas blancas de dos columnas, con íconos verdes, descripciones y recuadros celestes que muestran los objetivos de cada herramienta. También incorpora filtros por tipo de usuario: Everyone, Farmers, Cooperatives y Advisors.

![mockup-sloution.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-sloution.png)

**How it works**

Se desarrolló una sección que explica el funcionamiento de SumaqAgro en tres pasos: registrar una parcela, obtener un diagnóstico satelital y tomar mejores decisiones agrícolas. Los pasos aparecen numerados mediante círculos verdes conectados verticalmente. A la derecha se presenta una captura del módulo Crop Health con un mapa satelital y datos de monitoreo. Incluye un botón para consultar los planes.

![mockup-howitworks.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-howitworks.png)

**Product demo**

Se implementó una sección con fondo verde oscuro y el título “See SumaqAgro in action”. En el centro se muestra una vista previa del video demostrativo de la plataforma, acompañada de un botón circular verde con el ícono de reproducción. El contenedor presenta bordes redondeados y ocupa una parte destacada de la sección.

![mockup-productdemo.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-productdemo.png)

**Community**

Se desarrolló la sección “Who do we help?”, que presenta tres perfiles de usuarios: agricultores independientes, cooperativas y asociaciones, y asesores técnicos. Se incorporó un selector horizontal para cambiar de perfil y un panel ilustrado que muestra al agricultor con su teléfono en un entorno rural. El diseño utiliza tonos verdes suaves, ilustraciones vectoriales y textos adaptados al público seleccionado.

![mockup-commubity.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-commubity.png)

**Pricing Section**

Se implementó una sección de planes que presenta Seed Plan, Cooperativa Pro y Technical Advisor Plan, con precios visibles de S/49, S/189 y S/89 mensuales, respectivamente. Incluye un selector de facturación mensual o anual, listas de beneficios y botones de selección. El plan Cooperativa Pro se destaca mediante un fondo verde oscuro y una etiqueta de recomendación.

![mockup-pricingsection.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-pricingsection.png)

**Impact / Statistics and Testimonials**

Se desarrolló la sección “The impact we are working for”, que presenta cuatro indicadores relacionados con los objetivos de SumaqAgro: reducir en 25 % las pérdidas por heladas y sequías, disminuir en 50 % el tiempo de consolidación de registros, aumentar en 40 % las hectáreas supervisadas y evitar la necesidad de instalar sensores en el campo. Las cifras aparecen en tarjetas celestes con tipografía verde oscuro de gran tamaño.
Se incorporó la sección “What our users say”, con tres tarjetas de testimonios atribuidos a un agricultor, una representante de una cooperativa cafetalera y un asesor agrónomo. Cada tarjeta incluye cinco estrellas amarillas, un comentario, una imagen de perfil, el nombre y el rol del usuario. Se emplearon fondos blancos, bordes suaves y una distribución horizontal.

![mockup-impactandtestimonials.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-impactandtestimonials.png)

**About us**

Se desarrolló una sección institucional con el título “Democratizing precision agriculture in Peru”. Presenta una descripción de SumaqAgro como iniciativa de Dymbia y dos tarjetas que explican su misión y visión. A la derecha se muestra una imagen de un terreno agrícola con un teléfono que representa el monitoreo tecnológico. Se utilizaron fondos claros y detalles verdes para mantener la identidad visual.

![mockup-aboutus.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-aboutus.png)

**Our Team**

Se implementó la sección “Our team”, que presenta a los cinco integrantes de Dymbia mediante tarjetas individuales. Cada tarjeta contiene una fotografía, nombre y rol dentro del proyecto. El diseño utiliza fondo blanco, bordes redondeados, una distribución horizontal y detalles decorativos verdes.

![mockup-ourteam.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-ourteam.png)

**Team video**

Se incorporó una sección denominada “Meet Dymbia”, destinada a presentar al equipo y su participación en el desarrollo de SumaqAgro. La composición contiene un título y una descripción a la izquierda, mientras que a la derecha aparece una imagen agrícola con la etiqueta “Video coming soon”. El contenido se encuentra dentro de un contenedor blanco con bordes redondeados y sombras suaves.

![mockup-teamvideo.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-teamvideo.png)

**FAQ section**

Se desarrolló una sección de preguntas frecuentes titulada “Before you start”. Incluye consultas sobre sensores, conectividad, cultivos compatibles, actualización satelital, planes y privacidad de los datos. Las preguntas se presentan mediante un acordeón interactivo que permite expandir las respuestas. El diseño utiliza tarjetas blancas, bordes redondeados e íconos verdes para indicar la apertura y cierre.

![mockup-faqsection.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-faqsection.png)

**Final CTA and footer**

Se implementó una sección final con el mensaje “Start making precise decisions today”. A la derecha se presenta un formulario visual para seleccionar el perfil Farmer, Cooperative o Advisor, mostrando el plan correspondiente y un botón de selección. El diseño utiliza un fondo degradado verde, tarjetas semitransparentes y botones verde menta para destacar la acción principal.
Se desarrolló un pie de página con fondo verde oscuro que incluye el logotipo de SumaqAgro, una breve descripción de la plataforma y accesos a redes sociales y contacto. También presenta tres columnas de enlaces: Product, Company y Support. En la parte inferior se muestran los derechos de autor de Dymbia y los enlaces a los términos de servicio, política de privacidad y política de cookies.

![mockup-ffinalctaandfooter.png](assets/img/chapter-IV/landing-page/mock-up/desktop/mockup-ffinalctaandfooter.png)
## 4.4. Web Applications UX/UI Design

Esta sección presenta y sustenta la arquitectura de interacción y el diseño visual de la plataforma SaaS de SumaqAgro, desarrollada por la startup Dymbia.
### 4.4.1. Web Applications Wireframes

#### Desktop Web Browser

**Aplicación de Principios de Diseño y Arquitectura de Información:** Para la conceptualización de este Wireframe (*Desktop Web Browser*), nos centramos en una Arquitectura de Información basada en el patrón de escaneo en "F" (*F-Pattern*), disponiendo la barra lateral (*Sidebar*) a la izquierda para organizar jerárquicamente los módulos de operación agrícola y configuración del sistema sin perder el contexto de navegación, mientras que la cabecera superior centraliza la búsqueda rápida y los indicadores de estado global (conectividad, notificaciones y perfil). Aplicamos el principio de Región Común y Proximidad de la Gestalt agrupando los datos clave en tres tarjetas de indicadores (*KPI Cards*) de alto nivel para supervisar la salud foliar, el gasto acumulado y el punto de equilibrio financiero, conectándolos directamente con las representaciones analíticas inferiores (gráfico de evolución vegetal NDVI y distribución circular de costos). A nivel de diseño inclusivo y accesibilidad (*a11y*), garantizamos áreas táctiles mínimas de 48 px en los botones de acción rápida (*View Satellite Map*, *View My Expenses* y el CTA primario *View All My Lots*), reforzando una jerarquía visual clara mediante contenedores bien delimitados y contraste tipográfico que agilizan la lectura y toma de decisiones del productor en campo.

A continuación, se presentan los wireframes principales de la aplicación web correspondientes:

**My Plot**: en la vista inicial (*Dashboard*), la interfaz organiza la supervisión del cultivo mediante una fila de tres tarjetas métricas (*KPI Cards*) de alto nivel que sintetizan la salud foliar (NDVI), la inversión acumulada y el punto de equilibrio financiero, complementadas en la sección inferior por un gráfico de barras para la evolución temporal del vigor vegetal y un gráfico circular (*Donut Chart*) para el desglose porcentual de costos operativos. Seguidamente, el flujo de interacción transiciona hacia la vista de gestión de parcelas al interactuar con el llamado a la acción superior, donde el usuario accede a una retícula de administración con los cupos disponibles de su plan, permitiéndole supervisar el estado de sus lotes activos o incorporar un nuevo predio agrícola mediante un formulario asistido de georreferenciación y delimitación cartográfica por coordenadas GPS.
![wireframe-app-my-plot](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-my-plot.png)
![wireframe-app-my-plot-config](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-my-plot-config.png)
![wireframe-app-mi-new-plot-map](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-mi-new-plot-map.png)
![wireframe-app-my-new-plot-forms](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-my-new-plot-forms.png)
![wireframe-app-my-new-plot-modal](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-my-new-plot-modal.png)

**Crop Health:** Esta vista centraliza la inspección agronómica y espacial del predio mediante un visor cartográfico interactivo que proyecta el polígono georreferenciado del lote junto con capas multiespectrales (NDVI para vigor vegetal y NDWI para humedad de suelo), complementado por un panel lateral de diagnóstico técnico preliminar y recomendaciones de manejo en campo; asimismo, la interfaz integra en su cabecera un selector conmutador de predios (*«Cambiar Parcela»*) que permite alternar fluidamente entre los diferentes terrenos registrados del productor sin perder el contexto operativo ni reiniciar los filtros de supervisión.
![wireframe-testimonials-impact-footer](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-my-plots-health.png)

**My Expenses and Earnings:** Este módulo organiza la gestión financiera del predio mediante una fila superior de tres tarjetas métricas (*KPI Cards*) que sintetizan el gasto total acumulado, el volumen proyectado de cosecha y el precio de equilibrio calculado para evitar pérdidas comerciales, complementadas en la sección inferior por una tabla detallada de desembolsos con opciones de filtrado cronológico y por categoría (insumos, jornales y flete); asimismo, incorpora en su cabecera el botón de acción primario *«Anotar Nuevo Gasto»*, el cual despliega el formulario de registro ágil de costos diarios para asegurar que ningún egreso operativo quede fuera de la contabilidad de la campaña.
![wireframe-app-earning](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-earning.png)

**Consult the Advisor:** La plataforma complementa la operación agrícola mediante la sección **Phytosanitary Assistance and Prescriptions**, la cual exhibe la prescripción técnica activa del agrónomo con su dosificación exacta y el historial cronológico de consultas, permitiendo reportar nuevas incidencias fitosanitarias mediante carga fotográfica; de manera complementaria, el módulo **My Harvest Certificates** organiza los expedientes de acreditación comercial del lote, reflejando el nombre del cultivo, el desglose de calibres de cosecha, el sello digital de respaldo cooperativo y el código QR de trazabilidad pública para respaldar el valor del producto ante intermediarios y compradores.
![wireframe-app-asesor](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-asesor.png)
![wireframe-app-certificate](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-certificate.png)

**Agricultural Alerts:** Este módulo centraliza la vigilancia agroclimática y sanitaria de las parcelas del productor (US-13, US-31), estructurándose a través de una secuencia de tarjetas informativas que detallan el incidente detectado (tales como caídas críticas de vigor foliar, estrés hídrico o riesgos de helada); cada reporte integra un panel de medidas técnicas detalladas, la cronología temporal de tareas requeridas para mitigar la anomalía y un indicador de plan de acción finalizado con confirmación de cumplimiento en campo, permitiendo auditar y cerrar el ciclo de contingencia del cultivo de manera ordenada y oportuna.
![wireframe-app-alert](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-alert.png)
![wireframe-app-statistics](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-statistics.png)
![wireframe-app-alert-report](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-alert-report.png)
![wireframe-app-alert-modal](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-alert-modal.png)

- **Settings and Help:** Esta vista técnica expone los parámetros operativos y de soporte del productor a través de un contenedor modal organizado en pestañas contextuales (*Tabs*), permitiendo la actualización de datos agronómicos del predio (nombre de la parcela, tipo de cultivo y área declarada), la gestión de información de contacto (teléfono y credenciales de acceso) y el acceso a manuales interactivos de usuario con línea directa de asistencia técnica; asimismo, el módulo integra la funcionalidad de **Offline Mode**, respaldada por la historia técnica TS-05, la cual permite al agricultor alternar conscientemente hacia un modo de trabajo en almacenamiento local para registrar labores e insumos en sectores profundos de la chacra donde la señal celular desaparece por completo, garantizando que los datos queden retenidos en la memoria del navegador y se sincronicen de manera diferida y automática una vez recuperada la cobertura de red.
  ![wireframe-app-config-account](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-config-account.png)
  ![wireframe-app-offline](assets/img/chapter-IV/applications-design/wireframe/desktop/wireframe-app-offline.png)

#### Mobile Web Browser

**Aplicación de Principios de Diseño y Arquitectura de Información:** Los wireframes móviles adaptan los módulos de la aplicación de escritorio a una sola columna de 360 × 800 px, pensada para el uso con una mano en campo. El menú lateral se reemplaza por una barra de navegación inferior de cinco destinos, las tablas se convierten en listas y tarjetas, y los indicadores más importantes se ubican en el primer tercio de la pantalla. Los wireframes W-01 a W-07 cubren los flujos del productor.

##### W-01: Dashboard Principal ("Mi Parcela")
Vista central de mando con lectura rápida de los indicadores operativos de la campaña en curso (vigor vegetal, inversión acumulada y punto de equilibrio comercial).

![Wireframe W-01: Dashboard Mi Parcela](assets/img/chapter-IV/applications-design/wireframe/mobile/wireframe-dashboard-mi-parcela.png)

##### W-02: Monitoreo Satelital y Visor Multiespectral
Visualizador georreferenciado que exhibe la reflectancia del predio mediante los índices multiespectrales NDVI y NDWI, permitiendo evaluar anomalías de vegetación y emitir solicitudes de asistencia fitosanitaria.

![Wireframe W-02: Visor Satelital y Salud Vegetal](assets/img/chapter-IV/applications-design/wireframe/mobile/wireframe-visor-satelital.png)

##### W-03: Resumen Financiero y Punto de Equilibrio de Campaña
Consolidado contable que clasifica los egresos en insumos, mano de obra y transporte, deduciendo el costo unitario de producción para respaldar negociaciones comerciales justas.

![Wireframe W-03: Finanzas de Campaña](assets/img/chapter-IV/applications-design/wireframe/mobile/wireframe-finanzas-campana.png)

##### W-04: Centro de Alertas Agroclimáticas y Sanitarias
Bandeja cronológica y categorizada que despacha advertencias tempranas ante caídas súbitas en el verdor foliar, estrés por sequía o pronósticos meteorológicos adversos (heladas).

![Wireframe W-04: Alertas Agrícolas](assets/img/chapter-IV/applications-design/wireframe/mobile/wireframe-alertas-agricolas.png)

##### W-05: Bitácora de Registro Operativo en Campo
Formulario optimizado para el asiento ágil de jornales, compra de fertilizantes o fletes rurales sin requerir conexión continua a internet, almacenando la información localmente.

![Wireframe W-05: Registro de Operaciones y Costos](assets/img/chapter-IV/applications-design/wireframe/mobile/wireframe-registro-operaciones.png)

##### W-06: Acreditación de Calidad y Código QR de Trazabilidad
Ficha técnica del lote cosechado que centraliza las evaluaciones de calidad física/sensorial y genera un código QR criptográfico para validación inmediata por parte de compradores y acopiadores.

![Wireframe W-06: Ficha y Certificado QR](assets/img/chapter-IV/applications-design/wireframe/mobile/wireframe-calidad-qr.png)

##### W-07: Autenticación, Registro y Onboarding de Usuario
Flujo de acceso e identificación institucional que permite a agricultores y asesores ingresar mediante credenciales seguras, seleccionando su rol y cooperativa de adscripción.

![Wireframe W-07: Flujo de Autenticación e Identidad](assets/img/chapter-IV/applications-design/wireframe/mobile/wireframe-autenticacion-iam.png)

#### Sustento de Principios y Elementos de Diseño

* **Jerarquía Visual y Patrón de Escaneo Vertical:** Dado el factor de forma compacto de las pantallas móviles, se organizó la información bajo un patrón de lectura vertical estricto. Los indicadores de mayor impacto para la toma de decisiones inmediatas (estado NDVI, costos acumulados y nivel de alerta) ocupan tarjetas prominentes en el tercio superior de la pantalla, relegando las series temporales y desgloses detallados hacia la zona de desplazamiento (*scroll*).
* **Leyes de Proximidad y Región Común (Gestalt):** La interfaz utiliza contenedores modulares (*cards*) con bordes y espaciados homogéneos para vincular datos dependientes entre sí (por ejemplo, en el módulo financiero se asocia en una misma tarjeta el costo total invertido junto a los porcentajes de insumos y mano de obra).
* **Convenciones Móviles y Zona Ergonómica del Pulgar (*Thumb Zone*):** Se sustituyó el menú lateral de escritorio (*sidebar*) por una barra de navegación inferior (*Bottom Navigation Bar*) permanente de 5 accesos directos principales. Asimismo, en la vista contable se adoptó un botón flotante de acción destacada (*Floating Action Button - FAB*) situado en la esquina inferior derecha para agilizar el registro recurrente de gastos.
* **Contraste Tipográfico y Claridad Estructural:** A pesar de mantenerse en una escala de grises estricta para baja fidelidad, se establecieron diferencias marcadas de peso tipográfico (*Bold* para métricas cuantitativas e importes en soles, y *Regular* para etiquetas y leyendas descriptivas), garantizando un escaneo ágil bajo luz solar.

#### Aplicación de Principios de Diseño Inclusivo y Accesibilidad

* **Dimensionamiento de Áreas Táctiles (*Touch Targets*):** Conforme a las recomendaciones internacionales de accesibilidad móvil (WCAG / a11y), los botones de confirmación, campos de formulario y controles de navegación cuentan con dimensiones mínimas de 48 × 48 dp/px, evitando pulsaciones accidentales por parte de agricultores que operan el dispositivo con guantes o dedos fatigados por faenas de campo.
* **Reducción de la Sobrecarga Cognitiva:** Se eliminaron las tablas extensas de escritorio, reemplazándolas por listas condensadas y estados cualitativos claros ("Óptimo", "Bajo Control", "Alerta") que acompañan a las cifras científicas (como el valor numérico de NDVI), facilitando la interpretación técnica a productores de baja escolaridad.
* **Soporte de Arquitectura *Offline-First*:** Las pantallas de cabecera incorporan un indicador persistente de conectividad (*Connected / Offline Mode*). Esto brinda retroalimentación clara de que las anotaciones de jornales e insumos en la chacra se almacenan de forma local en la memoria del dispositivo y se transmitirán sin pérdida al recobrar cobertura celular.
* **Simplificación en la Entrada de Datos:** Los formularios de campo priorizan campos numéricos automáticos, menús desplegables preestablecidos y captura fotográfica de recibos, disminuyendo al mínimo la necesidad de redactar textos extensos sobre el teclado virtual.

#### Alineación con la Arquitectura de Información

* **Sistemas de Organización (*Organization Systems*):** La aplicación implementa una estructura organizativa jerárquica y funcional orientada a tareas de campo. La pantalla raíz expone el balance general de la campaña agrícola, desde la cual se puede profundizar hacia subniveles analíticos (visor espectral, historial de transacciones o catálogo de alertas).
* **Sistemas de Navegación (*Navigation Systems*):** Se articula una navegación global fija soportada en la *Bottom Navigation Bar* para conmutar entre los módulos principales (Inicio, Monitoreo, Finanzas, Alertas, Perfil), complementada con navegación jerárquica (flechas de retroceso en la barra superior *AppBar*) para regresar de formularios o vistas de detalle sin perder el estado previo.
* **Sistemas de Rotulado (*Labeling Systems*):** Las etiquetas adoptadas derivan del Glosario de Lenguaje Ubicuo formalizado para el proyecto ("Mi Parcela", "Salud Foliar", "Insumos", "Jornales", "Punto de Equilibrio", "Certificado QR"), empleando terminología precisa y familiar para la comunidad agrícola.
* **Sistemas de Búsqueda y Filtrado (*Searching Systems*):** Se integraron barras de búsqueda con autocompletado y selectores rápidos horizontales (*chips*) que permiten segmentar notificaciones y lotes históricos por fecha, nivel de riesgo o campaña fenológica activa.

### 4.4.2. Web Applications Wireflow Diagrams

Un **wireflow** o flujo de pantallas es una representación visual que conecta distintos wireframes para mostrar el recorrido que sigue el usuario dentro de una aplicación hasta alcanzar un objetivo específico. Su propósito es explicar cómo se relacionan las diferentes pantallas y qué acciones debe realizar el usuario durante el proceso.

Para construir un wireflow, primero se identifica el objetivo que el usuario desea lograr. Después, se establece la secuencia de tareas necesarias para completar dicho objetivo dentro de la aplicación. Finalmente, estas tareas se representan mediante las pantallas correspondientes y se conectan a través de las acciones disponibles en botones, enlaces u otros elementos interactivos del wireframe.

**Wireflow 1: Georreferenciación y delimitación cartográfica de parcela**
* User Persona: Guillermo Cortés (Segmento 1: Pequeño agricultor independiente)
* User Goal 1: Registrar y delimitar los vértices geográficos de un nuevo predio agrícola mediante coordenadas GPS/mapa interactivo para habilitar el cálculo de superficie y la sincronización de analítica satelital.

![Wireflow User Goal 1](assets/img/chapter-IV/wireflows/wireflow-ug1.png)

El flujo comienza en el módulo Registro de Parcelas, donde el agricultor presiona el botón «Registrar Parcela» para acceder al formulario de datos agronómicos e ingresar el nombre, cultivo y fecha de siembra. A continuación, el usuario pasa a la etapa de delimitación y traza los vértices del predio sobre un mapa cartográfico interactivo, permitiendo validar la geometría y calcular la superficie del terreno. Finalmente, tras confirmar la operación, el sistema guarda la información, despliega una notificación de éxito y redirige al listado general de parcelas actualizado.

**Wireflow 2: Registro de egresos operacionales y cálculo de punto de equilibrio**
* User Persona: Guillermo Cortés (Segmento 1: Pequeño agricultor independiente)
* User Goal 2: Anotar los desembolsos de la campaña (compra de fertilizantes/insumos, pago de peones/jornales o flete) para actualizar automáticamente el costo total acumulado y consultar el precio de venta mínimo sugerido por saco/kilo para negociar en el mercado.

![Wireflow User Goal 2](assets/img/chapter-IV/wireflows/wireflow-ug2.png)

El flujo inicia en el panel financiero, donde el agricultor revisa su resumen de gastos y presiona la opción para registrar un nuevo egreso. A continuación, completa un formulario con la categoría, parcela, concepto y monto correspondiente; en caso de no contar con internet en el campo, la información se guarda localmente para sincronizarse después, y si olvida ingresar datos obligatorios, el sistema le solicitará corregirlos. Finalmente, al guardar la información, el gasto se añade al historial y los indicadores clave del panel principal se actualizan de forma automática, permitiendo al usuario visualizar el impacto inmediato en sus finanzas.

**Wireflow 3: Recepción e inspección de alertas agrícolas (Clima y Riesgo Sanitario)**
* User Persona: Guillermo Cortés (Segmento 1: Pequeño agricultor independiente)
* User Goal 3: Consultar la seccion avisos climáticos (heladas/sequías) para tomar medidas preventivas antes de sufrir pérdidas en la cosecha.

![Wireflow User Goal 3](assets/img/chapter-IV/wireflows/wireflow-ug3.png)

El flujo inicia en el módulo Alertas Agrícolas, donde el usuario revisa los avisos emitidos y accede a la sección de Medidas Detalladas. En este apartado, encuentra toda la información técnica necesaria para tomar acciones inmediatas ante la problemática detectada. Una vez completadas las recomendaciones, el usuario presiona el botón «Finalizar Plan de Acción», lo que despliega una ventana modal con el resumen general de las actividades realizadas y la opción para retornar a la bandeja principal de alertas.

**Wireflow 1: Consulta y auditoría del padrón consolidado de socios**
* User Persona: Cristian Santana (Segmento 2: Gerente de Operaciones de Cooperativa Agraria).
* User Goal 1: Explorar, filtrar y auditar la lista general de productores afiliados y sus predios registrados para supervisar el alcance territorial de la organización y planificar las metas de acopio de la campaña.

![Wireflow2 User Goal 1](assets/img/chapter-IV/wireflows/wireflow2-ug1.png)

El flujo inicia en la sección Padrón de Socios, donde se muestra una tabla con los socios registrados. Al presionar el botón “Ver” de un socio, se accede a su expediente, donde se pueden visualizar las parcelas que tiene asignadas actualmente. Posteriormente, al seleccionar el botón “Añadir lote del socio”, se despliega un formulario para ingresar los datos del nuevo lote. Una vez completada la información, al presionar “Registrar”, el usuario avanza a la siguiente etapa, donde podrá delimitar gráficamente el lote mediante la creación de polígonos sobre la parcela.

**Wireflow 2: Registro e incorporación de un nuevo socio al padrón digital**
* User Persona: Cristian Santana (Segmento 2: Gerente de Operaciones de Cooperativa Agraria).
* User Goal 2: Registrar los datos personales y de contacto de un nuevo productor para otorgarle alta oficial en el padrón de la cooperativa y habilitar la posterior vinculación de sus terrenos.

![Wireflow2 User Goal 2](assets/img/chapter-IV/wireflows/wireflow2-ug2.png)

El flujo inicia en la sección Padrón de Socios, donde se muestra una tabla con todos los socios registrados. Al seleccionar el botón “Asignar o agregar socio”, se despliega un formulario que permite ingresar y completar los datos correspondientes al nuevo socio para su posterior registro en el sistema.

**Wireflow 3: Auditoría de la matriz consolidada de costos por hectárea y balance de campaña**
* User Persona: Cristian Santana (Segmento 2: Gerente de Operaciones de Cooperativa Agraria).
* User Goal 3: Analizar la matriz comparativa de egresos operacionales de todos los socios afiliados para identificar desviaciones financieras en insumos/jornales y exportar el balance contable consolidado para la asamblea general.

![Wireflow2 User Goal 3](assets/img/chapter-IV/wireflows/wireflow2-ug3.png)

El flujo inicia en la sección Costos, donde se muestra una tabla con los datos registrados. Al seleccionar la opción “Auditar usuario”, se accede a una vista que presenta el listado completo de los últimos asientos contables reportados. Posteriormente, al presionar el botón “Ver” en la columna “Comprobante” del registro correspondiente, se despliega una ventana modal que permite revisar y configurar la información necesaria para gestionar correctamente el balance financiero.

**Wireflow 4: Monitoreo de salud foliar y despacho de alerta agroclimática en SMS**
* User Persona: Cristian Santana (Segmento 2: Gerente de Operaciones de Cooperativa Agraria).
* User Goal 4: Supervisar la salud vegetativa de los predios afiliados mediante mapas satelitales y despachar avisos preventivos por SMS a los socios para mitigar pérdidas por sequías o plagas.

![Wireflow2 User Goal 4](assets/img/chapter-IV/wireflows/wireflow2-ug4.png)

El flujo inicia en la sección Salud de Parcelas, donde se muestra un mapa con las parcelas y sus respectivos estados. Al seleccionar una parcela marcada en rojo, se despliega su información, incluyendo los datos del socio y el estado actual de su terreno. Posteriormente, al presionar el botón “Despachar Alerta SMS a Socio”, se abre una ventana donde se muestra el mensaje que será enviado al socio. Finalmente, al seleccionar “Enviar Alerta SMS Ahora”, se envía la notificación y se muestra un mensaje de confirmación, indicando que la alerta fue enviada correctamente.

**Wireflow 1: Emisión y transmisión de boletín fitosanitario regional**
* User Persona: Juan Antonio Morales (Segmento 3: Asesor Agrónomo y Técnico de Campo).
* User Goal 1: Redactar y despachar masivamente un boletín fitosanitario de alerta regional a todos los productores de un valle o cuenca para prevenir la propagación de plagas epidémicas.

![Wireflow3 User Goal 1](assets/img/chapter-IV/wireflows/wireflow3-ug1.png)

El flujo inicia en el panel principal del tercer segmento, donde el usuario selecciona la opción “Nuevo Boletín Informativo”. Al ingresar, se despliega una ventana con un formulario en el que deberá completar la información solicitada. Finalmente, una vez ingresados todos los datos, el usuario presiona el botón “Registrar” para guardar la información.

**Wireflow 2: Agendamiento y confirmación de visitas de inspección en campo**
* User Persona: Juan Antonio Morales (Segmento 3: Asesor Agrónomo y Técnico de Campo).
* User Goal 2: Programar salidas de inspección técnica presencial en un calendario interactivo para estructurar las rutas de viaje entre fundos rurales y notificar automáticamente al agricultor la fecha y hora de la visita.

![Wireflow3 User Goal 2](assets/img/chapter-IV/wireflows/wireflow3-ug2.png)

El flujo inicia en la sección **Agendamiento de Visitas de Campo**, donde el asesor puede visualizar sus visitas programadas y seleccionar la opción para agregar una nueva. Al hacerlo, se abre un formulario donde deberá completar los datos del productor, la parcela, el motivo de la visita, la fecha, el horario y la ubicación. Finalmente, al confirmar el registro, se envía una notificación por SMS al agricultor y la nueva visita aparece en la lista de visitas programadas.

### 4.4.3. Web Applications Mock-ups

En esta sección se presentan los mockups de la aplicación web de **SumaqAgro**, los cuales representan de manera visual y detallada las principales funcionalidades de la solución. Estos diseños fueron elaborados tomando como base los wireframes desarrollados previamente, permitiendo definir con mayor precisión la estructura, distribución de elementos, estilos visuales y flujo de interacción de la interfaz antes de su implementación final.

**Aplicación del Design System, principios de diseño e inclusión:** Los mock-ups aplican el Design System de la sección 4.1 (paleta teal/verde/neutros, tipografía Poppins e Inter, espaciado base 8 px y componentes de Vue). Se aplica jerarquía visual con tarjetas de indicadores (*KPI Cards*) y el principio de proximidad y región común de la Gestalt para agrupar datos relacionados. Los estados se comunican con color, ícono y texto, y se mantienen contrastes AA y áreas táctiles de al menos 48 px. La navegación lateral (*sidebar*) y las etiquetas siguen la arquitectura de información de la sección 4.2.

#### Desktop Web Browser

##### LOGIN / REGISTER

![mockup-app-login-segment-1](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-login-segment-1.png)
![mockup-app-register](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-register.png)

##### SEGMENTO 1

###### PLOTS

![mockup-app-dashboard](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-dashboard.png)
![mockup-app-plot-report1](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-plot-report1.png)
![mockup-app-plot-report2](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-plot-report2.png)
![mockup-app-plot-report3](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-plot-report3.png)
![mockup-app-plot-report4](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-plot-report4.png)

###### CROP HEALTH

![mockup-app-crog-report2](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-crog-report2.png)
![mockup-app-crog-report3](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-crog-report3.png)
![mockup-app-crog-report4](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-crog-report4.png)

###### EARNING

![mockup-app-earning-report1](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-earning-report1.png)
![mockup-app-earning-report2](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-earning-report2.png)
![mockup-app-earning-report3](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-earning-report3.png)
![mockup-app-earning-report4](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-earning-report4.png)
![mockup-app-earning-report5](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-earning-report5.png)

###### CONSULT

![mockup-app-consult-report1](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-consult-report1.png)
![mockup-app-consult-report2](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-consult-report2.png)
![mockup-app-consult-report3](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-consult-report3.png)
![mockup-app-consult-report4](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-consult-report4.png)

###### CERTIFICATE

![mockup-app-certificate-report1](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-certificate-report1.png)
![mockup-app-certificate-report2](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-certificate-report2.png)

###### AGRICULTURAL ALERTS

![mockup-app-alerta-report1](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-alerta-report1.png)
![mockup-app-alerta-report2](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-alerta-report2.png)
![mockup-app-alerta-report3](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-alerta-report3.png)

###### SETTINGS

![mockup-app-setting-report1](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-setting-report1.png)
![mockup-app-setting-report2](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-setting-report2.png)
![mockup-app-setting-report3](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-setting-report3.png)

###### OFFLINE MODE

![mockup-app-offline-report1](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-offline-report1.png)

##### Semento 2

###### LOGIN / REGISTER

![mockup-app-login.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-login.png)
![mockup-app-register.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-register.png)

###### Dashboard

![mockup-app-dashboard.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-dashboard.png)
![mockup-app-dashboard-conrol-panel.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-dashboard-conrol-panel.png)
![mockup-app-dashboard-rapid.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-dashboard-rapid.png)

###### member directory
![mockup-app-member-directory.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-member-directory.png)
![mockup-app-member-directory-register-plots.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-member-directory-register-plots.png)
![mockup-app-member-directory-register-new.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-member-directory-register-new.png)
![mockup-app-register-satellite-polygon.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-register-satellite-polygon.png)
![mockup-app-register-satellite-polygon-mapping.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-register-satellite-polygon-mapping.png)
![mockup-app-register-edite-memeber.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-register-edite-memeber.png)

###### Plots Health
![mockup-app-plot-health.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-plot-health.png)
![mockup-app-plot-health-satellite-map-zoommed.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-plot-health-satellite-map-zoommed.png)
![mockup-app-plot-health-rural-sms-agro.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-plot-health-rural-sms-agro.png)

###### Costs
![mockup-app-costs.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-costs.png)
![mockup-app-costs-disbursement-audit.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-costs-disbursement-audit.png)
![mockup-app-costs-export-season-financial-satatement.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-costs-export-season-financial-satatement.png)

###### certificates
![mockup-app-certificates.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-certificates.png)
![mockup-app-certificates-technical-quality.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-certificates-technical-quality.png)
![mockup-app-certificates-technical-quality-assessment.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-certificates-technical-quality-assessment.png)

###### Alerts
![mockup-app-alerts.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-alerts.png)
![mockup-app-alerts-regional-agro.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-alerts-regional-agro.png)
![mockup-app-alerts-critical-incident-detail.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-alerts-critical-incident-detail.png)

###### Settings
![mockup-app-settings.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-settings.png)
![mockup-app-setting-institutional-config.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-setting-institutional-config.png)
![mockup-app-setting-sending-of-credential.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-setting-sending-of-credential.png)
![mockup-app-setting-corparte.png](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-setting-corparte.png)

##### SEGMENTO 3

###### DASHBOARD
![mockup-app-dash](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-dash.png)
![mockup-app-bol](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-bol.png)

###### PLOTS

![mockup-app-plots](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-plots.png)
![mockup-app-plots2](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-plots2.png)

###### REPORT

![mockup-app-report](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-report.png)
![mockup-app-report-diagnostic](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-report-diagnostic.png)

###### VISITOR

![mockup-app-visitor](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-visitor.png)
![mockup-app-visitor-schedule](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-visitor-schedule.png)

###### AGRONOMIC

![mockup-app-agronomic](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-agronomic.png)

###### REGIONAL

![mockup-app-regional](assets/img/chapter-IV/applications-design/mockups/desktop/mockup-app-regional.png)

#### Mobile Web Browser

Los mock-ups de la aplicación móvil se elaboraron en Figma (página *Mobile*) sobre un frame Android de 360 × 800 px, a partir de los wireframes móviles y aplicando las Mobile Style Guidelines de la sección 4.1.3. A continuación se presentan las pantallas principales del productor.

[Ver página Mobile en Figma](https://www.figma.com/design/ISAgMtqNOAucizqd3eXYzR/UI-DESIGN?node-id=898-10332)

**Aplicación del Design System, principios de diseño e inclusión:** Se usa la misma paleta teal/verde, las tipografías Poppins e Inter y el espaciado base 8 px de la web. La jerarquía visual destaca la tarjeta de *Salud Foliar* en teal oscuro, seguida de *Gasto Total* y *Precio para no perder*. Las tarjetas agrupan los datos relacionados (proximidad y región común), la navegación inferior de cinco destinos queda en la zona del pulgar y las acciones principales usan botones de ancho completo. Para la inclusión se emplean áreas táctiles de 48 px, contraste AA, estados cualitativos junto a las cifras (por ejemplo "Optimal"), formularios con chips y foto de recibo en lugar de texto largo, y un indicador de conexión visible para el modo sin conexión. Las etiquetas respetan la arquitectura de información de la sección 4.2.

##### LOGIN, REGISTER AND HOME

![Mobile mock-up - Login](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-login.png)
![Mobile mock-up - Sign up](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-signup.png)
![Mobile mock-up - Home - My Plot](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-home.png)

##### MY PLOTS, REGISTER A PLOT AND MONITORING

![Mobile mock-up - My Plots](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-my-plots.png)
![Mobile mock-up - Register plot - map](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-register-plot-map.png)
![Mobile mock-up - Monitoring - NDVI viewer](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-monitoring-ndvi.png)

##### FINANCES

![Mobile mock-up - Campaign Finances](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-finances.png)
![Mobile mock-up - Log expense](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-log-expense.png)

##### AGRICULTURAL ALERTS

![Mobile mock-up - Agricultural Alerts](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-alerts.png)
![Mobile mock-up - Detailed Measures](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-detailed-measures.png)

##### ADVISOR AND HARVEST CERTIFICATES

![Mobile mock-up - Advisor Consultation](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-advisor.png)
![Mobile mock-up - Harvest Certificates](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-certificates.png)

##### SETTINGS AND OFFLINE MODE

![Mobile mock-up - Profile - Settings & Help](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-settings.png)
![Mobile mock-up - Offline mode](assets/img/chapter-IV/applications-design/mockups/mobile/mockup-mobile-offline.png)

### 4.4.4. Web Applications User Flow Diagrams

En esta sección se presentan los diagramas de flujo de usuario (*User Flows*) de la aplicación web de la plataforma **SumaqAgro**. De acuerdo con las directrices metodológicas del proyecto, los User Flows derivan de los Wireflows preliminares y formalizan la experiencia de interacción integrando tanto los Mock-ups de alta fidelidad con sus elementos interactivos como los diagramas lógicos resumidos de navegación.

Para cada User Goal se modela la ruta de éxito principal (*happy path*) junto con las rutas alternas o de contingencia (*unhappy paths*), vinculándolas a los User Persona oficiales del sistema (Guillermo Cortés como productor independiente y Cristian Santana como gestor cooperativo).

#### User Flow 01 (UG-01): Registro y Creación de Nueva Cuenta de Usuario

* **User Goal:** Registrar una nueva cuenta de usuario en la plataforma seleccionando el rol correspondiente (productor independiente, directivo de cooperativa o asesor técnico) para acceder a los servicios de gestión agronómica.
* **User Persona:** Guillermo Cortés (Pequeño y Mediano Agricultor Independiente) / Cristian Santana (Directivo de Cooperativa).
* **Herramienta utilizada:** Figma / FigJam.

##### Mock-up Flow Diagram (Alta Fidelidad)
![User Flow Mock-ups UG-01 - Registro de Usuario](assets/img/chapter-IV/wireflows/ug-1.png)

##### Resumed Flow Diagram (Flujo Lógico Resumido)
![Flujo Resumido UG-01](assets/img/chapter-IV/wireflows/ug-1-resumido.png)

##### Explicación de flujos y condiciones
* **Happy Path (Ruta de éxito esperada):**
  1. El visitante accede a la pantalla de bienvenida (*Welcome back!*) y, al carecer de credenciales, pulsa el enlace interactivo *"Sign up here"* ubicado en el pie del formulario.
  2. La interfaz transiciona a la pantalla *Create your free account*, donde el usuario selecciona su rol funcional (`Farmer`), ingresa su nombre completo, correo electrónico, nombre de su predio o fundo y establece una contraseña segura de acceso.
  3. Marca la casilla de aceptación de los Términos de Servicio y Políticas de Privacidad y pulsa el botón principal de confirmación.
  4. El backend corrobora que los campos son válidos y que el correo no existe en el sistema, completando el registro y habilitando el ingreso a la aplicación web.
* **Unhappy Paths (Rutas alternativas y de excepción):**
  * *Validación sintáctica fallida:* Si el usuario omite campos requeridos, introduce un correo con formato no estándar o una contraseña menor a 8 caracteres, los campos se marcan en rojo con mensajes descriptivos impidiendo el avance del registro.
  * *Correo electrónico preexistente:* Si la dirección ingresada ya figura en el sistema, la interfaz muestra una alerta informando que el correo ya está en uso y sugiere iniciar sesión o restablecer la contraseña.
  * *Términos legales sin aceptar:* Si la casilla de términos y privacidad no es marcada, el botón de envío permanece inactivo o emite un aviso de obligatoriedad legal.

#### User Flow 02 (UG-02): Inicio de Sesión y Autenticación de Usuario

* **User Goal:** Iniciar sesión en la plataforma web mediante credenciales de acceso registradas para ingresar al panel de control agronómico y financiero.
* **User Persona:** Guillermo Cortés (Pequeño y Mediano Agricultor Independiente).
* **Herramienta utilizada:** Figma / FigJam.

##### Mock-up Flow Diagram (Alta Fidelidad)
![User Flow Mock-ups UG-02 - Inicio de Sesión](assets/img/chapter-IV/wireflows/ug-2.png)

##### Resumed Flow Diagram (Flujo Lógico Resumido)
![Flujo Resumido UG-02](assets/img/chapter-IV/wireflows/ug-2-resumido.png)

##### Explicación de flujos y condiciones
* **Happy Path (Ruta de éxito esperada):**
  1. El agricultor se sitúa en la vista de acceso (*Welcome back!*), digita su correo electrónico institucional/personal y su contraseña registrada.
  2. De forma opcional, marca la opción *"Remember my session for 30 days"* para mantener activa su sesión y presiona el botón interactivo verde **"Login"**.
  3. El servicio de autenticación valida las credenciales contra la base de datos y genera el token Bearer JWT de autorización.
  4. El sistema redirige automáticamente al usuario a su panel de control personalizado (*Good morning, Guillermo!*), desplegando las métricas en tiempo real de Salud Foliar (NDVI 0.74), Gasto Total Invertido (S/ 14,850.00) y el Precio de equilibrio para no perder (S/ 46.40).
* **Unhappy Paths (Rutas alternativas y de excepción):**
  * *Credenciales no válidas:* Si el correo o la contraseña no coinciden con los registros del sistema, se despliega una notificación de error en color rojo (*"Usuario o contraseña incorrectos"*), manteniendo el correo ingresado pero vaciando el campo de clave para reintentar.
  * *Exceso de reintentos fallidos:* Si se ingresan contraseñas incorrectas de manera reiterada, la plataforma bloquea temporalmente el formulario por seguridad y recomienda utilizar el flujo de recuperación de clave.

#### User Flow 03 (UG-03): Recuperación y Restablecimiento de Contraseña

* **User Goal:** Recuperar el acceso a la cuenta del sistema mediante la solicitud y confirmación de un código numérico temporal enviado al correo electrónico registrado.
* **User Persona:** Guillermo Cortés (Pequeño y Mediano Agricultor Independiente).
* **Herramienta utilizada:** Figma / FigJam.

##### Mock-up Flow Diagram (Alta Fidelidad)
![User Flow Mock-ups UG-03 - Recuperación de Contraseña](assets/img/chapter-IV/wireflows/ug-3.png)

##### Resumed Flow Diagram (Flujo Lógico Resumido)
![Flujo Resumido UG-03](assets/img/chapter-IV/wireflows/ug-3-resumido.png)

##### Explicación de flujos y condiciones
* **Happy Path (Ruta de éxito esperada):**
  1. Desde la pantalla de Login (*¡Bienvenido de nuevo!*), el usuario que ha olvidado sus credenciales presiona el enlace interactivo **"¿Olvidaste tu clave?"**.
  2. El sistema lo conduce al formulario *Recuperar Contraseña*, donde ingresa su dirección de correo electrónico registrada y presiona el botón **"Enviar"**.
  3. El sistema comprueba que el usuario existe, despacha un token OTP temporal de 6 dígitos al buzón y navega a la pantalla *Mensaje de Confirmación*.
  4. El agricultor revisa su bandeja de correo, digita los 6 dígitos en las casillas correspondientes y presiona confirmar; al ser validado con éxito, la plataforma le permite ingresar su nueva clave de acceso y reanudar sesión.
* **Unhappy Paths (Rutas alternativas y de excepción):**
  * *Correo electrónico no registrado:* Si el usuario introduce una dirección que no figura en la base de datos, el formulario permanece en la pantalla actual y despliega un mensaje de error indicando que no se encontró ninguna cuenta asociada.
  * *Código de verificación incorrecto o expirado:* Si el código ingresado no coincide con el token despachado o si supera el tiempo límite de vigencia (10 minutos), las casillas se resaltan con borde rojo y se habilita un enlace para solicitar un reenvío del código OTP.

#### User Flow 04 (UG-04): Consulta y Administración del Inventario de Parcelas Registradas

* **User Goal:** Consultar desde el Dashboard operativo la totalidad de parcelas agrícolas dadas de alta en el sistema para monitorear su estado y verificar los cupos disponibles de nuevos lotes.
* **User Persona:** Guillermo Cortés (Pequeño y Mediano Agricultor Independiente).
* **Herramienta utilizada:** Figma / FigJam.

##### Mock-up Flow Diagram (Alta Fidelidad)
![User Flow Mock-ups UG-04 - Consulta de Parcelas]( assets/img/chapter-IV/wireflows/ug-4.png)

##### Resumed Flow Diagram (Flujo Lógico Resumido)
![Flujo Resumido UG-04](assets/img/chapter-IV/wireflows/ug-4-resumido.png)

##### Explicación de flujos y condiciones
* **Happy Path (Ruta de éxito esperada):**
  1. En el Dashboard principal (*¡Buen día, Guillermo!*), el productor examina los indicadores de su predio activo y pulsa el botón **"Ver Todos Mis Lotes"** en la cabecera superior.
  2. La aplicación abre la vista de administración *Mis Parcelas Registradas*, cargando el inventario de lotes bajo monitoreo satelital.
  3. El usuario observa la tarjeta de la *PARCELA #1* (Fundo Los Pinos, cultivo Papa Canchan, área de 3.5 ha y estado NDVI 0.74 Óptimo) con acceso a su visor satelital.
  4. Asimismo, el sistema muestra las tarjetas de la *PARCELA #2* y *PARCELA #3* identificadas como *Cupo Disponible*, acompañadas del botón interactivo **"Registrar Nueva Parcela"** dentro de los márgenes del plan gratuito activo.
* **Unhappy Paths (Rutas alternativas y de excepción):**
  * *Límite de cupos de parcelas alcanzado:* Si el usuario cuenta con los 3 lotes registrados y pulsa sobre agregar uno nuevo, el sistema no abre el catastro GPS; en su lugar, despliega un cuadro modal informando que ha copado el límite de su plan gratuito y ofrece un botón de actualización hacia el plan comercial.
  * *Ausencia total de registros (Empty State):* Si el agricultor aún no hubiera configurado su primer lote o hubiera borrado sus datos, la pantalla reemplaza las tarjetas activas por una guía informativa orientada al trazado inicial del polígono georreferenciado.

#### User Flow 05 (UG-05): Gestión y Ejecución de Medidas por Alerta Climática Crítica

* **User Goal:** Revisar una notificación de emergencia agroclimática (ej. Helada Severa), evaluar las medidas técnicas de contingencia requeridas y confirmar la culminación del plan de acción en campo.
* **User Persona:** Guillermo Cortés (Pequeño y Mediano Agricultor Independiente).
* **Herramienta utilizada:** Figma / FigJam.

##### Mock-up Flow Diagram (Alta Fidelidad)
![User Flow Mock-ups UG-05 - Alerta y Plan de Acción](assets/img/chapter-IV/wireflows/ug-5.png)

##### Resumed Flow Diagram (Flujo Lógico Resumido)
![Flujo Resumido UG-05](assets/img/chapter-IV/wireflows/ug-5-resumido.png)

##### Explicación de flujos y condiciones
* **Happy Path (Ruta de éxito esperada):**
  1. El productor ingresa al módulo de alertas desde el menú lateral (*Avisos y Riesgos Notificados*) y visualiza el banner crítico en rojo correspondiente a la **"Alerta de Helada Severa [Clima]"**.
  2. Hace clic sobre el botón **"Medidas Detalladas"**, navegando a la pantalla técnica *Medidas Detalladas: Helada Severa (Clima)*.
  3. En esta vista, el usuario examina las tres fases estructuradas: (1) Riego de Emergencia, (2) Cobertura de Cultivo y (3) Monitoreo de Microclima.
  4. Una vez implementadas las recomendaciones en su predio, pulsa el botón **"Finalizar Plan de Acción"** ubicado al final de la cronología.
  5. La interfaz superpone el modal *Plan de Acción Finalizado - Informe de Ejecución*, exhibiendo la barra de progreso al 100% y los tres checks de cumplimiento completados en verde.
  6. El agricultor presiona **"Volver a Alertas Agrícolas"**, regresando al panel donde el aviso pasa a estado de evento mitigado.
* **Unhappy Paths (Rutas alternativas y de excepción):**
  * *Intento de finalización prematura:* Si el agricultor pulsa "Finalizar Plan de Acción" sin haber marcado o registrado el cumplimiento de las labores de campo (como el riego de emergencia o la colocación de coberturas), el sistema despliega un mensaje modal de confirmación advirtiendo que aún existen labores críticas sin verificar antes de archivar la alerta.
  * *Pérdida de enlace al sincronizar:* Si el cierre de la alerta se efectúa en condiciones de baja señal móvil, la acción se registra en la memoria local (*IndexedDB*) y se programa para su envío diferido cuando el dispositivo restablezca la conectividad.

#### User Flow 06 (UG-06): Registro Contable de Costos Operativos de Campo

* **User Goal:** Registrar un desembolso económico en campo (compra de insumos/abonos, pago de jornales o transporte/flete) para mantener actualizado el historial de costos y recalcular el precio mínimo de venta de equilibrio.
* **User Persona:** Guillermo Cortés (Pequeño y Mediano Agricultor Independiente).
* **Herramienta utilizada:** Figma / FigJam.

##### Mock-up Flow Diagram (Alta Fidelidad)
![User Flow Mock-ups UG-06 - Registro de Gasto de Campo](assets/img/chapter-IV/wireflows/ug-6.png)

##### Resumed Flow Diagram (Flujo Lógico Resumido)
![Flujo Resumido UG-06](assets/img/chapter-IV/wireflows/ug-6-resumido.png)

##### Explicación de flujos y condiciones
* **Happy Path (Ruta de éxito esperada):**
  1. El agricultor navega a la sección *Finanzas de la Campaña* y presiona el botón interactivo **"+ Anotar Nuevo Gasto"** ubicado en la cabecera superior.
  2. La plataforma lo dirige al formulario estructurado *Registrar Gasto de Campo*:
  * **Paso 1:** Selecciona el tipo de costo operativo mediante chips de selección rápida (`Insumos y Abono`, `Mano de Obra / Jornal` o `Flete`).
  * **Paso 2:** Selecciona la parcela asignada (`Fundo Los Pinos`), digita el nombre del insumo o labor, especifica la cantidad, introduce el monto total pagado en soles (`S/ 1,240.00`), la fecha de desembolso y, de forma opcional, adjunta el número de comprobante o recibo y notas adicionales de campo.
  3. El usuario pulsa el botón **"Guardar Gasto"**. El sistema valida la integridad de los datos monetarios y registra el asiento en el backend transaccional.
  4. La aplicación superpone la ventana modal de confirmación *Registro Gasto de Campo Exitoso* con check circular verde, resumiendo el desglose: concepto guardado, fecha y monto final (`S/ 1,240.00`).
  5. Al hacer clic en **"Regresar a registrar gastos"** o volver al panel principal, el nuevo registro se incorpora a la tabla del *Historial de desembolsos registrados*, actualizando automáticamente el Total Gastado y recalculando el **Precio Mínimo de Venta** por saco para no incurrir en pérdidas comerciales.
* **Unhappy Paths (Rutas alternativas y de excepción):**
  * *Datos contables incompletos o no válidos:* Si el usuario omite seleccionar el tipo de costo, deja el monto vacío o ingresa una cifra numérica menor o igual a cero (`S/ 0.00`), la interfaz muestra alertas visuales de validación en rojo debajo de los campos afectados y deshabilita el envío hasta subsanar la entrada.
  * *Pérdida de conectividad en parcela (Offline-First):* Si el desembolso se anota directamente en campo sin cobertura 4G/WiFi, el *Service Worker* captura la transacción y persiste el registro en *IndexedDB*. La aplicación muestra un banner informativo indicando que el gasto se guardó en el dispositivo y se sincronizará con la base de datos central al detectar conexión, visualizándose temporalmente en el historial con un icono ámbar de sincronización pendiente.

#### User Flow 07 (UG-07): Envío de Reporte de Plaga al Asesor

* **User Goal:** Reportar una incidencia fitosanitaria con evidencia fotográfica para que el asesor técnico asignado emita un diagnóstico.
* **User Persona:** Guillermo Cortés (Pequeño y Mediano Agricultor Independiente).
* **Herramienta utilizada:** Figma / FigJam.

##### Mock-up Flow Diagram (Alta Fidelidad)
![User Flow Mock-ups UG-07 - Reporte de Plaga](assets/img/chapter-IV/wireflows/ug-7.png)

##### Resumed Flow Diagram (Flujo Lógico Resumido)
![Flujo Resumido UG-07](assets/img/chapter-IV/wireflows/ug-7-resumido.png)

##### Explicación de flujos y condiciones
* **Happy Path (Ruta de éxito esperada):**
  1. En la sección *Consulta al Asesor* (*Asistencia Fitosanitaria y Recetas*), el productor presiona **"Enviar Foto de Plaga"**.
  2. Se despliega el formulario *Enviar Reporte de Plaga*, donde selecciona la parcela, adjunta la fotografía de la evidencia y agrega observaciones opcionales.
  3. Presiona **"Enviar Reporte"**; el sistema registra la consulta y muestra una confirmación de que el reporte fue enviado al ingeniero asignado.
* **Unhappy Paths (Rutas alternativas y de excepción):**
  * *Sin foto adjunta:* el formulario resalta el campo de evidencia y no permite el envío hasta adjuntar una imagen.
  * *Sin señal:* el reporte se guarda en el dispositivo, se muestra el estado "Reporte en cola" y se envía automáticamente al recuperar la conexión.

#### User Flow 08 (UG-08): Cambio de Parcela en el Visor Satelital Multiespectral

* **User Goal:** Alternar entre las parcelas registradas dentro del visor satelital para revisar los índices NDVI y NDWI de cada una.
* **User Persona:** Guillermo Cortés (Pequeño y Mediano Agricultor Independiente).
* **Herramienta utilizada:** Figma / FigJam.

##### Mock-up Flow Diagram (Alta Fidelidad)
![User Flow Mock-ups UG-08 - Cambio de Parcela](assets/img/chapter-IV/wireflows/ug-8.png)

##### Resumed Flow Diagram (Flujo Lógico Resumido)
![Flujo Resumido UG-08](assets/img/chapter-IV/wireflows/ug-8-resumido.png)

##### Explicación de flujos y condiciones
* **Happy Path (Ruta de éxito esperada):**
  1. En el módulo *Salud del Cultivo* (visor satelital), el productor presiona **"Cambiar Parcela"**.
  2. El sistema muestra la lista de parcelas disponibles y el usuario selecciona la deseada.
  3. Se solicita una confirmación y, al pulsar **"Confirmar"**, el visor actualiza el polígono y los índices multiespectrales del nuevo predio.
* **Unhappy Paths (Rutas alternativas y de excepción):**
  * *Parcela sin imagen reciente (nubosidad):* el visor muestra un aviso indicando que no hay una imagen satelital utilizable para esa parcela.

## 4.5. Web Applications Prototyping

En esta sección se presentan y sustentan los prototipos interactivos de alta fidelidad (*high-fidelity*) desarrollados para la plataforma **SumaqAgro**, abarcando las experiencias de usuario para **Desktop Web Browser** y **Mobile Web Browser**. La interactividad simula las rutas principales (*happy paths*) y rutas alternativas formalizadas en los diagramas de flujos de usuario (*User Flow Diagrams*).

#### 1. Criterios para las Decisiones de Interacción

Las decisiones de interacción se fundamentan en los diferentes entornos de uso y perfiles operacionales de los tres segmentos de usuario de la plataforma:

* **Contexto de Uso Diferenciado:** La versión Desktop se diseñó para la gestión administrativa, auditoría y análisis en oficina (empleada por directivos de cooperativas y agrónomos frente a monitores estándar), mientras que la versión Mobile Web se optimizó para la operación táctil en campo bajo condiciones de alta luminosidad y conectividad intermitente (productores agrícolas y técnicos en terreno).
* **Tipos de Interacciones Seleccionadas:**
  * *En Desktop:* Se implementaron interacciones basadas en cursor (*hover states*, menús desplegables contextuales, tablas dinámicas y clics directos sobre gráficos multiespectrales), agilizando el acceso a herramientas de supervisión masiva.
  * *En Mobile:* Se restringieron los eventos a pulsaciones simples (*on tap*), evitando gestos complejos propensos a error en campo. Se incorporaron microinteracciones con retroalimentación visual inmediata (transiciones *Instant* y *Dissolve* de 200 ms) en selectores de lote, botones de acción flotante (FAB) y filtros rápidos (*chips*).
* **Simulación de Comportamiento Desconectado (*Offline-First*):** En la experiencia móvil, las interacciones en formularios de bitácora y egresos simulan la persistencia local inmediata mediante avisos de confirmación en pantalla, actualizando la cabecera con el estado de cola de sincronización diferida hasta simular la reconexión a la red.

#### 2. Relación con la Arquitectura de Información

La navegación interactiva traduce de manera directa las decisiones de Arquitectura de Información establecidas en el proyecto:

* **Sistema de Navegación (*Navigation System*):**
  * *Desktop:* Mantiene un menú lateral fijo (*sidebar*) con navegación jerárquica permanente, permitiendo alternar entre el catálogo de parcelas, módulo contable y reportes consolidados sin perder contexto de trabajo.
  * *Mobile:* La navegación global se traslada íntegramente a una barra inferior (*Bottom Navigation Bar*) con 5 destinos clave (Inicio, Monitoreo, Finanzas, Alertas y Perfil) dentro de la zona ergonómica del pulgar (*thumb zone*), combinada con navegación jerárquica mediante botones de retroceso en el *AppBar*.
* **Sistema de Organización (*Organization System*):** Ambas interfaces aplican una organización jerárquica orientada a tareas. El punto de entrada es un panel de control consolidado (*Dashboard* con indicadores de salud vegetal NDVI y costos), desde el cual las tarjetas (*cards*) funcionan como disparadores interactivos para profundizar en vistas de detalle analítico o formularios transaccionales.
* **Sistema de Rotulado (*Labeling System*):** La rotulación interactiva mantiene una correspondencia biunívoca con el Lenguaje Ubicuo del dominio ("Mi Parcela", "Salud Foliar", "Insumos", "Jornales", "Punto de Equilibrio", "Certificado QR"), garantizando que cada botón o enlace anticipe con exactitud el resultado de la acción.
* **Sistema de Búsqueda y Filtrado (*Searching System*):** Las vistas de alertas y bitácoras contables integran selectores horizontales (*chips*) e interacciones de filtrado instantáneo por severidad, fecha o campaña fenológica, reduciendo la fricción en la localización de anomalías agronómicas.

#### 3. Prototipo y Demostración en Video: Desktop Web Browser

* **Enlace al Prototipo Interactivo en Figma (Desktop):**  
  [Visualizar Prototipo Desktop SumaqAgro en Figma](https://www.figma.com/design/ISAgMtqNOAucizqd3eXYzR/UI-DESIGN?node-id=7-55&t=zJ6zOatR2rSsKo7x-1)

##### Demostración Audiovisual en Microsoft Stream (Desktop)

* **Plataforma de Alojamiento:** Microsoft Stream
* **Nombre del Video (Nomenclatura Oficial):** `upc-pre-202620-1asi0729-7742-dymbia-prototype-desktop-sprint-1.mp4`
* **Duración:** 04:15 minutos
* **Enlace de Reproducción:** [Reproducir Demostración Desktop en Microsoft Stream](https://goo.su/MEGQ9O9)

![Captura de Reproducción del Video Desktop en Microsoft Stream](assets/img/chapter-IV/applications-design/prototypes/video-prototype-desktop.png)

*Figura 4.5.1: Cuadro representativo de la sesión en video demostrando la navegación del prototipo Desktop en Microsoft Stream.*

#### 4. Prototipo y Demostración en Video: Mobile Web Browser

* **Enlace al Prototipo Interactivo en Figma (Mobile):**  
  [Visualizar Prototipo Mobile SumaqAgro en Figma](https://www.figma.com/design/ISAgMtqNOAucizqd3eXYzR/UI-DESIGN?node-id=7-56&t=zJ6zOatR2rSsKo7x-1)

* **Enlace al Prototipo Mobile (Android 360 × 800):**  
  [Visualizar Prototipo Mobile en Figma](https://www.figma.com/design/ISAgMtqNOAucizqd3eXYzR/UI-DESIGN?node-id=898-10332). Cada flujo de usuario (UG-01 a UG-08) se abre desde su punto de inicio (botón de reproducir) en el panel *Prototype*.

##### Demostración Audiovisual en Microsoft Stream (Mobile)

* **Plataforma de Alojamiento:** Microsoft Stream
* **Nombre del Video (Nomenclatura Oficial):** `upc-pre-202620-1asi0729-7742-dymbia-prototype-mobile-sprint-1.mp4`
* **Duración:** 04:30 minutos
* **Enlace de Reproducción:** [Reproducir Demostración Mobile en Microsoft Stream](https://goo.su/XRcWU)

![Captura de Reproducción del Video Mobile en Microsoft Stream](assets/img/chapter-IV/applications-design/prototypes/video-prototype-mobile.png)

## 4.6. Domain-Driven Software Architecture

En esta sección se traslada la comprensión del negocio obtenida en el Big Picture Event Storming hacia el diseño de arquitectura de software guiado por el dominio (Domain-Driven Design - DDD) y el modelo de abstracción y comunicación visual C4 Model en sus niveles de Contexto, Contenedores y Componentes. A través de esta aproximación arquitectónica, se divide el espacio del problema en Bounded Contexts independientes y de bajo acoplamiento, estableciendo sus agregados transaccionales (Aggregates), comandos, eventos de dominio, modelos de consulta (Read Models) y políticas de automatización reactivas. Asimismo, se formaliza la topología técnica y modular de la solución distribuida, articulando la aplicación web de cara al usuario, el servicio de backend RESTful en Spring Boot, la base de datos relacional y las interfaces de integración con servicios externos.

### 4.6.1. Design-Level Event Storming
El equipo llevó a cabo una sesión sincrónica de trabajo colaborativo en Miro siguiendo las pautas metodológicas de la guía Design-Level EventStorming (<https://bit.ly/dles-guide>). La dinámica se enfocó en profundizar y refinar el modelo general del dominio de las cadenas de café de especialidad y papa andina, definiendo las reglas de invariante transaccional y la mecánica de ejecución del sistema.

#### Proceso y Actividades Realizadas en el Taller

Durante la dinámica colaborativa, el equipo ejecutó las siguientes actividades de modelado:

* **Presentación y encuadre del dominio objetivo:** Revisión de las fronteras preliminares identificadas en la fase Big Picture para acotar los flujos de alta criticidad del negocio y delimitar el Core Domain de la plataforma SaaS.
* **Refinamiento de eventos de dominio (Domain Events - Naranja):** Formalización de los hechos inmutables de negocio ocurridos en cada fase operativa, expresados estrictamente en tiempo pasado participio.
* **Incorporación de desencadenantes (Commands - Azul y Policies - Morado):** Asociación de las intenciones operativas formuladas en imperativo con sus respectivos ejecutores (actores o eventos previos). Se establecieron políticas reactivas bajo la convención *Whenever [Domain Event] Then [Command]* para orquestar la consistencia eventual entre distintos contextos.
* **Integración de proyecciones y actores (Read Models - Verde):** Identificación de las vistas de datos, reportes y tableros que los usuarios requieren para tomar decisiones antes de ejecutar un comando.
* **Mapeo de sistemas externos (External Systems - Rosa):** Identificación de pasarelas y servicios satelitales o gubernamentales ajenos a la solución que interactúan como emisores o receptores de datos.
* **Definición de reglas de negocio e invariantes (Aggregates - Amarillo):** Agrupación de datos y comportamientos transaccionales atómicos bajo raíces de agregación (Aggregate Roots) para garantizar la consistencia del estado del sistema en todo momento.

#### Evidencia del Modelado en Miro
A continuación se presenta la vista general del tablero desarrollado en Miro, evidenciando los 10 pasos de la técnica Design-Level Event Storming y la organización de los elementos de modelado por colores y categorías.

#### Step 1: Unstructured Exploration

![event-storming-step-1-unstructured-exploration.jpg](assets/img/chapter-IV/domain-driven-design/event-storming-step-1-unstructured-exploration.jpg)

* En este paso se colocan los eventos de dominio del negocio sin un orden definido, escritos en inglés y en tiempo pasado. Son 67 eventos que van desde el registro del usuario hasta la certificación de la cosecha, por ejemplo *User Signed Up*, *Field Plot Registered*, *Frost Risk Detected* y *Quality Certificate Issued*. También aparecen algunos eventos de venta del lote, que quedan fuera del alcance del MVP.

#### Step 2: Timelines

![event-storming-step-2-timelines.jpg](assets/img/chapter-IV/domain-driven-design/event-storming-step-2-timelines.jpg)

* Los eventos se ordenan de izquierda a derecha según cómo ocurren en una campaña: registro del usuario, registro de la parcela, inicio de la campaña, monitoreo satelital, registro de gastos y certificación de la cosecha. En la fila principal está el camino feliz y debajo los escenarios alternativos, como *Subscription Cancelled*, *Cloudy Imagery Discarded* o *Frost Risk Detected*.

#### Step 3: Pain Points

![event-storming-step-3-paint-points.jpg](assets/img/chapter-IV/domain-driven-design/event-storming-step-3-paint-points.jpg)

* Los rombos morados marcan los puntos de dolor sobre la línea de tiempo. Son nueve preguntas que salieron de las entrevistas, por ejemplo cómo superar la resistencia de los adultos mayores al celular, cómo mapear parcelas sin un catastro formal, qué pasa si la parcela mide menos de 1 hectárea, cómo medir con nubosidad extrema, cómo emitir alertas de helada sin señal móvil y cómo controlar los costos si se pierden los registros en papel.

#### Step 4: Pivotal Points

![event-storming-step-4-timelines-pivotal-points.jpg](assets/img/chapter-IV/domain-driven-design/event-storming-step-4-timelines-pivotal-points.jpg)

* Las barras verticales marcan los eventos que cambian la etapa del negocio y dividen la línea de tiempo en seis secciones: registro, organizaciones y suscripciones; configuración de la parcela y la campaña; monitoreo del cultivo y alertas; asesoría agronómica; contabilidad de costos de campo; y calidad y certificación de la cosecha. Por ejemplo, *Subscription Activated* cierra el registro y *Crop Campaign Started* inicia el seguimiento del cultivo. La última sección, comercialización del lote, queda fuera del alcance del MVP.

#### Step 5: Commands

![event-storming-step-5-Commands.jpg](assets/img/chapter-IV/domain-driven-design/event-storming-step-5-Commands.jpg)

* Las notas azules son los comandos, escritos en imperativo, y cada uno está junto al evento que provoca y al actor que lo ejecuta. Por ejemplo, el agricultor ejecuta *Register Field Plot* y se produce *Field Plot Registered*, y el agrónomo ejecuta *Issue Technical Prescription* y se produce *Technical Prescription Issued*. Los actores son el visitante, el usuario registrado, el agricultor, el gerente de la cooperativa, el agrónomo, el calificador de calidad, el catador de café y el programador del sistema, que ejecuta tareas automáticas como *Fetch Satellite Imagery*.

#### Step 6: Policies

![event-storming-step-6-policies.jpg](assets/img/chapter-IV/domain-driven-design/event-storming-step-6-policies.jpg)

* Las notas moradas son las políticas: comandos que el sistema ejecuta solo cuando ocurre un evento, con la forma *Whenever [evento] Then [comando]*. Son once, por ejemplo: cuando un usuario se registra se le asigna el Plan Semilla, cuando se registra la fecha de siembra se programa el monitoreo satelital, cuando se detecta una anomalía de vegetación, estrés hídrico o riesgo de helada se emite una alerta agroclimática, y cuando se inicia una campaña se abre su libro de costos.

#### Step 7: Read Models

![event-storming-step-7-read-models.jpg](assets/img/chapter-IV/domain-driven-design/event-storming-step-7-read-models.jpg)

* Las notas verdes son los modelos de lectura, es decir, la información que el actor revisa antes de ejecutar un comando. Por ejemplo, el agricultor revisa *My Plots and Plan Quota* antes de registrar una parcela, el agrónomo revisa *Phytosanitary Diagnosis Inbox* antes de emitir una receta y el productor consulta el *Breakeven Report* para conocer su precio mínimo de venta. Estos modelos corresponden a las pantallas de la aplicación web.

#### Step 8: External Systems

![event-storming-step-8-external-systems-refactorizado.jpg](assets/img/chapter-IV/domain-driven-design/event-storming-step-8-external-systems.jpg)

* Las notas rosadas son los sistemas externos con los que se comunica la plataforma. Son tres: la API de AgroMonitoring, que entrega las imágenes satelitales de Sentinel-2 y Landsat-8, los índices NDVI y NDWI y el pronóstico del clima; la pasarela de pagos Niubiz, que confirma el pago de las suscripciones; y Twilio, que envía las alertas por SMS y WhatsApp.

#### Step 9: Aggregates

![event-storming-step-9-aggregates.jpg](assets/img/chapter-IV/domain-driven-design/event-storming-step-9-aggregates.jpg)

* Los rectángulos amarillos son los agregados, que agrupan los comandos y eventos que comparten las mismas reglas de negocio. Son 17, entre ellos *FieldPlot*, *CropCampaign*, *CampaignLedger*, *SatelliteObservation*, *PestReport* y *HarvestBatch*. Por ejemplo, *CropCampaign* no permite abrir una segunda campaña en la misma parcela mientras la anterior siga activa, y *CampaignLedger* no permite registrar gastos en una campaña cerrada.

#### Step 10: Bounded Contexts

![Evidencia integral de Design-Level Event Storming](assets/img/chapter-IV/domain-driven-design/event-storming-step-10-bounded-contexts.jpg)

* Los agregados que trabajan con la misma información y el mismo lenguaje se agrupan en seis bounded contexts: *Identity and Access Management*, *Profiles*, *Subscriptions and Payments*, *Field Management*, *Crop Health* y *Harvest Certification*. A estos se suma el contexto *Shared*, que no tiene eventos propios y reúne las clases base que usan todos los demás. Las flechas que cruzan de un contexto a otro son las políticas que los conectan; por ejemplo, cuando se registra la fecha de siembra en *Field Management*, *Crop Health* programa el monitoreo satelital de esa parcela.

* **Enlace interactivo al espacio de trabajo:** [Tablero de Event Storming en Miro](https://miro.com/welcomeonboard/WG5aQ1R0dmR5b0xQWTI5TEZvaXplRmpPTUxmT2pmR1NNVXBVakcxRFI5Yk16dVY3TXpRc0RwbHVKNWFndGJvZDZkZXJrbkN4VFZQdzhHTjV6MWdBNUJtQnhYMVFmcjNLbkxyOWQwZlVuWHVPRUdrWUJzeGVtb1g5cE9UeGFKdjJBd044SHFHaVlWYWk0d3NxeHNmeG9BPT0hdjE=?share_link_id=126689221129)

#### Alineación con Subdominios SaaS y Bounded Contexts

Considerando la estructura de subdominios recomendada para plataformas SaaS de servicios (gestión de identidades, suscripciones, recursos, ejecución de servicios y analítica) y adaptándola al *Ubiquitous Language* de la cadena de valor agroalimentaria, el dominio se estructuró en 6 Bounded Contexts y un contexto compartido (*Shared Kernel*):

**1. Identity and Access Management (IAM) Context (Generic Subdomain)**

* **Responsabilidad:** Registrar a los usuarios, autenticarlos mediante tokens JWT y controlar el acceso a la plataforma.
* **Agregado `User`:**
  * *Commands:* `SignUp`, `SignIn`.
  * *Events:* `UserSignedUp`, `UserSignedIn`.
  * *Read Models:* `PlansCatalog`.
  * *External System:* Brevo Email Service (correo de recuperación de contraseña).

**2. Profiles Context (Supporting Subdomain)**

* **Responsabilidad:** Gestionar los datos de contacto de cada usuario, el registro de las cooperativas con su padrón de socios y la asignación de agrónomos a las parcelas.
* **Agregado `Profile`:**
  * *Commands:* `UpdateProfile`.
  * *Events:* `ProfileUpdated`.
  * *Read Models:* `ProfileAndPreferences`.
* **Agregado `Cooperative`:**
  * *Commands:* `RegisterCooperative`, `AddCooperativeMember`, `InviteAgronomist`.
  * *Events:* `CooperativeRegistered`, `CooperativeMemberAdded`, `AgronomistInvited`.
  * *Read Models:* `MemberDirectory`.
  * *External System:* Brevo Email Service (correo de invitación al agrónomo).
* **Agregado `AgronomistAssignment`:**
  * *Commands:* `AssignAgronomistToPlot`.
  * *Events:* `AgronomistAssignedToPlot`.
  * *Read Models:* `MembersPlotsList`.

**3. Subscriptions and Payments Context (Generic Subdomain)**

* **Responsabilidad:** Controlar los planes de suscripción (Semilla, Cooperativa Pro y Asesor Técnico), el cobro mediante la pasarela de pagos y la cuota de parcelas que permite cada plan.
* **Agregado `Subscription`:**
  * *Commands:* `AssignSeedPlan`, `SelectSubscriptionPlan`, `SubmitPayment`, `ActivateSubscription`, `CancelSubscription`.
  * *Events:* `SeedPlanAssigned`, `SubscriptionPlanSelected`, `PaymentConfirmed`, `SubscriptionActivated`, `SubscriptionCancelled`.
  * *Read Models:* `PlansCatalog`, `BillingSummary`.
  * *External System:* Niubiz Payment Gateway.

**4. Field Management Context (Core Subdomain)**

* **Responsabilidad:** Registrar las parcelas con su polígono GPS, gestionar las campañas agrícolas y llevar el libro de costos de cada campaña (insumos, jornales y fletes) para calcular el punto de equilibrio. Los gastos también se pueden registrar sin conexión y se sincronizan después.
* **Agregado `FieldPlot`:**
  * *Commands:* `RegisterFieldPlot`, `DelineatePlotBoundary`, `LinkPlotPolygon`, `RecordSoilBaseline`.
  * *Events:* `FieldPlotRegistered`, `PlotBoundaryDelineated`, `PlotAreaCalculated`, `PlotPolygonLinked`, `SoilBaselineRecorded`.
  * *Read Models:* `MyPlotsAndPlanQuota`, `SatelliteMapAndCadastreViewer`.
  * *External System:* AgroMonitoring API (registro del polígono).
* **Agregado `CropCampaign`:**
  * *Commands:* `StartCropCampaign`, `SelectCropType`, `SpecifySeedVariety`, `RecordSowingDate`, `CloseCropCampaign`.
  * *Events:* `CropCampaignStarted`, `CropTypeSelected`, `SeedVarietySpecified`, `SowingDateRecorded`, `CropCampaignClosed`.
  * *Read Models:* `SeedVarietyCatalog`, `CampaignSummary`.
* **Agregado `CampaignLedger`:**
  * *Commands:* `OpenCampaignLedger`, `RecordInputExpense`, `RecordDailyLaborExpense`, `RecordFieldFreightExpense`, `SetExpectedYield`, `RecalculateBreakevenPrice`, `RecordActualYield`, `ExportCampaignCostReport`.
  * *Events:* `CampaignLedgerOpened`, `InputExpenseRecorded`, `DailyLaborExpenseRecorded`, `FieldFreightExpenseRecorded`, `ExpectedYieldSet`, `TotalInvestmentCalculated`, `BreakevenPriceCalculated`, `ActualYieldRecorded`, `CampaignCostReportExported`.
  * *Read Models:* `ExpenseHistory`, `BreakevenReport`, `CostPerHectareReport`.

**5. Crop Health Context (Core Subdomain)**

* **Responsabilidad:** Monitorear la salud del cultivo con imágenes satelitales (NDVI y NDWI) y el pronóstico del clima, emitir alertas ante anomalías, estrés hídrico o heladas, y gestionar la asesoría del agrónomo: reportes de plagas, visitas de campo y recetas técnicas.
* **Agregado `SatelliteObservation`:**
  * *Commands:* `ScheduleSatelliteMonitoring`, `FetchSatelliteImagery`, `RecordVegetationIndexes`.
  * *Events:* `SatelliteMonitoringScheduled`, `SatelliteImageryIngested`, `CloudyImageryDiscarded`, `NDVIIndexComputed`, `NDWIIndexComputed`, `VegetationAnomalyDetected`, `WaterStressDetected`.
  * *Read Models:* `LeafHealthDashboard`.
* **Agregado `ClimateForecast`:**
  * *Commands:* `FetchClimateForecast`.
  * *Events:* `ClimateForecastUpdated`, `FrostRiskDetected`.
* **Agregado `AgroclimaticAlert`:**
  * *Commands:* `RaiseAgroclimaticAlert`, `NotifyFarmerAndAgronomist`, `CompleteActionStep`, `CloseAlert`.
  * *Events:* `AgroclimaticAlertRaised`, `AlertNotificationSent`, `ActionStepCompleted`, `AlertMitigated`.
  * *Read Models:* `AlertDetailAndActionPlan`.
* **Agregado `RegionalBulletin`:**
  * *Commands:* `IssueRegionalBulletin`.
  * *Events:* `RegionalBulletinIssued`.
  * *Read Models:* `MultiPlotDashboardByUrgency`.
* **Agregado `PestReport`:**
  * *Commands:* `UploadPestEvidencePhoto`, `NotifyAssignedAgronomist`, `RecordDamageAssessment`.
  * *Events:* `PestEvidencePhotoUploaded`, `AgronomistNotified`, `DamageAssessmentRecorded`.
  * *Read Models:* `AdvisorConsultation`, `PhytosanitaryDiagnosisInbox`.
* **Agregado `FieldInspection`:**
  * *Commands:* `ScheduleFieldInspection`, `CompleteFieldInspection`.
  * *Events:* `FieldInspectionScheduled`, `FieldInspectionCompleted`.
  * *Read Models:* `VisitSchedule`.
* **Agregado `TechnicalPrescription`:**
  * *Commands:* `IssueTechnicalPrescription`, `ConfirmTreatmentApplication`, `ReportFoliageRecovery`, `EvaluateTreatmentEffectiveness`.
  * *Events:* `TechnicalPrescriptionIssued`, `TreatmentApplicationConfirmed`, `FoliageRecoveryReported`, `TreatmentEffectivenessEvaluated`.
  * *Read Models:* `MultispectralIndexDashboard`, `ActivePrescriptions`.
* *External Systems:* AgroMonitoring API (imágenes, índices y clima), Twilio SMS / WhatsApp Gateway.

**6. Harvest Certification Context (Core Subdomain)**

* **Responsabilidad:** Registrar los lotes de cosecha que llegan al acopio, calificar su calidad (calibres de papa según MIDAGRI y catación de café según SCA) y emitir certificados digitales con código QR que cualquier persona puede verificar.
* **Agregado `HarvestBatch`:**
  * *Commands:* `RegisterHarvestBatch`, `WeighDeliveredBatch`, `ExtractRepresentativeSample`, `GradePotatoCalibers`, `PerformCoffeeCupping`, `AssignQualityScore`.
  * *Events:* `HarvestBatchRegistered`, `DeliveredBatchWeighed`, `RepresentativeSampleExtracted`, `PotatoCalibersGraded`, `CoffeeCuppingCompleted`, `QualityScoreAssigned`.
  * *Read Models:* `MemberDirectory`, `HarvestGradingSheet`.
* **Agregado `QualityCertificate`:**
  * *Commands:* `IssueQualityCertificate`, `VerifyCertificate`.
  * *Events:* `QualityCertificateIssued`, `TraceabilityQRCodeCreated`, `CertificateVerified`.
  * *Read Models:* `CertificateAndQRCodePreview`, `PublicTraceabilityView`.

**7. Shared Context (Shared Kernel)**

* **Responsabilidad:** Reunir los elementos comunes que reutilizan todos los bounded contexts. No tiene comandos ni eventos de dominio propios.
* **Contenido:** clases base `AuditableAbstractAggregateRoot` y `AuditableModel`, los value objects `EmailAddress` y `Money`, la estrategia de nombres *snake_case* para la base de datos, el manejo global de excepciones, la configuración de OpenAPI, los mensajes i18n y el adaptador común de notificaciones.

#### Políticas de Automatización Reactivas (Policies)

La orquestación entre los contextos delimitados se rige por políticas eventuales bajo el estándar *Whenever [Domain Event] Then [Command]*:

* **P1:** `Whenever UserSignedUp Then AssignSeedPlan` (IAM → Subscriptions and Payments)
* **P2:** `Whenever PaymentConfirmed Then ActivateSubscription` (Subscriptions and Payments)
* **P3:** `Whenever PlotBoundaryDelineated Then LinkPlotPolygon` (Field Management)
* **P4:** `Whenever SowingDateRecorded Then ScheduleSatelliteMonitoring` (Field Management → Crop Health)
* **P5:** `Whenever VegetationAnomalyDetected, WaterStressDetected or FrostRiskDetected Then RaiseAgroclimaticAlert` (Crop Health)
* **P6:** `Whenever AgroclimaticAlertRaised Then NotifyFarmerAndAgronomist` (Crop Health)
* **P7:** `Whenever PestEvidencePhotoUploaded Then NotifyAssignedAgronomist` (Crop Health)
* **P8:** `Whenever CropCampaignStarted Then OpenCampaignLedger` (Field Management)
* **P9:** `Whenever InputExpenseRecorded, DailyLaborExpenseRecorded, FieldFreightExpenseRecorded or ExpectedYieldSet Then RecalculateBreakevenPrice` (Field Management)
* **P10:** `Whenever DeliveredBatchWeighed Then RecordActualYield` (Harvest Certification → Field Management)
* **P11:** `Whenever PotatoCalibersGraded or CoffeeCuppingCompleted Then AssignQualityScore` (Harvest Certification)

### 4.6.2. Software Architecture Context Diagram

En este apartado se presenta el Diagrama de Contexto del Sistema, correspondiente al nivel 1 del modelo C4. Este diagrama delimita el alcance de SumaqAgro y representa sus relaciones con los perfiles de usuario y los sistemas externos previstos para su operación.

SumaqAgro se ubica como el sistema central del ecosistema y concentra las funcionalidades de monitoreo agrícola, registro de costos operativos y gestión de la trazabilidad y certificación de calidad de los lotes de café de especialidad y papa andina.

Siguiendo el enfoque Diagram-as-Code, el modelo se define mediante Structurizr DSL. Esta vista presenta las responsabilidades generales y las interacciones del sistema. La aplicación web con Vue 3 y los servicios de backend con .NET y C# se detallarán en el diagrama de contenedores, correspondiente al nivel 2 del modelo C4.

**Herramienta utilizada:** Structurizr (*Diagrams as Code*, mediante Structurizr DSL).

![C4-SystemContext-diagram.png](assets/img/chapter-IV/c4/C4-SystemContext-diagram.png)

#### Explicación del Diagrama de Contexto

El diagrama sitúa en el centro a SumaqAgro Platform, una plataforma web destinada a productores de papa andina y café de especialidad, cooperativas y profesionales agrónomos. Integra la gestión de parcelas, campañas agrícolas, costos de producción, monitoreo del cultivo, suscripciones y certificación de cosechas. Su monitoreo utiliza información satelital y meteorológica externa, sin requerir sensores propios instalados en campo.

##### 1. Actores y Usuarios del Dominio
* **Agricultural Producer (Productor Agrícola):** registra y delimita parcelas, registra análisis de suelo e inicia campañas agrícolas. Controla gastos de insumos, jornales y fletes, consulta la inversión y el precio de equilibrio, revisa observaciones del cultivo y reporta plagas. Accede a las capacidades correspondientes al plan Semilla.
* **Cooperative Manager (Directivo de Cooperativa):** registra y administra la cooperativa, mantiene su padrón de socios e invita agrónomos al equipo técnico. Asigna profesionales a las parcelas y gestiona lotes de cosecha mediante pesaje, muestreo y evaluación de calidad. Emite y revoca certificados, y dispone del plan Cooperativa Pro.
* **Technical Field Advisor (Asesor Técnico de Campo):** Consulta las parcelas y los casos a su cargo, atiende reportes de plagas, programa y completa inspecciones y emite recetas técnicas. También publica boletines regionales. Su plan es Asesor Técnico.
* **Visitor (Visitante):** Verifica públicamente un certificado sin iniciar sesión. La consulta utiliza el número del certificado y su hash de verificación, que pueden recibirse mediante el enlace de un código QR. La Landing Page queda fuera del alcance de los dos repositorios analizados.

##### 2. Sistemas Externos e Integraciones

* **AgroMonitoring API:** Servicio satelital y meteorológico que guarda el polígono de cada parcela y devuelve, mediante JSON sobre HTTPS, las imágenes con los índices NDVI y NDWI y el pronóstico del clima de 5 días. Con esta información el sistema detecta anomalías del cultivo y emite alertas de helada y de estrés hídrico sin sensores en campo.
* **Mercado Pago:** Plataforma de pagos que cobra los planes de suscripción mediante *Checkout Pro*. El sistema crea la preferencia de pago, el usuario paga en Mercado Pago y este confirma cada pago mediante un *webhook*. Antes de activar el plan, el sistema vuelve a consultar el pago en Mercado Pago y verifica el titular, el monto y la moneda.
* **Brevo:** Servicio de correo transaccional que el sistema usa, mediante su API HTTPS, para enviar el enlace de recuperación de contraseña, la invitación que recibe un agrónomo cuando una cooperativa lo agrega a su equipo técnico y las alertas agroclimáticas graves.
* **Esri ArcGIS Online:** proporciona las imágenes del mapa base satelital y las etiquetas geográficas. Estas capas ayudan a localizar y delimitar parcelas; cumplen una función diferente de las estadísticas agrícolas obtenidas desde AgroMonitoring. 
* **OpenStreetMap:**proporciona el mapa base de calles utilizado como alternativa de visualización para ubicar parcelas y reconocer su entorno.

### 4.6.3. Software Architecture Container Diagrams

En esta sección se presenta y describe el Diagrama de Contenedores (Nivel 2 del modelo C4) de la plataforma SumaqAgro, el cual profundiza en la frontera del sistema para exponer su arquitectura técnica distribuida. Este diagrama muestra las unidades de despliegue y ejecución independientes que componen la solución, la distribución de responsabilidades entre ellas, las principales decisiones tecnológicas adoptadas y los protocolos empleados para la comunicación interna y con sistemas externos. El modelado se define mediante la especificación DSL de la herramienta Structurizr.

**Herramienta utilizada:** Structurizr (*Diagrams as Code*, mediante Structurizr DSL).

![C4-Containers-diagram.png](assets/img/chapter-IV/c4/C4-Containers-diagram.png)

#### Asignación de Responsabilidades y Decisiones Tecnológicas

Dentro del alcance de los repositorios analizados, el sistema está conformado por cuatro contenedores:

* **Landing Page:** Sitio web estático desarrollado con HTML5, CSS3 y JavaScript, publicado en Cloudflare Pages. Presenta la propuesta de valor, los planes *Semilla*, *Cooperativa Pro* y *Asesor Técnico* y el video *About the Product*. Sus botones de llamada a la acción llevan a cada segmento a su vista en la Web Application. No se comunica con los RESTful Web Services.
* **Static Content:** aloja y sirve los archivos compilados de la Web Application: HTML, CSS, JavaScript, imágenes y otros recursos generados por Vite en la carpeta dist. El frontend incluye configuraciones alternativas para Firebase Hosting y para Nginx mediante Docker. Estos recursos permiten cargar tanto las vistas privadas como la vista pública de verificación de certificados.
* **Web Application:** *Single Page Application* desarrollada con Vue 3, JavaScript y PrimeVue 4, disponible en español e inglés mediante Vue I18n. Utiliza Pinia para gestionar el estado, Vue Router para la navegación y Axios para consumir la API. Incorpora Leaflet para mapas y Chart.js para gráficos. Se organiza por contextos de negocio y almacena localmente los gastos pendientes registrados sin conexión.
* **RESTful Web Services:** aplicación desarrollada con C# 14 y ASP.NET Core 10, que implementa los seis contextos de negocio: IAM, Profiles, Subscriptions, Farming, Crop y Certification, además del Shared Kernel. Se organiza en las capas Interfaces, Application, Domain e Infrastructure. Gestiona autenticación mediante JWT, autorización, reglas de negocio y persistencia mediante Entity Framework Core. Utiliza Cortex.Mediator para eventos de dominio, devuelve errores estructurados con Problem Details y ofrece documentación OpenAPI con Scalar en Development. Incluye un Dockerfile para su ejecución en contenedor.
* **Database:** base de datos relacional MySQL que almacena la información de los seis contextos. La aplicación utiliza un AppDbContext compartido, configuraciones de persistencia por contexto y migraciones de Entity Framework Core. Los módulos organizan el acceso mediante sus repositorios; no son seis bases de datos independientes.

#### Protocolos de Interoperabilidad y Comunicación

* **Acceso de Usuarios:** productores, directores y agrónomos utilizan la Web Application desde el navegador. El visitante puede acceder a la verificación pública de certificados sin iniciar sesión. El navegador descarga los archivos desde el alojamiento estático.
* **Web Application a RESTful Web Services:** comunicación mediante JSON sobre HTTPS en un despliegue con TLS. Axios incorpora el token Bearer JWT en las solicitudes protegidas. Las operaciones públicas, como el registro, el inicio de sesión y la verificación de certificados, no requieren una sesión autenticada.
* **Entrega y encaminamiento de solicitudes:** en desarrollo, Vite puede reenviar /api hacia el backend. La alternativa Docker utiliza Nginx para servir la aplicación y actuar como proxy de la API. La configuración actual de Firebase Hosting sirve la SPA, pero no incluye ese proxy.
* **RESTful Web Services a Database:** acceso mediante Entity Framework Core y su proveedor MySQL, utilizando el protocolo de MySQL. Las migraciones mantienen la estructura de persistencia.
* **RESTful Web Services a servicios externos:** comunicación mediante JSON sobre HTTPS con AgroMonitoring, Mercado Pago y Brevo. Mercado Pago también envía notificaciones al webhook del backend, que consulta el pago al proveedor antes de aplicar la confirmación.
* **Web Application a proveedores cartográficos:** el navegador solicita directamente por HTTPS las imágenes y etiquetas de Esri ArcGIS Online y las teselas del mapa de calles de OpenStreetMap.

### 4.6.4. Software Architecture Components Diagrams

En esta sección se presentan y explican los Diagramas de Componentes (Nivel 3 del modelo C4) correspondientes a cada uno de los contenedores de software ejecutables que integran la plataforma **SumaqAgro**: la **Landing Page**, la **Web Application (Single Page Application en Vue 3)** y el **RESTful API Backend (Spring Boot 3.x)**. A través de estos diagramas se detalla la descomposición estructural interna de cada unidad de despliegue, identificando la naturaleza de sus componentes, sus responsabilidades de negocio asignadas, los detalles de implementación tecnológica y sus flujos de interacción internos y externos. El modelado fue desarrollado en **Structurizr** siguiendo la especificación formal de Structurizr DSL.

**Herramienta utilizada:** Structurizr (*Diagrams as Code*, mediante Structurizr DSL).

#### 4.6.4.1. Landing Page Container Components Diagram

El diagrama de componentes del contenedor Landing Page descompone la estructura del sitio web público de SumaqAgro, desarrollado con Vue 3, TypeScript, HTML5 y CSS3. Su arquitectura liviana está orientada a maximizar la velocidad de carga y facilitar la conversión de visitantes en dispositivos móviles bajo redes rurales 3G/4G.

![c4-landingComponents-diagram.png](assets/img/chapter-IV/c4/c4-landingComponents-diagram.png)

##### Desglose de Componentes de la Landing Page:

* **`Navigation & Hero Component`:** barra de navegación responsiva, selector de idioma y presentación principal con paisaje andino animado. Permite acceder al catálogo, ver la demostración y abrir el inicio de sesión de la aplicación Vue.
* **`Pricing & Plans Catalog Component`:** comparación de los planes Semilla, Cooperativa Pro y Asesor Técnico. Incluye precios mensuales y anuales, recomendación según el perfil y generación de una consulta por correo con el plan seleccionado.
* **`Demostration and trust component`:**  videos del producto y del equipo, objetivos de impacto, testimonios, misión, visión, integrantes y preguntas frecuentes. Los reproductores de YouTube se cargan cuando el visitante pulsa reproducir.
* **`Footer and legal Component`:** enlaces de navegación, contacto, redes e inicio de sesión. Presenta las políticas de privacidad, términos de servicio y cookies mediante un diálogo, con alternativa de apertura como página completa.

#### 4.6.4.2. Web Application Container Components Diagram (Vue 3 **SPA**)

El contenedor de la aplicación cliente SPA, implementado con Vue 3, TypeScript y PrimeVue, descompone sus módulos para brindar una experiencia de usuario interactiva y garantizar la persistencia local de datos en campo mediante capacidades desconectadas (offline-first).

![C4-components-webapp-diagra.png](assets/img/chapter-IV/c4/C4-components-webapp-diagra.png)

##### Desglose de Componentes de la Web Application:

* **`IAM Component`** (`src/app/iam`): Registro, inicio de sesión y recuperación de contraseña. Contiene el guard que protege las rutas privadas según la sesión y el rol, y el interceptor que agrega el token JWT a cada petición.
* **`Profiles Component`** (`src/app/profiles`): Configuración de la cuenta, registro de la cooperativa, padrón de socios, equipo técnico de agrónomos y asignación de un agrónomo a cada parcela.
* **`Subscriptions and Payments Component`** (`src/app/subscriptions`): Catálogo de planes, pago con Mercado Pago, resultado del pago e historial de cobros.
* **`Field Management Component`** (`src/app/farming`): Registro de parcelas con el mapa para delimitar el polígono (Leaflet), campañas agrícolas y libro de costos con gráficos (Chart.js), incluida la cola de gastos registrados sin conexión.
* **`Crop Health Component`** (`src/app/crop`): Mapa con los índices NDVI y NDWI (Leaflet), pronóstico del clima, alertas agroclimáticas, reportes de plagas, inspecciones y recetas técnicas.
* **`Harvest Certification Component`** (`src/app/certification`): Lotes de cosecha, calificación de calibres de papa y catación de café, certificados de calidad y la vista pública de verificación por código QR.
* **`Shared Component`** (`src/app/shared`): *Layout* con el menú según el rol, selector de idioma, clases base para llamar a la API y manejo de errores.

#### Relaciones entre Componentes

* **Usuarios:** el productor usa Field Management, Crop Health y Subscriptions and Payments; el directivo usa Profiles, Harvest Certification y Subscriptions and Payments; el agrónomo usa Crop Health y Subscriptions and Payments; y el visitante se registra en IAM o verifica un certificado en Harvest Certification.
* **IAM:** los demás componentes revisan la sesión y el rol del usuario con el *guard* de IAM antes de abrir sus rutas, y Shared lee el rol desde IAM para mostrar el menú que le corresponde.
* **Lecturas entre contextos:** Crop Health y Profiles leen las parcelas desde el store de Field Management; Harvest Certification lee la cooperativa y sus socios desde Profiles; y Field Management lee el cupo de parcelas del plan desde Subscriptions and Payments.
* **RESTful Web Services:** cada componente llama solo al componente de su mismo bounded context en el backend, con JSON sobre HTTPS. Subscriptions and Payments, además, lleva al usuario a pagar a Mercado Pago.


#### 4.6.4.3. RESTful API Backend Container Components Diagram (Vue SPA)

El contenedor transaccional de backend, desarrollado en C# con ASP.NET Core sobre .NET, implementa una arquitectura en capas desacopladas orientada al dominio (Layered Architecture / DDD). Centraliza las reglas de negocio de los 7 Bounded Contexts y sus respectivos agregados, exponiendo servicios REST para la aplicación cliente desarrollada con Vue 3.

![c4-backend-diagram.png](assets/img/chapter-IV/c4/c4-backend-diagram.png)

##### Desglose de Componentes del Backend:

* **`IAM Component`** (`iam`): Registro, inicio de sesión con JWT, roles y recuperación de contraseña. Cifra las contraseñas con BCrypt.
* **`Profiles Component`** (`profiles`): Perfiles, cooperativas, padrón de socios, invitaciones a agrónomos y asignación de agrónomos a las parcelas.
* **`Subscriptions and Payments Component`** (`subscriptions`): Planes, suscripciones, pagos con Mercado Pago y cupos de cada plan.
* **`Field Management Component`** (`farming`): Parcelas y sus polígonos, campañas agrícolas, libro de costos y precio de equilibrio.
* **`Crop Health Component`** (`crop`): Observaciones satelitales, pronóstico del clima, alertas agroclimáticas, reportes de plagas, inspecciones de campo y recetas técnicas.
* **`Harvest Certification Component`** (`certification`): Lotes de cosecha, calificación de calibres de papa y catación de café, certificados de calidad con código QR y su verificación pública.
* **`Shared Kernel Component`** (`shared`): Clase base de los agregados, `Result` y `ApplicationError`, *Problem Details* (RFC 9457), publicador de *domain events*, puerto de envío de correos, i18n y configuración de OpenAPI.

##### Relaciones entre Componentes:

* **Consultas mediante ACL (facades):** los bounded contexts no leen las tablas de otros; se consultan mediante la fachada `*ContextFacade` que cada uno publica en `interfaces/acl`, y cada consumidor la envuelve en su propio servicio `External*Service`.
  * IAM crea el perfil y acepta las invitaciones del agrónomo en Profiles al registrarse un usuario.
  * Profiles busca cuentas por correo y revisa sus roles en IAM, lee el dueño de cada parcela en Field Management y revisa los cupos de socios y de asesorías en Subscriptions and Payments.
  * Field Management revisa el cupo de parcelas en Subscriptions and Payments y la pertenencia del productor a la cooperativa en Profiles.
  * Crop Health lee los polígonos, regiones y dueños de las parcelas en Field Management, y el correo de los productores a alertar en IAM.
  * Harvest Certification valida la cooperativa y sus socios en Profiles, y lee la parcela de origen de cada lote en Field Management.

* **Domain events:** cada bounded context reacciona a sus propios eventos con *event handlers* (por ejemplo, `CropCampaignStartedEvent` abre el libro de costos y `AgroclimaticAlertIssuedEvent` envía la alerta por correo), como se detalla en la implementación de las políticas de la sección 4.6.1.

¿* **Sistemas externos:**
  * Subscriptions and Payments crea el pago en Mercado Pago y recibe su confirmación por *webhook*.
  * Field Management registra los polígonos de las parcelas en AgroMonitoring, y Crop Health obtiene de AgroMonitoring las imágenes, los índices y el pronóstico del clima.
  * El Shared Kernel envía los correos de IAM, Profiles y Crop Health mediante la API de Brevo.
* **Shared Kernel y base de datos:** todos los componentes usan las clases base del Shared Kernel, y leen y escriben en MySQL mediante JDBC.


## 4.7. Software Object-Oriented Design

En esta sección se presenta el diseño orientado a objetos de SumaqAgro a nivel de clases. Los diagramas toman como base los 6 bounded contexts y el Shared Kernel definidos en el Design-Level EventStorming, y los llevan al código de los dos productos de software que los implementan: la **Web Application** en Vue 3 y la **RESTful API** en Spring Boot.

Estos diagramas corresponden al nivel de código (nivel 4) del modelo C4. Cada uno amplía un componente del diagrama de componentes de la sección 4.6.4: hay un diagrama por bounded context, más el de Shared, para cada contenedor.

Las principales características que se consideran en los diagramas son:

* **Organización por bounded context:** cada contexto tiene su propio diagrama y sus clases se agrupan en paquetes que siguen la estructura de carpetas del proyecto. El componente aparece dentro de un marco con su paquete (por ejemplo, `com.sumaqagro.platform.fieldmanagement` en la API y `src/app/field-management` en la Web Application). Las clases que vienen de otro componente, como Shared o IAM, se dibujan fuera de ese marco.
* **Capas de DDD:** en la RESTful API se separan las capas `domain` (agregados, entidades, value objects, commands y events), `application` (servicios de commands y queries, event handlers y servicios de ACL), `infrastructure` (repositorios JPA y assemblers hacia sistemas externos) e `interfaces` (controllers REST, assemblers de recursos y facades de ACL). En la Web Application se separan `domain/model`, `application` (store), `infrastructure` (API, endpoints, assemblers, requests y responses) y `presentation` (vistas y componentes).
* **Principios SOLID:** cada servicio se define como interfaz y se implementa en una clase aparte, los controllers dependen de interfaces y no de implementaciones, y cada clase tiene una sola responsabilidad (por ejemplo, un assembler solo transforma datos).
* **Comunicación entre contextos:** los contextos no se llaman directamente. Lo hacen mediante domain events, que activan las políticas P1 a P11 del EventStorming, o mediante facades de ACL.
* **Notación:** los miembros indican su alcance (`-` privado, `+` público y `#` protegido), su tipo de dato y el tipo de retorno de los métodos. Las asociaciones entre clases del dominio muestran su nombre, su dirección y su multiplicidad. Las dependencias (`..>`), herencias e implementaciones muestran su dirección.

**Herramienta utilizada:** PlantUML (*Diagrams as Code*).

### 4.7.1. Class Diagrams

A continuación se presentan los diagramas de clases de cada bounded context, primero para la Web Application y luego para la RESTful API. En la Web Application los nombres de archivo siguen la convención *kebab-case* de Vue 3 (por ejemplo, `field-plot.entity.ts` o `field-management.store.ts`), y se muestran junto a cada clase. Cada contexto de la Web Application, salvo IAM, tiene su archivo de rutas (`*.routes.ts`), que usa `IamGuard` para revisar la sesión y el rol antes de abrir sus vistas.

#### 4.7.1.1. Shared Kernel

El Shared Kernel reúne las clases comunes que reutilizan todos los bounded contexts. No tiene commands ni events propios.

##### Web Application (Vue 3)

![web-01-domain.png](assets/img/chapter-IV/class-diagrams/00-shared/web-01-domain.png)
![web-02-domain.png](assets/img/chapter-IV/class-diagrams/00-shared/web-02-domain.png)
![web-03-domain.png](assets/img/chapter-IV/class-diagrams/00-shared/web-03-domain.png)

* **`domain/model`:**
  * `Money`: value object inmutable con monto y moneda; permite sumar importes de la misma moneda, multiplicar y dar formato a los montos.

* **`infrastructure`:**
  * `BaseEndpoint`: clase con las operaciones HTTP comunes `getAll`, `getAllBy`, `getById`, `create`, `update` y `delete`. Utiliza el cliente Axios proporcionado por `BaseApi`.
  * `BaseApi`: clase base de las fachadas de API de cada contexto, como `IamApi` y `FarmingApi`. Configura la URL base e instala el interceptor de IAM.
  * `base-assembler.js`: contiene funciones para extraer recursos de las respuestas y convertir fechas. Los assemblers de cada contexto realizan la transformación entre recursos y entidades.
  * `apiError`: transforma errores HTTP y respuestas *Problem Details* en información que pueden mostrar las vistas.
  * `FileDownloader`: descarga archivos mediante un objeto con las propiedades `fileName` y `content`.
  * `PendingContractError` y `pendingContract`: permiten identificar y comunicar operaciones pendientes de integración.

* **`presentation`:** `Layout` —estructura general—, `Toolbar`, `LeftSidebar`, `PageHeader`, `MessageCard`, `LanguageSwitcher` —cambio entre español e inglés— y las vistas `PageNotFound` y `Forbidden`. `navigation-config.js` define el menú de cada rol. El diagrama también muestra `LayoutStore`, ubicado en `application`, que mantiene el estado del menú lateral y de la conexión. `App` es el componente raíz.

**Relaciones principales:**

* `BaseEndpoint` --> `BaseApi`: recibe el cliente HTTP configurado para realizar las solicitudes.
* `BaseApi` --> `installIamInterceptor`: instala el interceptor de IAM para gestionar la autenticación de las solicitudes.
* `Layout` --> `Toolbar`, `LeftSidebar` y `LayoutStore`: contiene la barra superior y el menú lateral, y consulta el estado del store.
* `LeftSidebar` --> `IamStore` y `navigation-config.js`: obtiene el rol del usuario y construye el menú correspondiente.
* `Toolbar` --> `CropStore` y `AuthenticationSection`: permite buscar parcelas y contiene la sección del usuario. `AuthenticationSection` consulta la sesión en `IamStore`.
* `App` --> `Layout`: muestra el layout de las páginas privadas mediante Vue Router.

##### RESTful API (ASP.NET Core)

![api-04-interfaces.png](assets/img/chapter-IV/class-diagrams/00-shared/api-04-interfaces.png)
![api-03-intrastructure.png](assets/img/chapter-IV/class-diagrams/00-shared/api-03-intrastructure.png)
![api-02-application.png](assets/img/chapter-IV/class-diagrams/00-shared/api-02-application.png)
![api-01-domain.png](assets/img/chapter-IV/class-diagrams/00-shared/api-01-domain.png)

* **`Domain`:**
  * `AggregateRoot` e `IAggregateRoot`: permiten registrar eventos mediante `AddDomainEvent`, consultarlos con `DomainEvents` y limpiarlos con `ClearDomainEvents`.
  * `IEvent`: contrato de los eventos de dominio.
  * `Error` y `EErrorType`: describen los errores mediante código, mensaje y clasificación.
  * `IAuditableEntity`: define las propiedades `CreatedAt` y `UpdatedAt`.
  * `IBaseRepository<TEntity>` e `IUnitOfWork`: contratos compartidos para las operaciones de persistencia y la confirmación de cambios.

* **`Application`:**
  * `Result<T>` y `Result`: representan operaciones exitosas o fallidas y permiten consultar el valor o el error correspondiente.
  * `IEmailSender`: puerto para enviar correos.
  * `IAfterCommitActions`: contrato para encolar, ejecutar o descartar acciones diferidas.
  * `IEventHandler<TEvent>`: contrato para los manejadores de eventos integrados con Cortex.Mediator.

* **`Infrastructure`:**
  * `AppDbContext`, `BaseRepository<TEntity>` y `UnitOfWork`: implementan el acceso a MySQL y la persistencia mediante Entity Framework Core.
  * `AuditableEntityInterceptor`: actualiza las fechas de las entidades que implementan `IAuditableEntity`.
  * `DispatchDomainEventsInterceptor`: publica los eventos de los agregados mediante Cortex.Mediator durante `SavingChanges`, antes de la escritura en la base de datos, y limpia su colección.
  * `AfterCommitActions`: implementa la cola de acciones diferidas.
  * `BrevoEmailSender` y `DisabledEmailSender`: implementaciones de `IEmailSender`; la segunda se utiliza cuando las notificaciones están deshabilitadas.
  * `EmailNotificationSettings` y `BrevoSettings`: contienen la configuración del servicio de correo.
  * `GlobalExceptionHandler`: gestiona excepciones no controladas mediante respuestas Problem Details.
  * `BearerSecuritySchemeTransformer` y `BearerOperationTransformer`: documentan la autenticación JWT en OpenAPI.

* **`Interfaces`:** `ResultController`, que proporciona operaciones para construir respuestas; `ProblemDetailsFactory`, que genera errores conforme a RFC 9457; y `MessageResource`, utilizado para respuestas con un mensaje.

**Relaciones principales:**

* `BrevoEmailSender` y `DisabledEmailSender` ..|> `IEmailSender`: los contextos dependen del puerto de correo.
* `Result<T>` --> `Error`: conserva la información del fallo mediante `DomainError`.
* `ResultController` --> `Result<T>` y `ProblemDetailsFactory`: construye respuestas exitosas o respuestas de error.
* `BaseRepository<TEntity>` y `UnitOfWork` --> `AppDbContext`: realizan las operaciones de persistencia y guardan los cambios.
* `DispatchDomainEventsInterceptor` --> `IAggregateRoot`: obtiene los eventos de los agregados, los limpia y los publica mediante Cortex.Mediator.

#### 4.7.1.2. Identity and Access Management (IAM) Context

Este contexto registra a los usuarios, los autentica con JWT, maneja sus roles y la recuperación de contraseña.

#####  Web Application (Vue 3)

![web-01-domain.png](assets/img/chapter-IV/class-diagrams/01-iam/web-01-domain.png)
![web-02-application.png](assets/img/chapter-IV/class-diagrams/01-iam/web-02-application.png)
![web-03-infrastructure.png](assets/img/chapter-IV/class-diagrams/01-iam/web-03-infrastructure.png)
![web-04-presentatio.png](assets/img/chapter-IV/class-diagrams/01-iam/web-04-presentatio.png)

* **`domain.model`:** `User` representa un descriptor del usuario con identificador, nombre visible, segmento y ruta inicial. `AuthenticatedUser` representa la sesión autenticada y contiene el correo, nombre, roles y token JWT. Ambas entidades exponen `hasRole(...roles)`. `UserRole` define los valores `FARMER`, `COOPERATIVE_DIRECTOR` y `AGRONOMIST` mediante un objeto JavaScript inmutable.
* **`infrastructure`:** `IamApi` realiza las solicitudes de registro, inicio de sesión y recuperación de contraseña. Utiliza `AuthenticationAssembler` para construir los datos enviados y convertir la respuesta de autenticación en `AuthenticatedUser`. `authenticationGuard` protege las rutas y `canOpenWorkspace` verifica el acceso según el rol. `iam.interceptor.js` incorpora el JWT en las solicitudes protegidas e invalida la sesión ante un 401 correspondiente a la sesión vigente. `session-storage.js` permite guardar, restaurar y eliminar la sesión en `sessionStorage`, comprobando su expiración.
* **`application`:** `IamStore`, implementado con Pinia, mantiene `currentUser` y expone las propiedades calculadas `currentUserId`, `currentRole` e `isSignedIn`. Proporciona `signUp`, `signIn`, `signOut`, `hasRole`, `requestPasswordReset`, `resetPassword` y `checkExpiration`. La función `authenticationErrorKey` selecciona el mensaje de error según la operación y la respuesta HTTP.
* **`presentation`:** `AuthForm` implementa registro, inicio de sesión, solicitud de recuperación y restablecimiento mediante los modos `signUp`, `signIn`, `forgot` y `reset`. Mantiene localmente los campos, el estado de carga, los errores y la confirmación de la operación. Utiliza `AuthLayout`, que incluye el selector de idioma. `AuthenticationSection` muestra el usuario y sus opciones de cuenta. `iam-routes.js` asigna cada ruta al modo correspondiente de `AuthForm`.

**Relaciones principales:**

* `IamApi` --|> `BaseApi` y --> `AuthenticationAssembler`: utiliza el cliente HTTP compartido y transforma los datos de autenticación.
* `AuthenticationAssembler` --> `AuthenticatedUser`: construye el usuario autenticado a partir de la respuesta de inicio de sesión.
* `IamStore` --> `IamApi` y `AuthenticatedUser`: llama a la API y mantiene el usuario de la sesión.
* `IamStore` --> `session-storage.js` e `iam.interceptor.js`: conserva la sesión y configura las funciones que permiten consultarla o invalidarla.
* `AuthForm` --> `IamStore` y `AuthLayout`: envía las operaciones del formulario y utiliza la estructura visual de autenticación.
* `authenticationGuard` --> `IamStore` y `canOpenWorkspace`: comprueba la sesión y los permisos antes de abrir una ruta privada.
* `AuthenticationSection` --> `IamStore`: obtiene el usuario actual y permite cerrar sesión.

##### RESTful API (ASP.NET Core)

![api-01-domain.png](assets/img/chapter-IV/class-diagrams/01-iam/api-01-domain.png)
![api-02-Application.png](assets/img/chapter-IV/class-diagrams/01-iam/api-02-Application.png)
![api-03-Infrastructure.png](assets/img/chapter-IV/class-diagrams/01-iam/api-03-Infrastructure.png)
![api-04-interfaces.png](assets/img/chapter-IV/class-diagrams/01-iam/api-04-interfaces.png)

* **`domain`:** `User` es el agregado y hereda de `AggregateRoot`. Guarda su identificador `UserId`, el correo como `string`, el hash de la contraseña y una colección de `Role`. El correo se normaliza mediante el value object `EmailAddress`. `ERoles` define `Farmer`, `CooperativeDirector` y `Agronomist`, representados en la API como `ROLE_FARMER`, `ROLE_COOPERATIVE_DIRECTOR` y `ROLE_AGRONOMIST`. `PasswordResetToken` guarda el digest del código de recuperación, su vencimiento y si fue utilizado. Los commands son `SignUpCommand`, `SignInCommand`, `RequestPasswordResetCommand`, `ResetPasswordCommand` y `SeedRolesCommand`. Los puertos de persistencia son `IUserRepository`, `IRoleRepository` e `IPasswordResetTokenRepository`.
* **`application`:** `UserCommandService`, `RoleCommandService` y `PasswordRecoveryService` implementan `IUserCommandService`, `IRoleCommandService` e `IPasswordRecoveryService`. `UserQueryService` implementa las consultas de usuarios. Los puertos son `IHashingService`, `ITokenService`, `IPasswordResetTokenCodec`, `IPasswordResetEmail` e `IInitialProfiles`. `InitialProfiles` conecta IAM con la fachada de Profiles. `ApplicationReadyEventHandler` crea el catálogo de roles al iniciar la aplicación. `IamContextFacade`, ubicada en `Application/Acl`, implementa las consultas que IAM ofrece a otros contextos.
* **`infrastructure`:** `HashingService` genera y verifica hashes con BCrypt; `TokenService` genera y valida tokens JWT; y `SecurePasswordResetTokenCodec` genera códigos aleatorios y calcula su digest SHA-256. `BrevoPasswordResetEmail` envía el correo de recuperación, mientras que `DisabledPasswordResetEmail` se utiliza cuando el envío está deshabilitado por configuración. `UserRepository`, `RoleRepository` y `PasswordResetTokenRepository` implementan la persistencia mediante Entity Framework Core. `RequestAuthorizationMiddleware` procesa el token Bearer y carga al usuario; `AuthorizeAttribute` comprueba la autorización y los roles, y `AllowAnonymousAttribute` permite el acceso público.
* **`interfaces`:** `UsersController` atiende el registro y `TokensController` el inicio de sesión. `PasswordRecoveryRequestsController` recibe las solicitudes de recuperación y `PasswordResetsController` realiza el cambio de contraseña. Los recursos y assemblers transforman las solicitudes y respuestas de la API. `IamActionResultAssembler` convierte los resultados de los servicios en respuestas HTTP. `IIamContextFacade` publica el contrato de integración con otros contextos e `IamAccount` representa la información de cuenta que devuelve.

**Relaciones principales:**

* `User` --|> `AggregateRoot`: el usuario reutiliza la base de los agregados del Shared Kernel.
* `User` "*" -- "*" `Role`: los usuarios y los roles mantienen una asociación de muchos a muchos.
* `UserCommandService` --> `IUserRepository`, `IRoleRepository`, `IHashingService` e `ITokenService`: el servicio utiliza contratos para persistir usuarios, comprobar contraseñas y generar tokens.
* `UserCommandService` --> `IInitialProfiles`, y `InitialProfiles` --> `IProfilesContextFacade`: durante el registro se crea el perfil y, cuando corresponde a un agrónomo, se aceptan sus invitaciones pendientes.
* `TokensController` --> `IProfilesContextFacade`: consulta el nombre del perfil para incluirlo en la respuesta de inicio de sesión.
* `BrevoPasswordResetEmail` y `DisabledPasswordResetEmail` ..|> `IPasswordResetEmail`: la recuperación de contraseña depende del puerto de correo.
* `IamContextFacade` ..|> `IIamContextFacade`: otros contextos consultan las cuentas y sus roles mediante este contrato.

#### 4.7.1.3. Profiles Context

Este contexto guarda los datos de contacto de cada usuario, registra las cooperativas con su padrón de socios y controla qué agrónomo atiende cada parcela.

##### Web Application (Vue 3)

![web-01-domain.png](assets/img/chapter-IV/class-diagrams/02-profiles/web-01-domain.png)
![web-02-application.png](assets/img/chapter-IV/class-diagrams/02-profiles/web-02-application.png)
![web-03-infrastructure-1.png](assets/img/chapter-IV/class-diagrams/02-profiles/web-03-infrastructure-1.png)
![web-04-infrastructure-2.png](assets/img/chapter-IV/class-diagrams/02-profiles/web-04-infrastructure-2.png)
![web-05-presentation.png](assets/img/chapter-IV/class-diagrams/02-profiles/web-05-presentation.png)

* **`domain/model`:** clases `FarmerProfile`, `Cooperative`, `CooperativeMember`, `TechnicalAdvisor` y `CooperativeDashboard`. Los tipos `MemberPlot`, `PlotAdvisorAssignment`, `AdvisorAssignmentHistory` y `NdviTrendPoint` se documentan mediante JSDoc. Los commands son `UpdateFarmerAccountCommand`, `UpdateFarmerContactCommand`, `UpdateCooperativeCommand`, `InviteTechnicalAdvisorCommand` y `ReassignTechnicalAdvisorCommand`. Las entidades declaran su propio identificador y no heredan de `BaseEntity`.
* **`infrastructure` (1 de 2):** `ProfilesApi` agrupa `FarmerProfilesApiEndpoint`, `CooperativesApiEndpoint`, `CooperativeMembersApiEndpoint`, `CooperativeDashboardApiEndpoint` y `TechnicalAdvisorsApiEndpoint`. Los endpoints heredan de `BaseEndpoint`. `PlotAdvisorAssignmentsApi` es un cliente separado para consultar y guardar asignaciones. Ambos clientes de API heredan de `BaseApi`, utilizan Axios y devuelven `Promise`.
* **`infrastructure` (2 de 2):** `FarmerProfileAssembler`, `CooperativeAssembler`, `CooperativeMemberAssembler`, `TechnicalAdvisorAssembler` y `CooperativeDashboardAssembler` transforman los recursos JSON en modelos del dominio. Las invitaciones y los candidatos se reciben como objetos JSON, sin las clases `AgronomistInvitation` e `InvitationStatus` del ejemplo Angular.
* **`application`:** `useProfilesStore` es un store de Pinia que coordina el perfil, la cooperativa, los socios, los asesores y el resumen institucional. Expone acciones como `saveAccount`, `saveCooperative`, `registerCooperative`, `loadMemberDirectory`, `saveMember` y `supervisePlot`. `useFarmerAdvisoryStore` consulta la asesoría de las parcelas del productor. El composable `useTechnicalTeam` coordina las invitaciones y asignaciones del equipo técnico. El estado reactivo utiliza `ref`, `computed` y `watch` de Vue.
* **`presentation`:** vistas `FarmerSettings`, `CooperativeRegistration`, `CooperativeSettings`, `CooperativeMembers` y `CooperativeDashboard`. Los componentes son `FarmerAdvisoryPanel`, `PlotAdvisorAssignment`, `TechnicalTeam`, `AdvisorDialog` y `ConfirmDeleteDialog`. Están implementados como archivos `.vue` y utilizan PrimeVue.

**Relaciones principales:**

* `CooperativeMember` --> `MemberPlot`: cada socio contiene las referencias de sus parcelas.
* `PlotAdvisorAssignment` --> `AdvisorAssignmentHistory`: el tipo documenta los períodos anteriores de asesoría.
* `ProfilesApi` --|> `BaseApi` y --> sus endpoints: la fachada reparte las operaciones entre los clientes HTTP.
* Cada assembler ..> su modelo de dominio: construye el objeto a partir del recurso JSON.
* `useProfilesStore` --> `ProfilesApi`, `PlotAdvisorAssignmentsApi` y `useIamStore`: coordina las operaciones y consulta la sesión.
* `useProfilesStore` --> `FarmingApi` y `HarvestCertificationApi`: consulta las parcelas y campañas de los socios, además de sus lotes y certificados.
* `useFarmerAdvisoryStore` --> `useIamStore`, `useFarmingStore`, `ProfilesApi` y `PlotAdvisorAssignmentsApi`: resuelve la asesoría de las parcelas del productor.
* `CooperativeMembers` --> `useProfilesStore` y `PlotAdvisorAssignment`: carga el padrón mediante el store y recibe los cambios emitidos por el componente.
* `TechnicalTeam` --> `useTechnicalTeam` --> `ProfilesApi`: delega las invitaciones y asignaciones en el composable.

**Estado de implementación:** algunas operaciones de vinculación, asignación independiente y liberación de asesoría llaman a `pendingContract`. La búsqueda de candidatos y vinculación por correo requieren `VITE_MEMBER_ACCOUNTS_ENABLED=true`. Actualmente, `canAssign` de `useFarmerAdvisoryStore` devuelve `false`.

##### RESTful API (ASP.NET Core)

![api-01-domain-1.png](assets/img/chapter-IV/class-diagrams/02-profiles/api-01-domain-1.png)
![api-02-domain-2.png](assets/img/chapter-IV/class-diagrams/02-profiles/api-02-domain-2.png)
![api-03-application-1.png](assets/img/chapter-IV/class-diagrams/02-profiles/api-03-application-1.png)
![api-04-application-2.png](assets/img/chapter-IV/class-diagrams/02-profiles/api-04-application-2.png)
![api-05-infrastructure.png](assets/img/chapter-IV/class-diagrams/02-profiles/api-05-infrastructure.png)
![api-06-interfaces.png](assets/img/chapter-IV/class-diagrams/02-profiles/api-06-interfaces.png)

* **`domain` (1 de 2):** los agregados son `Profile`, `Cooperative` y `AgronomistAssignment`, que heredan de `AggregateRoot` e implementan `IAuditableEntity`. `Cooperative` contiene las entidades `CooperativeMember` y `AgronomistInvitation`. Los value objects incluyen `PersonName`, `Dni`, `Ruc`, `EmailAddress`, `PhoneNumber` y `AssignmentHistoryEntry`, además de los identificadores tipados. Los enums son `EPreferredLanguage` y `EInvitationStatus`. El nombre se almacena como `PersonName`; el DNI, RUC, correo y teléfono se almacenan como cadenas y se validan mediante sus value objects.
* **`domain` (2 de 2):** contiene los commands y queries de perfiles, cooperativas y asignaciones. Los events son `ProfileUpdatedEvent`, `CooperativeRegisteredEvent`, `CooperativeMemberAddedEvent`, `AgronomistInvitedEvent` y `AgronomistAssignedToPlotEvent`. Los puertos de persistencia son `IProfileRepository`, `ICooperativeRepository` e `IAgronomistAssignmentRepository`.
* **`application` (1 de 2):** `ProfileCommandService`, `CooperativeCommandService` y `AgronomistAssignmentCommandService` implementan sus interfaces de commands. `ProfileQueryService`, `CooperativeQueryService` y `AgronomistAssignmentQueryService` implementan sus interfaces de queries. Las operaciones son asíncronas; los commands devuelven `Task<Result<T>>` o `Task<Result>`.
* **`application` (2 de 2):** `ProfilesContextFacade` implementa `IProfilesContextFacade`. Los servicios `ExternalIamService` y `ExternalFarmingService` consultan los contextos externos mediante sus fachadas. `CooperativeMemberQuota` y `AdvisorPlotQuota` consultan los límites del plan y coordinan el bloqueo de cuenta durante las operaciones con cupos. `AgronomistInvitedEventHandler` encola el correo mediante `IAfterCommitActions` y utiliza `IEmailSender` para enviarlo cuando está habilitado.
* **`infrastructure`:** los adaptadores `ProfileRepository`, `CooperativeRepository` y `AgronomistAssignmentRepository` heredan de `BaseRepository<T>` e implementan sus puertos de persistencia. Acceden a MySQL mediante `AppDbContext` y Entity Framework Core. `ModelBuilderExtensions.ApplyProfilesConfiguration` configura los identificadores, relaciones, índices e historial de asignaciones.
* **`interfaces`:** contiene `ProfilesController`, `CooperativesController`, `CooperativeMembersController`, `CooperativeRosterMembersController`, `CooperativeMemberCandidatesController`, `CooperativeMemberAccountsController`, `CooperativeInvitationsController` y `AgronomistAssignmentsController`. `CooperativeAccess` comprueba que el usuario gestione la cooperativa o la asignación. Los recursos y assemblers transforman las solicitudes y respuestas; `ProfilesActionResultAssembler` convierte los resultados en respuestas HTTP. `IProfilesContextFacade` publica el contrato que consumen los otros contextos.

**Relaciones principales:**

* `Cooperative` "1" *-- "*" `CooperativeMember` y "1" *-- "*" `AgronomistInvitation`: la cooperativa contiene su padrón y sus invitaciones.
* `Profile` y `CooperativeMember` *-- `PersonName`: ambos almacenan el nombre como value object.
* `AgronomistAssignment` *-- `AssignmentHistoryEntry`: conserva el historial de reasignaciones.
* `Cooperative` ..> `AgronomistInvitedEvent` y `AgronomistInvitedEventHandler` ..> `AgronomistInvitedEvent`: el agregado registra el evento y el handler coordina el correo.
* `ExternalIamService` ..> `IIamContextFacade` y `ExternalFarmingService` ..> `IFieldPlotFacade`: consultan las cuentas, sus roles y el propietario de cada parcela mediante ACL.
* `CooperativeCommandService` --> `ICooperativeMemberQuota` y `AgronomistAssignmentCommandService` --> `IAdvisorPlotQuota`: comprueban los cupos mediante puertos propios de Profiles.
* `CooperativeMemberQuota` y `AdvisorPlotQuota` ..> `ISubscriptionsContextFacade`: obtienen los límites vigentes del plan.
* `AgronomistInvitedEventHandler` --> `IEmailSender` e `IAfterCommitActions`: encola el correo para enviarlo después de confirmar la transacción.
* `ProfilesContextFacade` ..|> `IProfilesContextFacade`: permite que otros contextos consulten perfiles, cooperativas, socios y asesores.
* 
#### 4.7.1.4. Subscriptions and Payments Context

Este contexto maneja los planes (Semilla, Cooperativa Pro y Asesor Técnico), los pagos con Niubiz y la cuota de parcelas que permite cada plan.

##### Web Application (Vue 3)

![web-01-domain.png](assets/img/chapter-IV/class-diagrams/03-subscriptions/web-01-domain.png)
![web-02-application.png](assets/img/chapter-IV/class-diagrams/03-subscriptions/web-02-application.png)
![web-03-infrastructure.png](assets/img/chapter-IV/class-diagrams/03-subscriptions/web-03-infrastructure.png)
![web-04-presentation.png](assets/img/chapter-IV/class-diagrams/03-subscriptions/web-04-presentation.png)

* **`domain/model`:** entidades `Plan`, `Subscription` y `Payment`, con identificadores propios y sin herencia de `BaseEntity`. Los precios y montos utilizan `Money`. `Subscription` referencia el plan y calcula la vigencia y la disponibilidad de parcelas. `PlanCode`, `BillingCycle`, `PaymentStatus`, `SubscriptionStatus` y `SubscriptionSegment` son objetos constantes creados con `Object.freeze`. La función `planForRole` determina el plan permitido según el rol. Los commands son `SelectSubscriptionPlanCommand`, `SubmitPaymentCommand`, `ApplyCouponCommand` y `CancelSubscriptionCommand`.
* **`infrastructure`:** `SubscriptionsApi` hereda de `BaseApi` y agrupa `PlansApiEndpoint`, `SubscriptionsApiEndpoint` y `PaymentsApiEndpoint`. Los endpoints heredan de `BaseEndpoint` y utilizan `PlanAssembler`, `SubscriptionAssembler` y `PaymentAssembler`. Las llamadas HTTP usan Axios y devuelven `Promise`. `activeSubscriptionGuard` consulta la sesión y la vigencia del plan para permitir el acceso o redirigir al inicio de sesión o al catálogo. El módulo `payment-checkout.js` controla la disponibilidad del checkout y valida la URL de Mercado Pago. `buildReceiptPdf` genera el recibo localmente. La respuesta del checkout es un objeto JSON; no existe una clase `PaymentCheckout` ni su assembler.
* **`application`:** `useSubscriptionsStore` es un store de Pinia que guarda los planes, la suscripción, los pagos, el ciclo de cobro, el plan seleccionado, el cupón y el resultado del pago de demostración. Utiliza `ref`, `computed` y `watch` de Vue. Expone `loadPlans`, `loadMySubscription`, `selectPlan`, `applyCoupon`, `submitPayment`, `cancelSubscription`, `downloadReceipt` y `resetCheckout`. También calcula `eligiblePlans`, `hasActivePlan`, `currentPlan`, `plotQuota` y `checkoutAmount`.
* **`presentation`:** vistas `PlansCatalog`, `Checkout`, `PaymentResult` y `BillingHistory`, y componentes `PlanCard`, `SubscriptionsShell` y `CouponForm`. Están implementados como archivos `.vue` con PrimeVue. `CouponForm` existe como componente independiente, aunque no está integrado en la plantilla actual del checkout.

**Relaciones principales:**

* `Subscription` --> `Plan`; `Plan`, `Payment` y `SubmitPaymentCommand` --> `Money`: los precios y montos utilizan el value object del Shared Kernel.
* `useSubscriptionsStore` --> `SubscriptionsApi` y `useIamStore`: coordina los datos de la suscripción del usuario actual.
* `useSubscriptionsStore` --> `planForRole`: limita la selección al plan correspondiente al rol.
* `SubscriptionsApi` --> sus endpoints; cada endpoint --> su assembler: separa las llamadas HTTP de la conversión de recursos.
* `Checkout` --> `SubscriptionsApi`: solicita el checkout, valida el `checkoutUrl` mediante `validatedCheckoutUrl` y redirige el navegador a Mercado Pago.
* `PaymentResult` --> `SubscriptionsApi`: toma el identificador del pago desde la URL y solicita su confirmación al backend.
* `Checkout` --> `useSubscriptionsStore`: coordina la selección, el monto y el pago de demostración.
* `BillingHistory` --> `useSubscriptionsStore` --> `FileDownloader`: descarga el recibo PDF generado por `SubscriptionsApi.buildReceipt` y `buildReceiptPdf`.

**Estado de implementación:** el checkout y la confirmación requieren `VITE_PAYMENT_CHECKOUT_ENABLED=true`; de lo contrario llaman a `pendingContract`. Los botones de pago de demostración se muestran en desarrollo con `VITE_DEMO_PAYMENTS_ENABLED=true`. Actualmente, `getCouponDiscount` devuelve `null`, por lo que no valida cupones.

##### RESTful API (ASP.NET Core)

![api-01-domain.png](assets/img/chapter-IV/class-diagrams/03-subscriptions/api-01-domain.png)
![api-02-application.png](assets/img/chapter-IV/class-diagrams/03-subscriptions/api-02-application.png)
![api-03-infrastructure.png](assets/img/chapter-IV/class-diagrams/03-subscriptions/api-03-infrastructure.png)
![api-04-interfaces.png](assets/img/chapter-IV/class-diagrams/03-subscriptions/api-04-interfaces.png)

* **`domain`:** `Subscription` es el agregado, hereda de `AggregateRoot` e implementa `IAuditableEntity`. Guarda `StartDate` y `EndDate`, y expone `Period` como un `SubscriptionPeriod` calculado a partir de esas fechas. `Plan` está implementado como un `record` persistido y `Payment` como una entidad. Los enums son `EPlanCode`, `EBillingCycle`, `ESubscriptionStatus` y `EPaymentStatus`. También existen `SubscriptionId` y el record `PaymentCheckout`, que contiene las URL del checkout. Los repositorios son `ISubscriptionRepository`, `IPlanRepository` e `IPaymentRepository`. `ISubscriptionTransaction` representa la transacción de actualización de una cuenta.
* **`application`:** `SubscriptionCommandService` implementa `ISubscriptionCommandService` y atiende la cancelación, el pago de demostración, el inicio del checkout y la confirmación del pago. `PlanCommandService` crea el catálogo. Las consultas están separadas en `PlanQueryService`, `SubscriptionQueryService` y `PaymentQueryService`, con sus interfaces. El puerto `IPaymentGateway` utiliza `CheckoutRequest`, `CheckoutSession` y `ProviderPayment`. `SubscriptionsContextFacade` consulta los límites vigentes y permite bloquear la cuenta. `PlanCatalogReadyEventHandler` implementa `IHostedService` para inicializar el catálogo al arrancar.
* **`infrastructure`:** `MercadoPagoPaymentGateway` implementa `IPaymentGateway` mediante `HttpClient`, configurado con `MercadoPagoSettings`. Crea preferencias de Checkout Pro y consulta los pagos del proveedor. `PlanRepository`, `SubscriptionRepository` y `PaymentRepository` utilizan Entity Framework Core y `AppDbContext` para persistir en MySQL. `SubscriptionRepository` abre una transacción y bloquea la fila de la cuenta; `PaymentRepository` permite bloquear el pago por referencia. `ModelBuilderExtensions` configura el modelo persistido y `DemoPaymentsConvention` elimina el controlador de demostración cuando está deshabilitado.
* **`interfaces`:** contiene `PlansController`, `SubscriptionsController`, `SubscriptionPaymentsController`, `PaymentCheckoutsController`, `PaymentConfirmationsController`, `PaymentNotificationsController` y `DemoPaymentsController`. `PlanSelectionAccess` comprueba que el plan corresponda al rol. Los recursos y assemblers convierten las solicitudes y respuestas; `SubscriptionsActionResultAssembler` transforma los resultados en respuestas HTTP. `ISubscriptionsContextFacade` expone `FetchCurrentSeedPlotLimit`, `FetchCurrentCooperativePlotLimit`, `FetchCurrentMemberLimit`, `FetchCurrentPlotLimit` y `LockAccount`.

**Relaciones principales:**

* `Subscription` --> `SubscriptionPeriod`: el período se calcula a partir de las fechas guardadas; no se persiste como un objeto separado.
* `Payment` --> `Subscription`: un pago puede quedar asociado a la suscripción.
* `SubscriptionCommandService` --> `IPaymentGateway`: el servicio depende del contrato del proveedor.
* `MercadoPagoPaymentGateway` ..|> `IPaymentGateway`: implementa la creación del checkout y la consulta del pago en Mercado Pago.
* `PaymentNotificationsController` y `PaymentConfirmationsController` --> `ISubscriptionCommandService`: ambos solicitan la confirmación. El servicio vuelve a consultar al proveedor, localiza la referencia interna y valida el monto y la moneda antes de aprobar el pago. Cuando la solicitud identifica al usuario, también comprueba que el pago le pertenezca.
* `SubscriptionsContextFacade` ..|> `ISubscriptionsContextFacade`: Profiles y Field Management consultan sus cupos mediante este contrato.
* `SubscriptionsContextFacade` --> `ISubscriptionRepository`: obtiene el bloqueo transaccional de la cuenta mediante `BeginAccountUpdateAsync`.
* `PlanCatalogReadyEventHandler` --> `IPlanCommandService`: ejecuta `SeedPlansCommand` al iniciar.
* `DemoPaymentsConvention` ..> `DemoPaymentsController`: elimina el controlador cuando `Subscriptions:DemoPayments:Enabled` está deshabilitado.

#### 4.7.1.5. Field Management Context

Este contexto registra las parcelas con su polígono GPS, gestiona las campañas agrícolas y lleva el libro de costos de cada campaña para calcular el precio de equilibrio.

##### Web Application (Vue 3)

![web-01-domain.png](assets/img/chapter-IV/class-diagrams/04-field-management/web-01-domain.png)
![web-02-application.png](assets/img/chapter-IV/class-diagrams/04-field-management/web-02-application.png)
![web-03-infrastructure-1.png](assets/img/chapter-IV/class-diagrams/04-field-management/web-03-infrastructure-1.png)
![web-04-infrastructure-2.png](assets/img/chapter-IV/class-diagrams/04-field-management/web-04-infrastructure-2.png)
![web-05-presentation-1.png](assets/img/chapter-IV/class-diagrams/04-field-management/web-05-presentation-1.png)
![web-06-presentation-2.png](assets/img/chapter-IV/class-diagrams/04-field-management/web-06-presentation-2.png)

* **`domain/model`:** clases `FieldPlot`, `CropCampaign`, `CampaignLedger`, `ExpenseEntry`, `GeoCoordinate` y `SoilBaseline`. Las entidades con identificador lo declaran directamente, sin heredar de `BaseEntity`. `CropType`, `CampaignStatus`, `PlotStatus`, `ExpenseCategory`, `SoilTexture` y `YieldUnit` son objetos constantes creados con `Object.freeze`. Hay commands por acción, como `RegisterFieldPlotCommand`, `DelineatePlotBoundaryCommand`, `RecordSoilBaselineCommand`, `StartCropCampaignCommand`, `CloseCropCampaignCommand`, `RecordInputExpenseCommand`, `SetExpectedYieldCommand`, `RecordActualYieldCommand` y `ExportCampaignCostReportCommand`.
* **`application`:** `useFarmingStore` es un store de Pinia con `ref`, `computed` y `watch` de Vue. Coordina las parcelas, campañas y libros de costos del productor autenticado. Expone `registerPlot`, `delineateBoundary`, `recordSoilBaseline`, `startCampaign`, `updateCampaign`, `closeCampaign`, `recordExpense`, `setExpectedYield`, `recordActualYield`, `exportCostReport` y `syncPendingExpenses`. `CropCampaignSetup` es un tipo JSDoc que agrupa los commands de creación de una campaña. Actualmente, el cupo se obtiene de `SEED_PLAN_PLOT_QUOTA = 4`; este store no depende de `useSubscriptionsStore`.
* **`infrastructure` (1 de 2):** `FarmingApi` hereda de `BaseApi` y agrupa `FieldPlotsApiEndpoint`, `CropCampaignsApiEndpoint` y `CampaignLedgersApiEndpoint`, que heredan de `BaseEndpoint`. Utilizan `FieldPlotAssembler`, `CropCampaignAssembler` y `CampaignLedgerAssembler` para convertir recursos JSON en modelos y viceversa. Las llamadas HTTP usan Axios y devuelven `Promise`.
* **`infrastructure` (2 de 2):** `OfflineSync` conserva las operaciones pendientes en `localStorage` y observa la conexión del navegador. `PendingOperation` es un tipo JSDoc y `PendingOperationType` un objeto constante. `PendingExpenseAssembler` serializa los gastos y reconstruye sus commands al sincronizar. La función `buildCostReportPdf` genera localmente el reporte como un `Blob`, que se descarga mediante `FileDownloader`.
* **`presentation` (1 de 2):** vistas `MyPlotDashboard`, `RegisteredPlots`, `PlotRegistration`, `PlotBoundary`, `PlotDetail`, `SoilAnalysis`, `CampaignStart`, `CampaignHistory`, `CampaignFinances`, `FieldExpense` y `CostReports`. Son componentes `.vue` que utilizan el store, los commands y los componentes visuales del contexto.
* **`presentation` (2 de 2):** componentes como `PlotBoundaryMap` y `PlotPolygonViewer` (Leaflet), `NdviChartCard` y `CostDistributionCard` (vue-chartjs sobre Chart.js), `CampaignForm`, `CampaignSummaryCard`, `BreakevenPanel`, `PlotQuotaSummary`, `OfflineSyncBanner`, `PlotSavedDialog` y `CloseCampaignDialog`. Los mapas utilizan imágenes de Esri y, en el editor de polígonos, calles de OpenStreetMap. `CampaignSummary` es un tipo JSDoc de presentación construido por `campaignSummaryOf`.

**Relaciones principales:**

* `FieldPlot` --> `GeoCoordinate` y `SoilBaseline`: la parcela contiene su polígono y su análisis de suelo.
* `CampaignLedger` --> `ExpenseEntry` y `ExpenseEntry` --> `Money`: los gastos calculan su importe con el value object del Shared Kernel.
* `useFarmingStore` --> `FarmingApi`, `useIamStore`, `OfflineSync` y `PendingExpenseAssembler`: coordina la sesión, la persistencia y los gastos pendientes.
* `OfflineSync` --> `PendingOperation`: mantiene la cola local; el store elimina las operaciones después de confirmar el guardado.
* `useFarmingStore` --> `buildCostReportPdf` y `FileDownloader`: genera y descarga el reporte.
* `MyPlotDashboard` --> `useCropHealthStore`: consulta las observaciones satelitales de Crop Health.
* `NdviChartCard` --> `SatelliteObservation`: recibe las observaciones para construir el gráfico.
* `PlotDetail` --> `FarmerAdvisoryPanel`: muestra el componente de asesoría de Profiles.

**Estado de implementación:** la eliminación de parcelas no se ejecuta desde el store y los métodos de eliminación de la API llaman a `pendingContract`. La sincronización offline utiliza `clientSyncId` para evitar duplicados al combinar gastos.

##### RESTful API (ASP.NET Core)

![api-01-domain.png](assets/img/chapter-IV/class-diagrams/04-field-management/api-01-domain.png)
![api-02-application.png](assets/img/chapter-IV/class-diagrams/04-field-management/api-02-application.png)
![api-03-infrastructure.png](assets/img/chapter-IV/class-diagrams/04-field-management/api-03-infrastructure.png)
![api-04-interfaces.png](assets/img/chapter-IV/class-diagrams/04-field-management/api-04-interfaces.png)

* **`domain`:** los agregados son `FieldPlot`, `CropCampaign` y `CampaignLedger`, que heredan de `AggregateRoot`. `CampaignLedger` contiene las entidades `ExpenseEntry`. Los value objects son `FieldPlotId`, `CropCampaignId`, `CropSeason`, `PlotBoundary`, `GeoCoordinate`, `SoilBaseline` y `Money`. Este `Money` pertenece a Farming y se utiliza para redondear y calcular importes; `ExpenseEntry.UnitPrice` se almacena como `decimal`. Los tipos de cultivo, estados, categorías, texturas y unidades se representan mediante cadenas validadas. Los events son `PlotBoundaryDelineatedEvent`, `FieldPlotPolygonLinkedEvent`, `CropCampaignStartedEvent`, `SowingDateRecordedEvent` y `CropCampaignClosedEvent`.
* **`application`:** `FieldPlotCommandService`, `CropCampaignCommandService` y `CampaignLedgerCommandService` implementan sus interfaces de commands. Las consultas se implementan en `FieldPlotQueryService`, `CropCampaignQueryService` y `CampaignLedgerQueryService`. `FarmingContextFacade` publica las consultas para otros contextos mediante `IFieldPlotFacade`. El puerto de monitoreo es `IPolygonMonitoring`. `ExternalSubscriptionsService` y `ExternalProfilesService` encapsulan las consultas de cupos y pertenencia del socio. Los handlers `CropCampaignStartedEventHandler` y `CropCampaignClosedEventHandler` trabajan directamente con `ICampaignLedgerRepository` para abrir y congelar el libro. `PlotBoundaryDelineatedEventHandler` encola la integración con AgroMonitoring mediante `IAfterCommitActions`.
* **`infrastructure`:** `PolygonMonitoring` implementa `IPolygonMonitoring` mediante `HttpClient`. Su operación `ReplaceAsync` intenta eliminar el polígono anterior y registra el nuevo en AgroMonitoring con geometría GeoJSON. Construye solicitudes JSON con objetos anónimos y lee respuestas con `JsonElement`. `FieldPlotRepository`, `CropCampaignRepository` y `CampaignLedgerRepository` heredan de `BaseRepository<T>` e implementan sus interfaces. Utilizan Entity Framework Core y `AppDbContext` para persistir en MySQL. `ModelBuilderExtensions.ApplyFarmingConfiguration` configura identificadores, relaciones, índices y control de concurrencia.
* **`interfaces`:** contiene `FieldPlotsController`, `FieldPlotPolygonsController`, `FieldPlotSoilBaselinesController`, `CropCampaignsController`, `CropCampaignClosuresController`, `FieldPlotCropCampaignsController`, `CampaignLedgersController`, `CampaignLedgerExpensesController`, `CampaignLedgerYieldEstimatesController` y `CropCampaignLedgersController`. Los recursos y assemblers convierten las solicitudes y respuestas; `FarmingActionResultAssembler` transforma los resultados en respuestas HTTP. `IFarmingContextFacade` e `IFieldPlotFacade` exponen las consultas que utilizan otros contextos, con los records `FieldPlotLocation` y `FieldPlotMonitoring`.

**Relaciones principales:**

* `CampaignLedger` "1" *-- "*" `ExpenseEntry`: el libro contiene sus gastos.
* `ExpenseEntry` ..> `Money`: utiliza el value object para redondear el precio y calcular el total, pero guarda `UnitPrice` como `decimal`.
* `FieldPlot` *-- `GeoCoordinate` y `SoilBaseline`: almacena los vértices del polígono y el análisis de suelo.
* `FieldPlot` ..> `PlotBoundary`: valida el polígono y calcula su área antes de guardar los vértices.
* `CropCampaign` *-- `FieldPlotId` y `CampaignLedger` *-- `CropCampaignId`: los agregados se relacionan mediante identificadores tipados.
* `CropCampaign` ..> `CropCampaignStartedEvent` y `CropCampaignClosedEvent`: registra los eventos que abren y congelan el libro mediante sus handlers.
* `PolygonMonitoring` ..|> `IPolygonMonitoring`: implementa la integración con AgroMonitoring.
* `FieldPlotCommandService` --> `IExternalSubscriptionsService` e `IExternalProfilesService`: revisa el cupo de parcelas y que el directivo gestione al socio indicado.
* `ExternalSubscriptionsService` ..> `ISubscriptionsContextFacade` y `ExternalProfilesService` ..> `IProfilesContextFacade`: realizan las consultas entre contextos mediante ACL.
* `FarmingContextFacade` ..|> `IFieldPlotFacade` --|> `IFarmingContextFacade`: ofrece las consultas de parcelas a Profiles, Crop Health y Harvest Certification.

#### 4.7.1.6. Crop Health Context

Este contexto monitorea la salud del cultivo con imágenes satelitales y el clima, emite alertas y gestiona la asesoría del agrónomo: reportes de plagas, inspecciones y recetas técnicas.

##### Web Application (Vue 3)

![web-01-domain.png](assets/img/chapter-IV/class-diagrams/05-crop-health/web-01-domain.png)
![web-02-application.png](assets/img/chapter-IV/class-diagrams/05-crop-health/web-02-application.png)
![web-03-infrastructure-1.png](assets/img/chapter-IV/class-diagrams/05-crop-health/web-03-infrastructure-1.png)
![web-04-infrastructure-2.png](assets/img/chapter-IV/class-diagrams/05-crop-health/web-04-infrastructure-2.png)
![web-05-presentation.png](assets/img/chapter-IV/class-diagrams/05-crop-health/web-05-presentation.png)

* **`domain.model`:** entidades `SatelliteObservation`, `ClimateForecast`, `AgroclimaticAlert`, `PestReport`, `FieldInspection` y `TechnicalPrescription`, y los modelos `CaseAssessment` y `TreatmentFollowUp`, que validan las evaluaciones y los seguimientos de tratamiento. Los commands son `RecordSatelliteObservationCommand`, `RecordClimateForecastCommand`, `IssueAgroclimaticAlertCommand`, `RecordPestReportCommand`, `ScheduleFieldInspectionCommand` e `IssueTechnicalPrescriptionCommand`.
* **`infrastructure`:** `CropHealthApi` agrupa `SatelliteObservationsApiEndpoint`, `ClimateForecastsApiEndpoint`, `AgroclimaticAlertsApiEndpoint`, `PestReportsApiEndpoint`, `FieldInspectionsApiEndpoint` y `TechnicalPrescriptionsApiEndpoint`, cada uno con su assembler. También permite importar observaciones y pronósticos, consultar y publicar boletines, y obtener imágenes satelitales. `CaseAssessmentsApi` y `TreatmentFollowUpsApi` gestionan las evaluaciones y los seguimientos. `createSatelliteIndexTileLayer` crea la capa de teselas satelitales para Leaflet.
* **`application`:** `useCropHealthStore`, implementado con Pinia, guarda las observaciones, alertas, pronósticos, reportes, inspecciones, recetas, seguimientos y evaluaciones. Expone acciones como `loadObservations`, `loadAlerts`, `loadClinicalData`, `recordReport`, `scheduleInspection`, `completeInspection`, `issuePrescription`, `applyPrescription`, `recordFollowUp` y `recordAssessment`. `useSatelliteImageryStore` administra los metadatos y la descarga de teselas de las imágenes satelitales.
* **`presentation`:** vistas `CropHealth`, `AgriculturalAlerts`, `PestReportForm`, `DiagnosisInbox`, `FarmerCase`, `FieldInspections`, `PrescriptionForm`, `Prescriptions` y `AdvisorPlots`; y componentes `PlotSelector`, `SatelliteImport` y `RegionalBulletins`. Los composables `useSatelliteImport` y `useRegionalBulletins` gestionan la importación de observaciones y la consulta y publicación de boletines.

**Relaciones principales:**

* `CropHealthApi` --|> `BaseApi`; los seis endpoints --|> `BaseEndpoint` y utilizan su assembler correspondiente.
* `useCropHealthStore` --> `CropHealthApi`, `CaseAssessmentsApi` y `TreatmentFollowUpsApi`: consulta y actualiza los datos del contexto.
* `useCropHealthStore` --> `useIamStore` y `useFarmingStore`: lee el usuario de la sesión y las parcelas del productor, y comparte la selección de la parcela.
* `useCropHealthStore` --> `FarmingApi`, `ProfilesApi` y `PlotAdvisorAssignmentsApi`: consulta las parcelas, los perfiles y las asignaciones de los asesores.
* `CropHealth` --> `useSatelliteImageryStore` y `createSatelliteIndexTileLayer`: carga y representa las imágenes satelitales con Leaflet.
* `SatelliteImport` --> `useSatelliteImport` --> `CropHealthApi`: importa las observaciones satelitales.
* `RegionalBulletins` --> `useRegionalBulletins` --> `CropHealthApi`: consulta y publica boletines regionales.
* `DiagnosisInbox` --> `FarmerAdvisoryPanel`: la bandeja muestra el panel de asesoría de Profiles.

##### RESTful API (ASP.NET Core)

![api-02-domain-2.png](assets/img/chapter-IV/class-diagrams/05-crop-health/api-02-domain-2.png)
![api-03-application-1.png](assets/img/chapter-IV/class-diagrams/05-crop-health/api-03-application-1.png)
![api-04-application-2.png](assets/img/chapter-IV/class-diagrams/05-crop-health/api-04-application-2.png)
![api-01-domain-1.png](assets/img/chapter-IV/class-diagrams/05-crop-health/api-01-domain-1.png)
![api-05-application-3.png](assets/img/chapter-IV/class-diagrams/05-crop-health/api-05-application-3.png)
![api-06-infrastructure.png](assets/img/chapter-IV/class-diagrams/05-crop-health/api-06-infrastructure.png)
![api-07-interfaces.png](assets/img/chapter-IV/class-diagrams/05-crop-health/api-07-interfaces.png)

* **`domain`:** los agregados son `SatelliteObservation`, `ClimateForecast`, `AgroclimaticAlert`, `PestReport`, `FieldInspection`, `TechnicalPrescription` y `RegionalBulletin`, que heredan de `AggregateRoot`. Los value objects son `NdviIndex`, `NdwiIndex` y `Percentage`; las enumeraciones son `AgroclimaticAlertSeverity` y `PestReportSeverity`. Los estados de reportes, inspecciones y recetas se guardan como cadenas. Los eventos son `SatelliteObservationRecordedEvent`, `ClimateForecastRecordedEvent`, `AgroclimaticAlertIssuedEvent`, `PestReportRecordedEvent` y `FieldInspectionCompletedEvent`. También contiene los commands, queries, las interfaces de repositorio y los errores `CropError` y `CropErrors`.
* **`application`:** servicios de commands y queries para cada agregado, con sus interfaces e implementaciones, como `IPestReportCommandService` / `PestReportCommandService` e `IPestReportQueryService` / `PestReportQueryService`. Los commands devuelven `Result<T>` y confirman los cambios mediante `IUnitOfWork`. Los puertos son `ISatelliteImagery`, `IWeatherForecasting`, `IExternalFarmingService`, `IExternalIamService` e `ISatelliteImportQueue`. `ExternalFarmingService` y `ExternalIamService` consultan otros contextos mediante ACL. Los event handlers atienden los eventos del contexto y `FieldPlotPolygonLinkedEvent` de Farming. `SatelliteImportJobProcessor` procesa las importaciones satelitales en segundo plano.
* **`infrastructure`:** `AgroMonitoringSatelliteImagery` y `AgroMonitoringWeatherForecast` consultan AgroMonitoring mediante `HttpClient`. Los repositorios, como `PestReportRepository` y `SatelliteObservationRepository`, utilizan Entity Framework Core y `AppDbContext`. `ModelBuilderExtensions` configura el mapeo de los agregados. `SatelliteImportQueue` mantiene una cola en memoria mediante `Channel<SatelliteImportJob>` y `SatelliteImportWorker` consume sus trabajos.
* **`interfaces`:** controllers `SatelliteObservationsController`, `ClimateForecastsController`, `AgroclimaticAlertsController`, `PestReportsController`, `FieldInspectionsController`, `TechnicalPrescriptionsController` y `RegionalBulletinsController`. También contiene `SatelliteObservationImportsController`, `ClimateForecastImportsController`, `FieldInspectionCompletionsController` y `TechnicalPrescriptionApplicationsController`. Los resources y assemblers transforman las solicitudes y respuestas HTTP. `CropActionResultAssembler` convierte los resultados en respuestas HTTP y utiliza `ProblemDetailsFactory` para los errores.

* **Relaciones principales:**

* Los siete agregados --|> `AggregateRoot`: registran eventos mediante `AddDomainEvent` cuando corresponde.
* `SatelliteObservation` ..> `NdviIndex`, `NdwiIndex` y `Percentage`; `ClimateForecast` ..> `Percentage`: utilizan estos value objects para validar los valores numéricos. Los agregados guardan los valores como números y los eventos correspondientes contienen los value objects.
* `AgroMonitoringSatelliteImagery` ..|> `ISatelliteImagery` y `AgroMonitoringWeatherForecast` ..|> `IWeatherForecasting`.
* `FieldInspection` ..> `FieldInspectionCompletedEvent` (*registers*) y `FieldInspectionCompletedEventHandler` ..> `FieldInspectionCompletedEvent` (*handles*): el handler obtiene el reporte mediante `IPestReportRepository` y lo marca como inspeccionado si está pendiente.
* `ExternalFarmingService` ..> `IFieldPlotFacade` y `ExternalIamService` ..> `IIamContextFacade`: consultan el identificador del polígono de AgroMonitoring, la región, los propietarios y sus correos.
* `AgroclimaticAlertIssuedEventHandler` --> `IEmailSender` e `IAfterCommitActions`: programa el envío de alertas HIGH o CRITICAL después del commit, si el correo está habilitado.
* `FieldPlotPolygonLinkedEventHandler` --> `ISatelliteImportQueue` e `IAfterCommitActions`: encola la importación después del commit. `SatelliteImportWorker` consume el trabajo y ejecuta `SatelliteImportJobProcessor`.


#### 4.7.1.7. Harvest Certification Context

Este contexto registra los lotes que llegan al acopio, califica su calidad (calibres de papa según MIDAGRI y catación de café según SCA) y emite certificados con código QR que cualquier persona puede verificar.

##### Web Application (Vue 3)

![web-01-domain.png](assets/img/chapter-IV/class-diagrams/06-harvest-certification/web-01-domain.png)
![web-02-application.png](assets/img/chapter-IV/class-diagrams/06-harvest-certification/web-02-application.png)
![web-03-infrastructure.png](assets/img/chapter-IV/class-diagrams/06-harvest-certification/web-03-infrastructure.png)
![web-04-presentation.png](assets/img/chapter-IV/class-diagrams/06-harvest-certification/web-04-presentation.png)

* **`domain.model`:** entidades `HarvestBatch` y `QualityCertificate`, que declaran directamente sus identificadores. `HarvestBatch` guarda los datos de origen, los pesos, la muestra, la calificación y el estado del lote; expone `netKg` y `canIssueCertificate`. `QualityCertificate` guarda el número, el hash SHA-256, el token de verificación, el emisor y el estado; ofrece `isActive()` e `isDemo()`. Los tipos `QualityCategory`, `CertificateStatus`, `BatchStatus` y `HarvestCropType` se implementan como objetos congelados. El módulo `quality-grading.js` contiene `netWeightKg`, `validateEvaluation` y `classifyQuality`.
* **`infrastructure`:** `HarvestCertificationApi` hereda de `BaseApi` y crea dos clientes `BaseEndpoint` para los lotes y los certificados. Ofrece consultas, registro de lotes, pasos de evaluación, emisión, búsqueda, revocación, descarga y verificación pública de certificados. `HarvestBatchAssembler` y `QualityCertificateAssembler` convierten los recursos HTTP en entidades y viceversa.
* **`application`:** `useHarvestCertificationStore`, implementado con Pinia, guarda los lotes, certificados y socios con sus parcelas. Lee la sesión desde `useIamStore` y consulta directamente `ProfilesApi` y `FarmingApi`. Expone `load`, `prepareDraft`, `issue`, `verifyCertificate` y `downloadCertificate`. La acción `issue` coordina el registro, pesaje, muestreo, calificación y emisión. El composable `useBatchWorkbench` permite ejecutar los pasos individualmente y buscar o revocar certificados mediante `reload`, `submit`, `find` y `revoke`.
* **`presentation`:** vista `HarvestCertificates`, disponible para productores y directivos, y vista pública `PublicTraceability`, que consulta la verificación sin sesión. Los componentes son `BatchWorkbench`, `HarvestBatchRegistration`, `HarvestGradingSheet` y `CertificateDocument`. Los formularios comparten objetos reactivos y envían los datos como payloads JSON. La respuesta de trazabilidad se conserva como un objeto en `PublicTraceability`.

**Relaciones principales:**

* `HarvestCertificationApi` --|> `BaseApi` y contiene dos instancias de `BaseEndpoint`.
* `HarvestBatchAssembler` --> `HarvestBatch` y `QualityCertificateAssembler` --> `QualityCertificate`: construyen las entidades a partir de los recursos HTTP.
* `useHarvestCertificationStore` --> `HarvestCertificationApi`, ambos assemblers y `quality-grading.js`: carga los datos, valida la evaluación y coordina la emisión.
* `useHarvestCertificationStore` --> `useIamStore`, `ProfilesApi` y `FarmingApi`: obtiene el usuario, la cooperativa, sus socios, las parcelas y las campañas.
* `HarvestCertificates` --> `useHarvestCertificationStore` y `useIamStore`: muestra los certificados según el rol y une cada certificado con su lote para construir los listados.
* `HarvestCertificates` contiene `BatchWorkbench`, `HarvestBatchRegistration`, `HarvestGradingSheet` y `CertificateDocument`.
* `BatchWorkbench` --> `useBatchWorkbench` --> `HarvestCertificationApi` y `ProfilesApi`: administra las operaciones individuales del lote y la revocación.
* `PublicTraceability` --> `useHarvestCertificationStore`: envía el número de certificado y su hash para consultar la autenticidad. `CertificateDocument` construye el enlace de verificación y la URL de la imagen QR mediante `api.qrserver.com`.

##### RESTful API (ASP.NET Core)

![api-01-domain.png](assets/img/chapter-IV/class-diagrams/06-harvest-certification/api-01-domain.png)
![api-02-application.png](assets/img/chapter-IV/class-diagrams/06-harvest-certification/api-02-application.png)
![api-03-infrastructure.png](assets/img/chapter-IV/class-diagrams/06-harvest-certification/api-03-infrastructure.png)
![api-04-interfaces.png](assets/img/chapter-IV/class-diagrams/06-harvest-certification/api-04-interfaces.png)

* **`domain`:** los agregados son `HarvestBatch` y `QualityCertificate`, que heredan de `AggregateRoot`. `HarvestSample` representa la muestra y se expone mediante la propiedad calculada `RepresentativeSample` del lote. Los value objects son `PotatoCaliberDistribution`, `CoffeeCuppingScores`, `Percentage` y `CertificateHash`; las enumeraciones son `CropType`, `BatchStatus`, `QualityCategory` y `CertificateStatus`. Los eventos son `DeliveredBatchWeighedEvent` y `BatchGradedEvent`. También contiene los commands, queries, las interfaces `IHarvestBatchRepository` e `IQualityCertificateRepository`, y los errores `CertificationError` y `CertificationErrors`.
* **`application`:** interfaces `IHarvestBatchCommandService`, `IQualityCertificateCommandService` e `IHarvestCertificationQueryService`, implementadas por `HarvestBatchCommandService`, `QualityCertificateCommandService` y `HarvestCertificationQueryService`. Los puertos de ACL son `IExternalFarmingService` e `IExternalProfilesService`. `BatchGradedEventHandler` obtiene el lote y asigna el puntaje y la categoría de calidad antes de guardar los cambios de la calificación. `PublicTraceability` es el modelo de lectura de la verificación pública y `FieldOrigin` contiene los datos de origen. `CertificationResults` centraliza el guardado mediante `IUnitOfWork` y la construcción de `Result<T>`.
* **`infrastructure`:** `ExternalFarmingService` y `ExternalProfilesService` implementan los puertos de ACL. `CertificateSeal` calcula el hash SHA-256 del certificado y `CertificatePdf` genera el PDF con PDFsharp y el código QR con QRCoder. `HarvestBatchRepository` y `QualityCertificateRepository` implementan la persistencia con Entity Framework Core y `AppDbContext`. `ModelBuilderExtensions` configura el mapeo de los agregados.
* **`interfaces`:** controllers `HarvestBatchesController`, `QualityCertificatesController` y `PublicTraceabilityController`. Las operaciones específicas se exponen mediante `HarvestBatchWeightsController`, `HarvestBatchSamplesController`, `HarvestBatchPotatoCalibersController`, `HarvestBatchCoffeeCuppingsController`, `HarvestBatchQualityCertificatesController`, `QualityCertificateRevocationsController` y `QualityCertificateDocumentsController`. `CertificationAccess` valida la gestión del directivo, la pertenencia de la parcela al socio y el acceso de lectura del productor. Los resources y assemblers transforman las solicitudes y respuestas; `CertificationActionResultAssembler` utiliza `ProblemDetailsFactory` para responder los errores.

**Relaciones principales:**

* `HarvestBatch` y `QualityCertificate` --|> `AggregateRoot`.
* `HarvestBatch` ..> `DeliveredBatchWeighedEvent` y `BatchGradedEvent` (*registers*); `BatchGradedEventHandler` ..> `BatchGradedEvent` (*handles*) y --> `IHarvestBatchRepository`.
* `ExternalFarmingService` ..|> `IExternalFarmingService` y --> `IFieldPlotFacade`; `ExternalProfilesService` ..|> `IExternalProfilesService` y --> `IProfilesContextFacade`: consultan el origen y propietario de la parcela, la cooperativa y sus socios activos.
* `QualityCertificateCommandService` --> `CertificateSeal`: calcula el hash al emitir el certificado, registra el certificado y marca el lote como certificado.
* `CoffeeCuppingScores` *-- `Percentage`: contiene los puntajes validados. `PotatoCaliberDistribution` utiliza `Percentage` para validar los porcentajes y comprueba que los calibres sumen 100.
* `QualityCertificateDocumentsController` --> `CertificatePdf`: entrega el PDF de un certificado activo al usuario autorizado. El QR incluye el número y el hash en el enlace al endpoint público de verificación.
* `PublicTraceabilityController` --> `IHarvestCertificationQueryService`: verifica el certificado mediante su número y hash, sin requerir autenticación JWT.

## 4.8. Database Design

El diseño relacional de SumaqAgro se deriva de las entidades de dominio de `SumaqAgro.Platform`, mapeadas mediante **Entity Framework Core 10** en el backend desarrollado con **C# 14 y ASP.NET Core 10**. La sección 4.6 presenta los bounded contexts y la sección 4.7 describe sus clases. Cada contexto define sus configuraciones de persistencia y `AppDbContext` integra el modelo relacional.

El modelo contiene **26 tablas funcionales distribuidas en seis bounded contexts**:

| Bounded context | Cantidad de tablas |
|---|---:|
| Identity and Access Management | 4 |
| Profiles | 6 |
| Subscriptions and Payments | 3 |
| Field Management | 4 |
| Crop Health | 7 |
| Harvest Certification | 2 |
| **Total** | **26** |

La persistencia utiliza **MySQL**. Las migraciones declaran el juego de caracteres `utf8mb4`. Entity Framework Core administra adicionalmente la tabla técnica `__EFMigrationsHistory`, que no forma parte de las 26 tablas funcionales.

La conexión se configura mediante `ConnectionStrings:DefaultConnection`, que también puede establecerse con la variable de entorno `ConnectionStrings__DefaultConnection`. El método `UseSnakeCaseNamingConvention` convierte los nombres de las tablas a plural y *snake_case*, y adapta los nombres de columnas, claves e índices.

Los identificadores numéricos generados al insertar se representan con columnas autoincrementales. También existen claves basadas en códigos o cadenas: `plans.code`, `payments.reference` y `password_reset_tokens.digest`. La tabla `user_roles` utiliza una clave primaria compuesta.

La auditoría se aplica a las entidades que implementan `IAuditableEntity`, mediante `AuditableEntityInterceptor`. En el modelo actual, las columnas `created_at` y `updated_at` aparecen en cinco tablas: `users`, `profiles`, `cooperatives`, `agronomist_assignments` y `subscriptions`. Su nulabilidad depende del mapeo; en `users`, ambas admiten `NULL`.

Los *value objects* se representan mediante conversiones, columnas del agregado o tipos propios de EF Core mapeados dentro de la misma tabla. Por ejemplo, `field_plots.boundary` se almacena como `LONGTEXT` y `expense_entries.unit_price` como `DECIMAL(12,2)`. Los estados y tipos se almacenan según la configuración de cada propiedad; `roles.name`, por ejemplo, convierte la enumeración de C# a `VARCHAR(32)`.

La evolución del esquema se gestiona con **migraciones de Entity Framework Core**. Al iniciar la aplicación se ejecuta `Database.MigrateAsync()` en desarrollo o cuando se habilita `Database:ApplyMigrations`, siempre que exista una cadena de conexión configurada.

### 4.8.1. Database Diagrams

Los diagramas entidad–relación se expresan en **Mermaid**, mediante *Diagrams as Code*. Las etiquetas **FK** indican claves foráneas declaradas en el modelo relacional. Las relaciones señaladas como **referencia** corresponden a identificadores o códigos sin una restricción de clave foránea entre las tablas.

**PK** indica clave primaria y **UK** indica unicidad de una columna. Las claves e índices únicos compuestos se describen mediante sus columnas participantes. La línea continua de Mermaid representa una relación identificadora y la discontinua una relación no identificadora; el tipo de línea no determina si existe una FK.

Entity Framework Core define índices mediante `HasIndex`, incluidos índices únicos y compuestos. En IAM existen índices únicos para `users.email` y `roles.name`, además de índices para `user_roles.users_id` y `password_reset_tokens.user_id`.

Las tablas siguientes describen los tipos, restricciones y nulabilidad del modelo registrado en `AppDbContextModelSnapshot.cs`, contrastado con las configuraciones y migraciones del proyecto. La estructura de una base de datos desplegada corresponde a las migraciones que se hayan aplicado en ese entorno.

#### 4.8.1.1. Identity and Access Management (IAM) Context

Este contexto guarda las cuentas de usuario, el catálogo de roles, las asignaciones de roles y los tokens de recuperación de contraseña.

```mermaid
erDiagram
    direction LR
    users {
        BIGINT id PK
        VARCHAR(254) email UK
        VARCHAR(60) password_hash
        DATETIME created_at "NULL"
        DATETIME updated_at "NULL"
    }
    roles {
        BIGINT id PK
        VARCHAR(32) name UK
    }
    user_roles {
        BIGINT roles_id PK, FK
        BIGINT users_id PK, FK
    }
    password_reset_tokens {
        VARCHAR(64) digest PK
        BIGINT user_id FK
        DATETIME(6) expires_at
        TINYINT(1) used
    }
    roles ||--o{ user_roles : "FK roles_id a id"
    users ||--o{ user_roles : "FK users_id a id"
    users ||..o{ password_reset_tokens : "FK user_id a id"
```
###### Tabla `users`

Cuentas de usuario de la plataforma. La contraseña se almacena como una huella BCrypt.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador del usuario, generado automáticamente mediante autoincremento. |
| `email` | `VARCHAR(254)` | No | **(UNIQUE)** Correo normalizado utilizado para iniciar sesión. |
| `password_hash` | `VARCHAR(60)` | No | Huella BCrypt de la contraseña. |
| `created_at` | `DATETIME` | Sí | Fecha de creación. El interceptor de auditoría la completa al agregar el usuario. |
| `updated_at` | `DATETIME` | Sí | Fecha de actualización. El interceptor la actualiza al agregar o modificar el usuario. |

La clave primaria se denomina `p_k_users`. La unicidad del correo se establece mediante el índice `i_x_users_email`.

###### Tabla `roles`

Catálogo de roles. La columna `name` almacena los valores de la enumeración C#: `Farmer`, `CooperativeDirector` y `Agronomist`. En el contrato REST se representan como `ROLE_FARMER`, `ROLE_COOPERATIVE_DIRECTOR` y `ROLE_AGRONOMIST`.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador del rol, generado automáticamente mediante autoincremento. |
| `name` | `VARCHAR(32)` | No | **(UNIQUE)** Nombre del rol, convertido a cadena mediante `HasConversion<string>()`. |

La clave primaria se denomina `p_k_roles`. El índice único `i_x_roles_name` impide repetir un nombre de rol.

###### Tabla `user_roles`

Tabla intermedia de la relación muchos a muchos entre usuarios y roles. Cada fila asigna un rol a un usuario.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `roles_id` | `BIGINT` | No | **(PK; FK → roles.id)** Rol asignado. |
| `users_id` | `BIGINT` | No | **(PK; FK → users.id)** Usuario que recibe el rol. |

La clave primaria compuesta `p_k_user_roles` tiene el orden **`(roles_id, users_id)`** y evita asignar dos veces el mismo rol al mismo usuario. El índice adicional `i_x_user_roles_users_id` facilita las consultas por usuario.

Las claves foráneas son `f_k_user_roles_roles_roles_id` y `f_k_user_roles_users_users_id`. Ambas utilizan eliminación en cascada.

###### Tabla `password_reset_tokens`

Tokens temporales de recuperación de contraseña enviados por correo. El sistema guarda la huella SHA-256 del token y controla su uso y vencimiento.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `digest` | `VARCHAR(64)` | No | **(PK)** Huella SHA-256 hexadecimal del token. El valor original no se almacena. |
| `user_id` | `BIGINT` | No | **(FK → users.id)** Usuario al que pertenece el token. |
| `expires_at` | `DATETIME(6)` | No | Fecha y hora UTC de vencimiento. |
| `used` | `TINYINT(1)` | No | Indicador booleano de consumo: `0` mientras no se utiliza y `1` después de consumirlo. |

La clave primaria se denomina `p_k_password_reset_tokens`. La columna `user_id` tiene el índice `i_x_password_reset_tokens_user_id` y la FK `f_k_password_reset_tokens__user_user_id`, con eliminación en cascada.

La propiedad `Used` está configurada como token de concurrencia mediante `IsConcurrencyToken()`. La lógica de dominio permite consumir el token solo si no se utilizó y todavía no venció.

**Relaciones principales:**

- `users` 1 — N `user_roles` N — 1 `roles`: relación muchos a muchos implementada con dos claves foráneas.
- `users` 1 — N `password_reset_tokens`: cada token pertenece a un usuario mediante una clave foránea real.
- IAM contiene **tres claves foráneas**. Todas utilizan eliminación en cascada: al borrar un usuario se eliminan sus asignaciones de roles y tokens; al borrar un rol se eliminan sus asignaciones.

#### 4.8.1.2. Profiles Context

Este contexto guarda los perfiles de usuario, las cooperativas, su padrón de socios, las invitaciones a agrónomos y las asignaciones a parcelas con su historial. Su modelo relacional contiene **seis tablas**, configuradas mediante Entity Framework Core.

```mermaid
erDiagram
    direction LR
    profiles {
        BIGINT id PK
        BIGINT user_id UK "referencia"
        VARCHAR(100) first_name
        VARCHAR(100) last_name
        VARCHAR(15) phone_number "NULL"
        LONGTEXT photo_url "NULL"
        VARCHAR(8) dni "NULL"
        VARCHAR(2) preferred_language
        DATETIME created_at "NULL"
        DATETIME updated_at "NULL"
    }
    cooperatives {
        BIGINT id PK
        VARCHAR(11) ruc UK
        VARCHAR(255) business_name
        VARCHAR(255) region
        BIGINT manager_user_id "referencia"
        VARCHAR(150) institutional_email "NULL"
        VARCHAR(150) legal_representative "NULL"
        VARCHAR(255) headquarters_address "NULL"
        VARCHAR(15) switchboard_phone "NULL"
        DATETIME created_at "NULL"
        DATETIME updated_at "NULL"
    }
    cooperative_members {
        BIGINT id PK
        BIGINT cooperative_id FK "UK compuesta cooperative_id y dni"
        VARCHAR(8) dni "UK compuesta cooperative_id y dni"
        VARCHAR(100) first_name
        VARCHAR(100) last_name
        VARCHAR(100) community
        DATE joined_at
        TINYINT(1) active
        BIGINT user_id "NULL, referencia"
    }
    agronomist_invitations {
        BIGINT id PK
        BIGINT cooperative_id FK
        VARCHAR(255) email
        VARCHAR(36) invitation_token UK
        VARCHAR(16) status
        DATETIME(6) sent_at
        BIGINT agronomist_user_id "NULL, referencia"
    }
    agronomist_assignments {
        BIGINT id PK
        BIGINT cooperative_id "referencia"
        BIGINT agronomist_user_id "referencia"
        BIGINT plot_id "referencia"
        BIGINT producer_user_id "referencia"
        DATETIME(6) assigned_at
        TINYINT(1) active
        BIGINT active_plot_id UK "NULL, calculada"
        DATETIME created_at "NULL"
        DATETIME updated_at "NULL"
    }
    assignment_histories {
        BIGINT id PK
        BIGINT assignment_id FK
        BIGINT agronomist_user_id "referencia"
        DATETIME(6) assigned_at
        DATETIME(6) ended_at
    }
    users {
        BIGINT id PK
    }
    field_plots {
        BIGINT id PK
    }
    cooperatives ||..o{ cooperative_members : "FK cooperative_id a id"
    cooperatives ||..o{ agronomist_invitations : "FK cooperative_id a id"
    agronomist_assignments ||..o{ assignment_histories : "FK assignment_id a id"
    users ||..o| profiles : "referencia user_id a id"
    users ||..o{ cooperatives : "referencia manager_user_id a id"
    users |o..o{ cooperative_members : "referencia user_id a id"
    users |o..o{ agronomist_invitations : "referencia agronomist_user_id a id"
    cooperatives ||..o{ agronomist_assignments : "referencia cooperative_id a id"
    users ||..o{ agronomist_assignments : "referencia agronomist_user_id a id"
    users ||..o{ agronomist_assignments : "referencia producer_user_id a id"
    field_plots ||..o{ agronomist_assignments : "referencia plot_id a id"
    users ||..o{ assignment_histories : "referencia agronomist_user_id a id"
```

###### Tabla `profiles`

Datos personales y de contacto del usuario. La columna `user_id` tiene un índice único y se mantiene como referencia por identificador a IAM.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `user_id` | `BIGINT` | No | **(UNIQUE; referencia → users.id, IAM)** Cuenta a la que pertenece el perfil. Solo puede existir un perfil por usuario. |
| `first_name` | `VARCHAR(100)` | No | Nombres. |
| `last_name` | `VARCHAR(100)` | No | Apellidos. |
| `phone_number` | `VARCHAR(15)` | Sí | Número de teléfono de contacto. |
| `photo_url` | `LONGTEXT` | Sí | Dirección de la imagen de perfil. |
| `dni` | `VARCHAR(8)` | Sí | DNI opcional del usuario. |
| `preferred_language` | `VARCHAR(2)` | No | Idioma preferido almacenado como cadena: `ES`, `QU` o `EN`, según `EPreferredLanguage`. |
| `created_at` | `DATETIME` | Sí | Fecha y hora de creación, gestionada por el interceptor de auditoría. |
| `updated_at` | `DATETIME` | Sí | Fecha y hora de actualización, gestionada por el interceptor de auditoría. |

El índice único es `i_x_profiles_user_id`. El value object `PersonName` se mapea mediante `OwnsOne` en las columnas `first_name` y `last_name` de esta misma tabla.

###### Tabla `cooperatives`

Cooperativas registradas, identificadas mediante un RUC único.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `ruc` | `VARCHAR(11)` | No | **(UNIQUE)** RUC de la cooperativa. |
| `business_name` | `VARCHAR(255)` | No | Razón social de la cooperativa. |
| `region` | `VARCHAR(255)` | No | Región donde opera la cooperativa. |
| `manager_user_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Directivo que administra la cooperativa. |
| `institutional_email` | `VARCHAR(150)` | Sí | Correo institucional. |
| `legal_representative` | `VARCHAR(150)` | Sí | Representante legal. |
| `headquarters_address` | `VARCHAR(255)` | Sí | Dirección de la sede. |
| `switchboard_phone` | `VARCHAR(15)` | Sí | Teléfono central. |
| `created_at` | `DATETIME` | Sí | Fecha y hora de creación, gestionada por el interceptor de auditoría. |
| `updated_at` | `DATETIME` | Sí | Fecha y hora de actualización, gestionada por el interceptor de auditoría. |

El índice único `i_x_cooperatives_ruc` impide repetir un RUC.

###### Tabla `cooperative_members`

Padrón de socios. El DNI es único dentro de cada cooperativa.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `cooperative_id` | `BIGINT` | No | **(FK → cooperatives.id)** Cooperativa del socio. Participa en la unicidad compuesta con `dni`. |
| `dni` | `VARCHAR(8)` | No | DNI del socio. Participa en la unicidad compuesta con `cooperative_id`. |
| `first_name` | `VARCHAR(100)` | No | Nombres. |
| `last_name` | `VARCHAR(100)` | No | Apellidos. |
| `community` | `VARCHAR(100)` | No | Comunidad o caserío del socio. |
| `joined_at` | `DATE` | No | Fecha de incorporación al padrón. |
| `active` | `TINYINT(1)` | No | Indicador booleano de socio activo. Tiene valor predeterminado `1` en el esquema. |
| `user_id` | `BIGINT` | Sí | **(referencia → users.id, IAM)** Cuenta del productor vinculada al socio, cuando existe. |

El índice único compuesto `i_x_cooperative_members_cooperative_id_dni` tiene el orden `(cooperative_id, dni)`. También existe `i_x_cooperative_members_user_id`.

La FK `f_k_cooperative_members_cooperatives_cooperative_id` utiliza eliminación en cascada. `PersonName` se almacena en las columnas de nombre de esta tabla.

###### Tabla `agronomist_invitations`

Invitaciones enviadas a los agrónomos y su estado de aceptación.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `cooperative_id` | `BIGINT` | No | **(FK → cooperatives.id)** Cooperativa que envía la invitación. |
| `email` | `VARCHAR(255)` | No | Correo del agrónomo invitado. |
| `invitation_token` | `VARCHAR(36)` | No | **(UNIQUE)** Token utilizado en el enlace de invitación. |
| `status` | `VARCHAR(16)` | No | Estado almacenado como cadena: `PENDING`, `ACCEPTED` o `EXPIRED`. |
| `sent_at` | `DATETIME(6)` | No | Fecha y hora de envío de la invitación. |
| `agronomist_user_id` | `BIGINT` | Sí | **(referencia → users.id, IAM)** Cuenta del agrónomo vinculada al aceptar la invitación. |

Existen el índice `i_x_agronomist_invitations_cooperative_id` y el índice único `i_x_agronomist_invitations_invitation_token`.

La FK `f_k_agronomist_invitations_cooperatives_cooperative_id` utiliza eliminación en cascada.

###### Tabla `agronomist_assignments`

Asignaciones de agrónomos a parcelas y datos de su vigencia.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `cooperative_id` | `BIGINT` | No | **(referencia → cooperatives.id)** Cooperativa de la asignación. |
| `agronomist_user_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Agrónomo asignado. También actúa como token de concurrencia. |
| `plot_id` | `BIGINT` | No | **(referencia → field_plots.id, Field Management)** Parcela atendida. |
| `producer_user_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Productor propietario de la parcela. |
| `assigned_at` | `DATETIME(6)` | No | Fecha y hora de inicio de la asignación vigente. |
| `active` | `TINYINT(1)` | No | Indicador booleano de asignación activa. |
| `active_plot_id` | `BIGINT` | Sí | **(UNIQUE; calculada)** Contiene `plot_id` cuando `active` es verdadero; en otro caso contiene `NULL`. |
| `created_at` | `DATETIME` | Sí | Fecha y hora de creación, gestionada por el interceptor de auditoría. |
| `updated_at` | `DATETIME` | Sí | Fecha y hora de actualización, gestionada por el interceptor de auditoría. |

La columna `active_plot_id` es calculada y almacenada con la expresión:

`CASE WHEN active THEN plot_id ELSE NULL END`

Su índice único `i_x_agronomist_assignments_active_plot_id` permite una sola asignación activa por parcela. También existe `i_x_agronomist_assignments_cooperative_id`.

La propiedad `AgronomistUserId` está configurada con `IsConcurrencyToken()`.

###### Tabla `assignment_histories`

Periodos anteriores de atención de una asignación. La reasignación agrega el agrónomo anterior y las fechas de inicio y finalización.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `assignment_id` | `BIGINT` | No | **(FK → agronomist_assignments.id)** Asignación a la que pertenece el registro. |
| `agronomist_user_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Agrónomo anterior. |
| `assigned_at` | `DATETIME(6)` | No | Fecha y hora en que comenzó el periodo de atención. |
| `ended_at` | `DATETIME(6)` | No | Fecha y hora en que terminó el periodo de atención. |

La colección `History` se mapea mediante `OwnsMany`. EF Core define la propiedad sombra `Id` como clave primaria autoincremental y `AssignmentId` como clave foránea.

El índice es `i_x_assignment_histories_assignment_id`; la FK `f_k_assignment_histories_agronomist_assignments_assignment_id` utiliza eliminación en cascada.

**Relaciones principales:**

- `cooperatives` 1 — N `cooperative_members` y `agronomist_invitations`: relaciones mediante claves foráneas reales.
- `agronomist_assignments` 1 — N `assignment_histories`: el historial pertenece a la asignación y se elimina con ella.
- `profiles.user_id`, `cooperatives.manager_user_id`, los identificadores de usuarios de las demás tablas y `agronomist_assignments.plot_id` se mantienen como referencias por identidad, sin FK hacia IAM o Field Management.
- `agronomist_assignments.cooperative_id` es una referencia por identificador a `cooperatives`, sin FK declarada.
- El contexto tiene **tres claves foráneas entre tablas**, todas con eliminación en cascada. Los mapeos `OwnsOne` de los nombres comparten la tabla de su propietario.
 **Auditoría y tipos:** `profiles`, `cooperatives` y `agronomist_assignments` contienen `created_at` y `updated_at` de tipo `DATETIME`, ambas anulables. Los indicadores booleanos se almacenan como `TINYINT(1)` y las enumeraciones de idioma y estado de invitación se convierten a cadenas. Los tipos y la nulabilidad corresponden al modelo de `AppDbContextModelSnapshot.cs`.

#### 4.8.1.3. Subscriptions and Payments Context

Este contexto guarda el catálogo de planes, la suscripción de cada usuario y los intentos de pago, incluidos los realizados con Mercado Pago Checkout Pro. El modelo relacional contiene **tres tablas**, configuradas mediante Entity Framework Core.

```mermaid
erDiagram
    direction LR
    plans {
        VARCHAR(32) code PK
        DECIMAL monthly_price "DECIMAL(10,2)"
        DECIMAL annual_price "DECIMAL(10,2)"
        INT registered_plot_limit
        INT producer_limit
        INT supervised_plot_limit
    }
    subscriptions {
        BIGINT id PK
        BIGINT user_id UK "referencia"
        VARCHAR(32) plan_code FK
        VARCHAR(16) billing_cycle
        VARCHAR(16) status
        DATE start_date
        DATE end_date
        DATETIME created_at "NULL"
        DATETIME updated_at "NULL"
    }
    payments {
        VARCHAR(41) reference PK
        BIGINT user_id "referencia"
        BIGINT subscription_id FK "NULL"
        VARCHAR(32) plan_code FK
        VARCHAR(16) billing_cycle
        DECIMAL amount "DECIMAL(10,2)"
        VARCHAR(16) status
        DATETIME(6) attempted_at
        VARCHAR(40) provider_payment_id "NULL"
    }
    users {
        BIGINT id PK
    }
    users ||..o| subscriptions : "referencia user_id a id"
    plans ||..o{ subscriptions : "FK plan_code a code"
    users ||..o{ payments : "referencia user_id a id"
    subscriptions |o..o{ payments : "FK subscription_id a id"
    plans ||..o{ payments : "FK plan_code a code"
```

###### Tabla `plans`

Catálogo de planes Semilla, Cooperativa Pro y Asesor Técnico, con sus precios y límites. La clave primaria es el código del plan.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `code` | `VARCHAR(32)` | No | **(PK)** Código del plan: `SEED`, `COOPERATIVE_PRO` o `TECHNICAL_ADVISOR`. |
| `monthly_price` | `DECIMAL(10,2)` | No | Precio mensual del plan, en soles (PEN). |
| `annual_price` | `DECIMAL(10,2)` | No | Precio anual del plan, en soles (PEN). |
| `registered_plot_limit` | `INT` | No | Cantidad máxima de parcelas que permite registrar el plan. |
| `producer_limit` | `INT` | No | Cantidad máxima de productores o socios permitidos por el plan. |
| `supervised_plot_limit` | `INT` | No | Cantidad máxima de parcelas que permite supervisar el plan del asesor. |

La clave primaria se denomina `p_k_plans`. El catálogo se identifica directamente mediante `code` y es referenciado por las columnas `plan_code` de las otras dos tablas.

###### Tabla `subscriptions`

Suscripción de cada usuario, con su plan, estado y periodo contratado. El índice único de `user_id` permite mantener una sola fila de suscripción por usuario, incluso cuando cambia su estado o se renueva.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador de la suscripción, generado automáticamente mediante autoincremento. |
| `user_id` | `BIGINT` | No | **(UNIQUE; referencia → users.id, IAM)** Usuario propietario de la suscripción. |
| `plan_code` | `VARCHAR(32)` | No | **(FK → plans.code)** Código del plan contratado. |
| `billing_cycle` | `VARCHAR(16)` | No | Ciclo de facturación: `MONTHLY` o `ANNUAL`. |
| `status` | `VARCHAR(16)` | No | Estado definido por `ESubscriptionStatus`: `ACTIVE`, `CANCELLED` o `EXPIRED`. |
| `start_date` | `DATE` | No | Fecha de inicio del periodo contratado. |
| `end_date` | `DATE` | No | Fecha de finalización del periodo contratado. |
| `created_at` | `DATETIME` | Sí | Fecha y hora de creación, gestionada por el interceptor de auditoría. |
| `updated_at` | `DATETIME` | Sí | Fecha y hora de actualización, gestionada por el interceptor de auditoría. |

La clave primaria es `p_k_subscriptions`. Existen el índice único `i_x_subscriptions_user_id` y el índice `i_x_subscriptions_plan_code`.

La FK `f_k_subscriptions__plan_plan_code` relaciona `plan_code` con `plans.code` y utiliza eliminación en cascada. `user_id` se mantiene como referencia por identificador al contexto IAM.

El value object `SubscriptionPeriod` se reconstruye a partir de `start_date` y `end_date`; la propiedad `Period` está excluida del mapeo mediante `Ignore`.

###### Tabla `payments`

Intentos de pago con su referencia, importe, estado y vínculo opcional con la suscripción activada o renovada. El servidor consulta el pago en Mercado Pago antes de confirmar su resultado.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `reference` | `VARCHAR(41)` | No | **(PK)** Referencia propia del intento de pago utilizada para identificarlo y relacionarlo con la respuesta del proveedor. |
| `user_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Usuario que realiza el pago. |
| `subscription_id` | `BIGINT` | Sí | **(FK → subscriptions.id)** Suscripción que el pago activó o renovó. |
| `plan_code` | `VARCHAR(32)` | No | **(FK → plans.code)** Código del plan que se paga. |
| `billing_cycle` | `VARCHAR(16)` | No | Ciclo de facturación: `MONTHLY` o `ANNUAL`. |
| `amount` | `DECIMAL(10,2)` | No | Importe del intento de pago, en soles (PEN). |
| `status` | `VARCHAR(16)` | No | Estado definido por `EPaymentStatus`: `PENDING`, `COMPLETED` o `REJECTED`. |
| `attempted_at` | `DATETIME(6)` | No | Fecha y hora en que se inició el intento de pago. |
| `provider_payment_id` | `VARCHAR(40)` | Sí | Identificador del pago recibido del proveedor, cuando existe. |

La clave primaria es `p_k_payments`. Existen los índices `i_x_payments_user_id`, `i_x_payments_plan_code`, `i_x_payments_subscription_id` e `i_x_payments_provider_payment_id`. El índice del identificador del proveedor no es único.

La FK `f_k_payments__plan_plan_code` relaciona el pago con `plans.code` y utiliza eliminación en cascada. La FK `f_k_payments_subscriptions_subscription_id` relaciona el pago con `subscriptions.id` y se declara sin eliminación en cascada en la migración.

La propiedad `Currency` devuelve `PEN` desde el dominio y está excluida del mapeo. La moneda se valida durante la confirmación del pago y no ocupa una columna en esta tabla.

**Relaciones principales:**

- `plans` 1 — N `subscriptions`: relación mediante la FK `subscriptions.plan_code` → `plans.code`.
- `plans` 1 — N `payments`: relación mediante la FK `payments.plan_code` → `plans.code`.
- `subscriptions` 1 — N `payments`: cada pago puede vincularse a una suscripción mediante `subscription_id`, que admite `NULL`.
- `subscriptions.user_id` y `payments.user_id` → `users.id`: referencias por identificador al contexto IAM, sin claves foráneas hacia ese contexto.
- El contexto contiene **tres claves foráneas reales**.

**Auditoría y tipos:** únicamente `subscriptions` contiene `created_at` y `updated_at`, ambas anulables. Los códigos, ciclos de facturación y estados se convierten a cadenas mediante el mapeo de EF Core. Los tipos y la nulabilidad corresponden a `AppDbContextModelSnapshot.cs`.

#### 4.8.1.4. Field Management Context

Este contexto (`Farming` en el backend) guarda las parcelas con su polígono GPS, las campañas agrícolas, el libro de costos de cada campaña y sus gastos. El modelo activo de Entity Framework Core contiene **cuatro tablas**.

```mermaid
erDiagram
    direction LR
    field_plots {
        BIGINT id PK
        BIGINT owner_user_id "referencia, UK compuesta owner_user_id y name"
        BIGINT cooperative_id "NULL, referencia"
        BIGINT cooperative_member_id "NULL, referencia"
        VARCHAR(100) name "UK compuesta owner_user_id y name"
        VARCHAR(150) region
        LONGTEXT status
        DECIMAL area_hectares "DECIMAL(10,2)"
        LONGTEXT agro_monitoring_polygon_id "NULL"
        LONGTEXT boundary "NULL"
        DECIMAL ph "DECIMAL(4,2), NULL"
        VARCHAR(16) texture "NULL"
        DECIMAL organic_matter_percentage "DECIMAL(5,2), NULL"
        DATE recorded_at "NULL"
    }
    crop_campaigns {
        BIGINT id PK
        BIGINT field_plot_id FK
        LONGTEXT season
        LONGTEXT crop_type
        LONGTEXT seed_variety
        TINYINT(1) custom_seed_variety
        DATE sowing_date "NULL"
        VARCHAR(16) status
        BIGINT active_field_plot_id UK "NULL, calculada"
    }
    campaign_ledgers {
        BIGINT id PK
        BIGINT crop_campaign_id FK, UK
        VARCHAR(20) yield_unit
        DECIMAL expected_yield "DECIMAL(12,2)"
        DECIMAL actual_yield "DECIMAL(12,2), NULL"
        TINYINT(1) frozen
        VARCHAR(3) currency
        CHAR(36) version
    }
    expense_entries {
        BIGINT id PK
        BIGINT campaign_ledger_id FK
        VARCHAR(20) category
        VARCHAR(120) description
        DECIMAL quantity "DECIMAL(12,2)"
        DECIMAL unit_price "DECIMAL(12,2)"
        DATE expense_date
        LONGTEXT notes "NULL"
        VARCHAR(64) client_sync_id "NULL"
    }
    users {
        BIGINT id PK
    }
    cooperatives {
        BIGINT id PK
    }
    cooperative_members {
        BIGINT id PK
    }
    field_plots ||..o{ crop_campaigns : "FK field_plot_id a id"
    crop_campaigns ||..o| campaign_ledgers : "FK crop_campaign_id a id"
    campaign_ledgers ||..o{ expense_entries : "FK campaign_ledger_id a id"
    users ||..o{ field_plots : "referencia owner_user_id a id"
    cooperatives |o..o{ field_plots : "referencia cooperative_id a id"
    cooperative_members |o..o{ field_plots : "referencia cooperative_member_id a id"
```

###### Tabla `field_plots`

Parcelas registradas con sus referencias de propietario y cooperativa, polígono y análisis inicial de suelo.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `owner_user_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Productor propietario de la parcela. Participa en la unicidad compuesta con `name`. |
| `cooperative_id` | `BIGINT` | Sí | **(referencia → cooperatives.id, Profiles)** Cooperativa vinculada a la parcela, cuando corresponde. |
| `cooperative_member_id` | `BIGINT` | Sí | **(referencia → cooperative_members.id, Profiles)** Socio vinculado a la parcela, cuando corresponde. |
| `name` | `VARCHAR(100)` | No | Nombre de la parcela. Participa en la unicidad compuesta con `owner_user_id`. |
| `region` | `VARCHAR(150)` | No | Región donde se ubica la parcela. |
| `status` | `LONGTEXT` | No | Estado de la parcela: `WITHOUT_POLYGON` o `ACTIVE_MONITORING`. |
| `area_hectares` | `DECIMAL(10,2)` | No | Área de la parcela en hectáreas; se actualiza al delimitar su polígono. |
| `agro_monitoring_polygon_id` | `LONGTEXT` | Sí | Identificador del polígono registrado en AgroMonitoring. Se utiliza como token de concurrencia. |
| `boundary` | `LONGTEXT` | Sí | Arreglo de coordenadas del polígono, serializado como JSON mediante `System.Text.Json`. |
| `ph` | `DECIMAL(4,2)` | Sí | pH registrado en el análisis de suelo. |
| `texture` | `VARCHAR(16)` | Sí | Textura del suelo: `SANDY`, `LOAMY`, `CLAY`, `SILTY`, `SANDY_LOAM` o `CLAY_LOAM`. |
| `organic_matter_percentage` | `DECIMAL(5,2)` | Sí | Porcentaje de materia orgánica del suelo. |
| `recorded_at` | `DATE` | Sí | Fecha del análisis de suelo. |

El índice único compuesto `i_x_field_plots_owner_user_id_name` tiene el orden `(owner_user_id, name)` y evita repetir un nombre dentro de las parcelas del mismo productor.

El value object `SoilBaseline` se mapea mediante `OwnsOne` dentro de esta tabla. Sus columnas son `ph`, `texture`, `organic_matter_percentage` y `recorded_at`; admiten `NULL` porque el análisis de suelo es opcional. Esta nulabilidad está declarada en la migración `AddFieldPlotSoilBaseline`.

El dominio exige que `cooperative_id` y `cooperative_member_id` se proporcionen juntos cuando la parcela está vinculada a una cooperativa. Estos identificadores y `owner_user_id` se mantienen como referencias por identidad.

###### Tabla `crop_campaigns`

Campañas agrícolas de cada parcela, con el cultivo, la variedad, la fecha de siembra y su estado.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `field_plot_id` | `BIGINT` | No | **(FK → field_plots.id)** Parcela donde se desarrolla la campaña. |
| `season` | `LONGTEXT` | No | Temporada agrícola, validada por el value object `CropSeason`. |
| `crop_type` | `LONGTEXT` | No | Cultivo de la campaña: `ANDEAN_POTATO` o `SPECIALTY_COFFEE`. |
| `seed_variety` | `LONGTEXT` | No | Nombre de la variedad sembrada. |
| `custom_seed_variety` | `TINYINT(1)` | No | Indicador booleano de variedad especificada como personalizada. |
| `sowing_date` | `DATE` | Sí | Fecha de siembra, cuando se ha registrado. |
| `status` | `VARCHAR(16)` | No | Estado de la campaña: `IN_PROGRESS` o `FINISHED`. También actúa como token de concurrencia. |
| `active_field_plot_id` | `BIGINT` | Sí | **(UNIQUE; calculada)** Contiene `field_plot_id` cuando la campaña está `IN_PROGRESS`; en otro caso contiene `NULL`. |

La FK `f_k_crop_campaigns__field_plot_field_plot_id` relaciona la campaña con su parcela y utiliza eliminación en cascada. Existe el índice `i_x_crop_campaigns_field_plot_id`.

La columna `active_field_plot_id` es calculada y almacenada mediante:

`CASE WHEN status = 'IN_PROGRESS' THEN field_plot_id ELSE NULL END`

El índice único `i_x_crop_campaigns_active_field_plot_id` permite una sola campaña en curso por parcela.

###### Tabla `campaign_ledgers`

Libro de costos de cada campaña. Se crea al iniciar la campaña y se congela al cerrarla.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `crop_campaign_id` | `BIGINT` | No | **(FK → crop_campaigns.id; UNIQUE)** Campaña a la que pertenece el libro de costos. |
| `yield_unit` | `VARCHAR(20)` | No | Unidad del rendimiento: `SACK` o `QUINTAL`. |
| `expected_yield` | `DECIMAL(12,2)` | No | Rendimiento esperado en la unidad `yield_unit`. Se inicializa en `0` hasta que se registra una estimación. |
| `actual_yield` | `DECIMAL(12,2)` | Sí | Rendimiento real, cuando se ha registrado. |
| `frozen` | `TINYINT(1)` | No | Indicador booleano de libro congelado, que impide registrar nuevos gastos o cambiar la estimación. |
| `currency` | `VARCHAR(3)` | No | Moneda del libro de costos; el dominio utiliza `PEN`. |
| `version` | `CHAR(36)` | No | Identificador GUID usado como token de concurrencia del libro. |

El índice único `i_x_campaign_ledgers_crop_campaign_id` permite un solo libro por campaña. La FK `f_k_campaign_ledgers__crop_campaign_crop_campaign_id` utiliza eliminación en cascada.

La propiedad `Version` está configurada con `IsConcurrencyToken()` y cambia al registrar gastos, estimar el rendimiento o congelar el libro.

`TotalInvestment` y `BreakevenPrice` se calculan en el dominio y están excluidos del mapeo.

###### Tabla `expense_entries`

Gastos de insumos, jornales y fletes asociados al libro de costos.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `campaign_ledger_id` | `BIGINT` | No | **(FK → campaign_ledgers.id)** Libro de costos al que pertenece el gasto. |
| `category` | `VARCHAR(20)` | No | Categoría del gasto: `INPUTS`, `LABOR` o `FREIGHT`. |
| `description` | `VARCHAR(120)` | No | Descripción del gasto. |
| `quantity` | `DECIMAL(12,2)` | No | Cantidad del insumo, jornal o servicio registrado. |
| `unit_price` | `DECIMAL(12,2)` | No | Importe del precio unitario. El dominio lo valida y redondea mediante `Money`. |
| `expense_date` | `DATE` | No | Fecha en que se realizó el gasto. |
| `notes` | `LONGTEXT` | Sí | Notas adicionales del gasto. |
| `client_sync_id` | `VARCHAR(64)` | Sí | Identificador del cliente que permite reconocer un gasto al sincronizarlo y evitar duplicados en el agregado. |

El índice `i_x_expense_entries_campaign_ledger_id` facilita las consultas por libro. La FK `f_k_expense_entries_campaign_ledgers_campaign_ledger_id` utiliza eliminación en cascada.

La deduplicación por `client_sync_id` se realiza en la lógica de `CampaignLedger.Record`, dentro del libro. Este campo no tiene un índice único declarado.

La propiedad calculada `Total` está excluida del mapeo; la moneda se mantiene en `campaign_ledgers.currency`.

**Relaciones principales:**

- `field_plots` 1 — N `crop_campaigns`: FK `crop_campaigns.field_plot_id` → `field_plots.id`.
- `crop_campaigns` 1 — 0..1 `campaign_ledgers`: FK única `campaign_ledgers.crop_campaign_id` → `crop_campaigns.id`.
- `campaign_ledgers` 1 — N `expense_entries`: FK `expense_entries.campaign_ledger_id` → `campaign_ledgers.id`.
- `field_plots.owner_user_id` → `users.id` (IAM); `cooperative_id` → `cooperatives.id` y `cooperative_member_id` → `cooperative_members.id` (Profiles): referencias por identificador, sin claves foráneas hacia esos contextos.
- El contexto contiene **tres claves foráneas entre tablas**, todas con eliminación en cascada.
- El polígono se conserva como JSON en `field_plots.boundary` y el análisis de suelo comparte la misma tabla de la parcela.
**Auditoría y tipos:** las cuatro tablas activas de este contexto no incluyen `created_at` ni `updated_at` en el modelo actual. Los estados y tipos se almacenan como cadenas, los indicadores booleanos como `TINYINT(1)` y los importes y rendimientos como `DECIMAL`. Los tipos y restricciones corresponden a `AppDbContextModelSnapshot.cs` y las migraciones del proyecto.

#### 4.8.1.5. Crop Health Context

Este contexto (`Crop` en el backend) guarda las observaciones satelitales, los pronósticos meteorológicos, las alertas agroclimáticas, los boletines regionales y la asesoría técnica: reportes de plagas, inspecciones de campo y recetas. El modelo activo de Entity Framework Core contiene **siete tablas**.

```mermaid
erDiagram
    direction LR
    satellite_observations {
        BIGINT id PK
        BIGINT plot_id "referencia"
        DATETIME captured_at
        LONGTEXT source
        DOUBLE ndvi_mean "NULL"
        DOUBLE ndwi_mean "NULL"
        DOUBLE cloud_coverage_percent
        DOUBLE surface_temp_kelvin "NULL"
        VARCHAR(64) import_key UK "NULL"
    }
    climate_forecasts {
        BIGINT id PK
        VARCHAR(255) region
        DOUBLE temperature_celsius
        DOUBLE rain_chance
        DATETIME forecast_date
        LONGTEXT source
    }
    agroclimatic_alerts {
        BIGINT id PK
        LONGTEXT title
        LONGTEXT description
        LONGTEXT severity
        VARCHAR(255) region
        DATETIME issued_at
        LONGTEXT source
    }
    regional_bulletins {
        BIGINT id PK
        BIGINT agronomist_id "referencia"
        VARCHAR(255) region
        LONGTEXT title
        LONGTEXT content "NULL"
        DATETIME published_at
    }
    pest_reports {
        BIGINT id PK
        BIGINT plot_id "referencia"
        BIGINT reporter_id "referencia"
        LONGTEXT description
        LONGTEXT severity
        VARCHAR(16) status
    }
    field_inspections {
        BIGINT id PK
        BIGINT pest_report_id UK "referencia"
        BIGINT plot_id "referencia"
        BIGINT agronomist_id "referencia"
        DATETIME scheduled_at
        VARCHAR(16) status
        LONGTEXT findings "NULL"
        DATETIME completed_at "NULL"
    }
    technical_prescriptions {
        BIGINT id PK
        BIGINT pest_report_id UK "referencia"
        BIGINT plot_id "referencia"
        BIGINT agronomist_id "referencia"
        LONGTEXT product
        LONGTEXT dosage
        LONGTEXT instructions
        DATE application_date
        VARCHAR(16) status
        DATETIME applied_at "NULL"
    }
    field_plots {
        BIGINT id PK
    }
    users {
        BIGINT id PK
    }
    field_plots ||..o{ satellite_observations : "referencia plot_id a id"
    users ||..o{ regional_bulletins : "referencia agronomist_id a id"
    field_plots ||..o{ pest_reports : "referencia plot_id a id"
    users ||..o{ pest_reports : "referencia reporter_id a id"
    pest_reports ||..o| field_inspections : "referencia pest_report_id a id"
    field_plots ||..o{ field_inspections : "referencia plot_id a id"
    users ||..o{ field_inspections : "referencia agronomist_id a id"
    pest_reports ||..o| technical_prescriptions : "referencia pest_report_id a id"
    field_plots ||..o{ technical_prescriptions : "referencia plot_id a id"
    users ||..o{ technical_prescriptions : "referencia agronomist_id a id"
```

###### Tabla `satellite_observations`

Observaciones satelitales con sus índices NDVI y NDWI, cobertura de nubes y temperatura disponible. Esta tabla conserva los datos de la observación.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `plot_id` | `BIGINT` | No | **(referencia → field_plots.id, Field Management)** Parcela observada. |
| `captured_at` | `DATETIME` | No | Fecha y hora de captura de la observación. |
| `source` | `LONGTEXT` | No | Fuente de origen de la observación satelital. |
| `ndvi_mean` | `DOUBLE` | Sí | Valor promedio del índice de vegetación NDVI. |
| `ndwi_mean` | `DOUBLE` | Sí | Valor promedio del índice de agua NDWI. |
| `cloud_coverage_percent` | `DOUBLE` | No | Porcentaje de cobertura de nubes. |
| `surface_temp_kelvin` | `DOUBLE` | Sí | Temperatura de la superficie, en kelvin, cuando está disponible. |
| `import_key` | `VARCHAR(64)` | Sí | **(UNIQUE)** Clave de importación para evitar registrar repetidamente la misma observación cuando se informa. |

Existen el índice único `i_x_satellite_observations_import_key` y el índice compuesto `i_x_satellite_observations_plot_id_captured_at`, con orden `(plot_id, captured_at)`.

`import_key` admite `NULL`; su unicidad se aplica a las claves informadas.

###### Tabla `climate_forecasts`

Pronósticos meteorológicos asociados a una región, incluidos los importados desde AgroMonitoring.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `region` | `VARCHAR(255)` | No | Región a la que corresponde el pronóstico. |
| `temperature_celsius` | `DOUBLE` | No | Temperatura prevista, en grados Celsius. |
| `rain_chance` | `DOUBLE` | No | Valor porcentual de lluvia asociado al pronóstico. |
| `forecast_date` | `DATETIME` | No | Fecha y hora que identifica el periodo pronosticado. |
| `source` | `LONGTEXT` | No | Fuente del pronóstico. |

El índice compuesto `i_x_climate_forecasts_region_forecast_date` tiene el orden `(region, forecast_date)` y facilita las consultas de pronósticos por región y fecha.

###### Tabla `agroclimatic_alerts`

Alertas agroclimáticas por región. Las de gravedad `HIGH` o `CRITICAL` programan su envío por correo después del commit, cuando el servicio de correo está habilitado.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `title` | `LONGTEXT` | No | Título de la alerta. |
| `description` | `LONGTEXT` | No | Descripción de la situación agroclimática. |
| `severity` | `LONGTEXT` | No | Gravedad: `LOW`, `MEDIUM`, `HIGH` o `CRITICAL`. |
| `region` | `VARCHAR(255)` | No | Región afectada. |
| `issued_at` | `DATETIME` | No | Fecha y hora de emisión de la alerta. |
| `source` | `LONGTEXT` | No | Fuente de la alerta. |

El índice compuesto `i_x_agroclimatic_alerts_region_issued_at` tiene el orden `(region, issued_at)`.

###### Tabla `regional_bulletins`

Boletines preventivos publicados por los agrónomos para una región.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `agronomist_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Agrónomo que publica el boletín. |
| `region` | `VARCHAR(255)` | No | Región destinataria. |
| `title` | `LONGTEXT` | No | Título del boletín. |
| `content` | `LONGTEXT` | Sí | Contenido del boletín. Es opcional en el modelo. |
| `published_at` | `DATETIME` | No | Fecha y hora de publicación. |

El índice compuesto `i_x_regional_bulletins_region_published_at` tiene el orden `(region, published_at)`.

La nulabilidad de `content` está declarada en la migración `CropParityAlignment`.

###### Tabla `pest_reports`

Reportes de plagas presentados por los productores sobre sus parcelas.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `plot_id` | `BIGINT` | No | **(referencia → field_plots.id, Field Management)** Parcela afectada. |
| `reporter_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Productor que presenta el reporte. |
| `description` | `LONGTEXT` | No | Descripción de lo observado en la parcela. |
| `severity` | `LONGTEXT` | No | Gravedad: `LOW`, `MEDIUM`, `HIGH` o `SEVERE`. |
| `status` | `VARCHAR(16)` | No | Estado del reporte: `PENDING`, `INSPECTED` o `RESOLVED`. |

Existe el índice `i_x_pest_reports_plot_id`.

La propiedad `Status` está configurada como token de concurrencia mediante `IsConcurrencyToken()`.

###### Tabla `field_inspections`

Inspecciones de campo programadas a partir de un reporte de plaga. El índice único de `pest_report_id` permite como máximo una por reporte.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `pest_report_id` | `BIGINT` | No | **(UNIQUE; referencia → pest_reports.id)** Reporte que origina la inspección. Permite como máximo una inspección por reporte. |
| `plot_id` | `BIGINT` | No | **(referencia → field_plots.id, Field Management)** Parcela inspeccionada. |
| `agronomist_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Agrónomo responsable. |
| `scheduled_at` | `DATETIME` | No | Fecha y hora programada para la inspección. |
| `status` | `VARCHAR(16)` | No | Estado de la inspección: `SCHEDULED` o `COMPLETED`. |
| `findings` | `LONGTEXT` | Sí | Hallazgos registrados al completar la inspección. |
| `completed_at` | `DATETIME` | Sí | Fecha y hora de finalización, cuando se ha completado la inspección. |

Existen el índice único `i_x_field_inspections_pest_report_id` y el índice `i_x_field_inspections_plot_id`.

`Status` está configurado como token de concurrencia. La relación con el reporte se mantiene por identificador, sin FK.

###### Tabla `technical_prescriptions`

Recetas técnicas emitidas para tratar un reporte de plaga. El índice único de `pest_report_id` permite como máximo una por reporte.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `pest_report_id` | `BIGINT` | No | **(UNIQUE; referencia → pest_reports.id)** Reporte tratado. Permite como máximo una receta por reporte. |
| `plot_id` | `BIGINT` | No | **(referencia → field_plots.id, Field Management)** Parcela tratada. |
| `agronomist_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Agrónomo que emite la receta. |
| `product` | `LONGTEXT` | No | Producto recomendado. |
| `dosage` | `LONGTEXT` | No | Dosis recomendada. |
| `instructions` | `LONGTEXT` | No | Instrucciones de aplicación. |
| `application_date` | `DATE` | No | Fecha prevista para aplicar el tratamiento. |
| `status` | `VARCHAR(16)` | No | Estado de la receta: `ISSUED` o `APPLIED`. |
| `applied_at` | `DATETIME` | Sí | Fecha y hora en que se registró la aplicación, cuando corresponde. |

Existen el índice único `i_x_technical_prescriptions_pest_report_id` y el índice `i_x_technical_prescriptions_plot_id`.

`Status` está configurado como token de concurrencia. La relación con el reporte se mantiene por identificador, sin FK.

**Relaciones principales:**

- Las siete tablas de este contexto se relacionan por identificador y **no declaran claves foráneas** en el modelo actual.
- `pest_reports` 1 — 0..1 `field_inspections` y 1 — 0..1 `technical_prescriptions`: `pest_report_id` tiene un índice único en cada tabla dependiente.
- `plot_id` → `field_plots.id` (Field Management); `reporter_id` y `agronomist_id` → `users.id` (IAM): referencias por identidad.
- Las alertas, los pronósticos y los boletines se consultan por región; no contienen una columna `plot_id`.

**Auditoría y tipos:** estas siete tablas no incluyen `created_at` ni `updated_at` en el modelo actual. Los índices satelitales y valores meteorológicos se almacenan como `DOUBLE`; las severidades y estados como cadenas; las fechas y horas como `DATETIME`, y la fecha de aplicación de la receta como `DATE`. Los tipos, índices y nulabilidad corresponden a `AppDbContextModelSnapshot.cs` y las migraciones del proyecto.

#### 4.8.1.6. Harvest Certification Context

Este contexto (`Certification` en el backend) guarda los lotes recibidos en el acopio, su pesaje, muestra y calificación de calidad, y los certificados que pueden verificarse mediante código QR. El modelo activo de Entity Framework Core contiene **dos tablas**.

```mermaid
erDiagram
    direction LR
    harvest_batches {
        BIGINT id PK
        VARCHAR(40) batch_code UK
        BIGINT cooperative_id "referencia"
        BIGINT member_id "referencia"
        BIGINT plot_id "referencia"
        LONGTEXT crop_type
        DATE harvested_on
        DATETIME registered_at
        LONGTEXT status
        DECIMAL net_weight_kg "DECIMAL(12,3), NULL"
        VARCHAR(40) sample_identifier "NULL"
        DECIMAL sample_weight_kg "DECIMAL(12,3), NULL"
        DECIMAL first_caliber_percentage "DECIMAL(18,2), NULL"
        DECIMAL second_caliber_percentage "DECIMAL(18,2), NULL"
        DECIMAL third_caliber_percentage "DECIMAL(18,2), NULL"
        DECIMAL pest_damage_percentage "DECIMAL(18,2), NULL"
        DECIMAL coffee_cupping_score "DECIMAL(18,2), NULL"
        TINYINT(1) coffee_ferment_defect
        DECIMAL quality_score "DECIMAL(18,2), NULL"
        LONGTEXT quality_category "NULL"
    }
    quality_certificates {
        BIGINT id PK
        VARCHAR(40) certificate_number UK
        BIGINT harvest_batch_id FK, UK
        LONGTEXT quality_category
        VARCHAR(64) certificate_hash
        BIGINT issued_by_user_id "referencia"
        DATETIME issued_at
        LONGTEXT status
    }
    cooperatives {
        BIGINT id PK
    }
    cooperative_members {
        BIGINT id PK
    }
    field_plots {
        BIGINT id PK
    }
    users {
        BIGINT id PK
    }
    cooperatives ||..o{ harvest_batches : "referencia cooperative_id a id"
    cooperative_members ||..o{ harvest_batches : "referencia member_id a id"
    field_plots ||..o{ harvest_batches : "referencia plot_id a id"
    harvest_batches ||..o| quality_certificates : "FK harvest_batch_id a id"
    users ||..o{ quality_certificates : "referencia issued_by_user_id a id"
```

###### Tabla `harvest_batches`

Lotes de cosecha con sus datos de origen, peso, muestra y evaluación. Las columnas de calificación se completan según el cultivo y la etapa del lote.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `batch_code` | `VARCHAR(40)` | No | **(UNIQUE)** Código del lote. |
| `cooperative_id` | `BIGINT` | No | **(referencia → cooperatives.id, Profiles)** Cooperativa que recibe el lote. |
| `member_id` | `BIGINT` | No | **(referencia → cooperative_members.id, Profiles)** Socio que entrega el lote. |
| `plot_id` | `BIGINT` | No | **(referencia → field_plots.id, Field Management)** Parcela de origen de la cosecha. |
| `crop_type` | `LONGTEXT` | No | Cultivo del lote: `ANDEAN_POTATO` o `SPECIALTY_COFFEE`. |
| `harvested_on` | `DATE` | No | Fecha de cosecha. |
| `registered_at` | `DATETIME` | No | Fecha y hora de registro del lote. |
| `status` | `LONGTEXT` | No | Estado del lote: `PENDING`, `GRADED` o `CERTIFIED`. |
| `net_weight_kg` | `DECIMAL(12,3)` | Sí | Peso neto del lote, en kilogramos. Se registra al realizar el pesaje. |
| `sample_identifier` | `VARCHAR(40)` | Sí | Identificador de la muestra representativa. |
| `sample_weight_kg` | `DECIMAL(12,3)` | Sí | Peso de la muestra, en kilogramos. |
| `first_caliber_percentage` | `DECIMAL(18,2)` | Sí | Porcentaje de papa correspondiente al primer calibre. |
| `second_caliber_percentage` | `DECIMAL(18,2)` | Sí | Porcentaje de papa correspondiente al segundo calibre. |
| `third_caliber_percentage` | `DECIMAL(18,2)` | Sí | Porcentaje de papa correspondiente al tercer calibre. |
| `pest_damage_percentage` | `DECIMAL(18,2)` | Sí | Porcentaje de daño por plaga registrado en la calificación de papa. |
| `coffee_cupping_score` | `DECIMAL(18,2)` | Sí | Puntaje total de la catación de café. |
| `coffee_ferment_defect` | `TINYINT(1)` | No | Indicador booleano de defecto de fermentación en el café. |
| `quality_score` | `DECIMAL(18,2)` | Sí | Puntaje de calidad asignado al lote. |
| `quality_category` | `LONGTEXT` | Sí | Categoría asignada: `PREMIUM_GOLD`, `STANDARD`, `B_GRADE_REQUIRES_SORTING`, `SPECIALTY_COFFEE` o `COMMERCIAL_COFFEE`. |

El índice único `i_x_harvest_batches_batch_code` impide repetir un código de lote.

Las propiedades `Status`, `NetWeightKg` y `SampleIdentifier` están configuradas como tokens de concurrencia mediante `IsConcurrencyToken()`.

La muestra representativa se almacena en `sample_identifier` y `sample_weight_kg`. La propiedad calculada `RepresentativeSample` reconstruye un `HarvestSample` y está excluida del mapeo. `IsReadyForCertification` también es una propiedad calculada excluida del mapeo.

###### Tabla `quality_certificates`

Certificados de calidad asociados a los lotes. Su número y hash se utilizan para consultar la autenticidad y vigencia del certificado.

| Columna | Tipo MySQL | Admite `NULL` | Descripción |
|---|---|---|---|
| `id` | `BIGINT` | No | **(PK)** Identificador generado automáticamente mediante autoincremento. |
| `certificate_number` | `VARCHAR(40)` | No | **(UNIQUE)** Número del certificado. |
| `harvest_batch_id` | `BIGINT` | No | **(FK → harvest_batches.id; UNIQUE)** Lote certificado. Permite como máximo un certificado por lote. |
| `quality_category` | `LONGTEXT` | No | Categoría de calidad certificada: `PREMIUM_GOLD`, `STANDARD`, `B_GRADE_REQUIRES_SORTING`, `SPECIALTY_COFFEE` o `COMMERCIAL_COFFEE`. |
| `certificate_hash` | `VARCHAR(64)` | No | Huella SHA-256 hexadecimal calculada al emitir el certificado y utilizada en su verificación pública. |
| `issued_by_user_id` | `BIGINT` | No | **(referencia → users.id, IAM)** Directivo que emite el certificado. |
| `issued_at` | `DATETIME` | No | Fecha y hora de emisión. |
| `status` | `LONGTEXT` | No | Estado del certificado: `ACTIVE` o `REVOKED`. |

Existen dos índices únicos:

- `i_x_quality_certificates_certificate_number`, sobre `certificate_number`.
- `i_x_quality_certificates_harvest_batch_id`, sobre `harvest_batch_id`.

La FK `f_k_quality_certificates_harvest_batches_harvest_batch_id` relaciona el certificado con el lote y utiliza eliminación en cascada. La propiedad `Status` está configurada como token de concurrencia.

`CertificateSeal` calcula el hash SHA-256 a partir del número del certificado, el código e identificador del lote, el cultivo, la categoría y puntaje de calidad, el emisor y la fecha de emisión. La verificación compara el hash proporcionado con el almacenado y requiere que el certificado esté activo.

**Relaciones principales:**

- `harvest_batches` 1 — 0..1 `quality_certificates`: relación mediante la FK única `quality_certificates.harvest_batch_id` → `harvest_batches.id`.
- `harvest_batches.cooperative_id` → `cooperatives.id` y `member_id` → `cooperative_members.id` (Profiles): referencias por identificador, sin FK hacia ese contexto.
- `harvest_batches.plot_id` → `field_plots.id` (Field Management): referencia por identificador.
- `quality_certificates.issued_by_user_id` → `users.id` (IAM): referencia por identificador.
- El contexto contiene **una clave foránea real**, entre el certificado y el lote, con eliminación en cascada.
- El enlace QR se construye con `Certification:PublicBaseUrl`, el endpoint `/api/v1/public/traceability` y los parámetros `number` y `hash`. Se incorpora al PDF generado con PDFsharp y QRCoder; el enlace no se almacena en una columna.

**Auditoría y tipos:** estas dos tablas no contienen `created_at` ni `updated_at` en el modelo actual. Los estados, cultivos y categorías se almacenan como `LONGTEXT`; los pesos como `DECIMAL(12,3)`; los porcentajes y puntajes como `DECIMAL(18,2)`; el indicador de fermentación como `TINYINT(1)` y las fechas y horas de registro y emisión como `DATETIME`. Los tipos, índices y nulabilidad corresponden a `AppDbContextModelSnapshot.cs` y las configuraciones del proyecto.
