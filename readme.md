# PEC3: Manovich Reloaded

## Del espacio 3D interactivo a la música generativa: dos casos de hibridación del software

[![Licencia: CC BY-SA 4.0](https://img.shields.io/badge/Licencia-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.es)
![Formato: Markdown](https://img.shields.io/badge/Formato-Markdown-blue.svg)
![Casos: Spline · Suno](https://img.shields.io/badge/Casos-Spline%20%C2%B7%20Suno-5ce1e6.svg)

| | |
|---|---|
| **Autora** | Lara Loveira ([@LaraLoveira](https://github.com/LaraLoveira)) |
| **Asignatura** | 20.644 – Cultura Digital |
| **Actividad** | PEC3 – Hibridación de medios |
| **Universidad** | Universitat Oberta de Catalunya (UOC) |

![Ilustración conceptual: geometrías 3D y ondas sonoras conectadas por el software.](assets/portada.png)

*Ilustración de portada generada con ChatGPT (OpenAI).*

> Este ensayo se pone «las gafas de Manovich» para analizar dos casos que no aparecen en *El software toma el mando* (2013). **Spline** convierte una escena 3D en una interfaz web que reacciona a quien la visita. **Suno** convierte la escritura en un mando para componer música. En los dos casos, un medio pasa a funcionar como **interfaz de otro**, y de esa fusión aparecen operaciones que no existían en ninguno de los medios de partida. Eso es, según Manovich, lo que distingue la hibridación de la simple suma multimedia.

## Índice

1. [Introducción: las gafas de Manovich](#1-introducción-las-gafas-de-manovich)
2. [Caso 1: Spline 3D](#2-caso-1-spline-3d)
3. [Caso 2: Suno](#3-caso-2-suno)
4. [Los cinco principios de los nuevos medios, revisitados](#4-los-cinco-principios-de-los-nuevos-medios-revisitados)
5. [¿Y si Manovich escribiera hoy el libro?](#5-y-si-manovich-escribiera-hoy-el-libro)
6. [Conclusiones](#6-conclusiones)
7. [Bibliografía](#7-bibliografía)
8. [Uso de inteligencia artificial](#8-uso-de-inteligencia-artificial)
9. [Licencia](#9-licencia)

---

## 1. Introducción: las gafas de Manovich

### ¿Qué es la hibridación de medios?

Para Manovich (2013), el ordenador no es un medio más, sino un **metamedio**: puede simular los medios anteriores y, a la vez, añadirles operaciones nuevas. Cuando todos los medios se convierten en software, comparten un mismo entorno y pueden mezclarse a un nivel mucho más profundo que el de la simple yuxtaposición. Manovich lo resume así: en los medios híbridos, las técnicas y tradiciones de distintos medios «se unen y dan pie a nuevas gestalts de medios» (2013, sección «Comparación entre hibridez y multimedia»). Esos lenguajes intercambian propiedades y generan estructuras nuevas, hasta el punto de que el autor habla de «especies» de medios híbridos (sección «La evolución del metamedio ordenador»).

### ¿Cómo distinguirla de la multimedia y de la remediación?

![Esquema comparativo: en la multimedia los contenidos conviven por separado; en la remediación un medio se representa dentro de otro; en la hibridación los lenguajes se fusionan y crean operaciones nuevas.](assets/concepto-hibridacion.svg)

*Figura 1. Tres relaciones entre medios. Esquema elaborado con asistencia de IA a partir de Manovich (2013) y Bolter y Grusin (1999).*

- **Multimedia.** Varios contenidos (texto, imagen, sonido) conviven en un mismo documento, pero cada uno conserva su lenguaje (Manovich, 2013, sección «Comparación entre hibridez y multimedia»). Una web con un vídeo incrustado y un párrafo debajo es multimedia.
- **Remediación.** Un medio nuevo representa a otro anterior: la interfaz de un editor de audio que imita una mesa de mezclas, por ejemplo (Bolter y Grusin, 1999).
- **Hibridación.** Las técnicas de un medio empiezan a operar sobre otro y el resultado ya no es ninguno de los dos. Manovich sitúa el punto de partida de esta etapa en el *Aspen Movie Map* (1978-1979), que combinaba vídeo de las calles de Aspen, fotografías fijas y un mapa de navegación (sección «Comparación entre hibridez y multimedia»).

Para reconocer un caso híbrido usaré cinco preguntas, todas derivadas del libro:

1. ¿Se mezclan **contenidos** o se mezclan **lenguajes y operaciones**?
2. ¿Qué **estrategia de hibridación** se observa (sección «Estrategias de hibridación»)?
3. ¿Qué técnicas son **específicas del medio** y cuáles son **independientes** de él (pp. 142–143)?
4. Si un medio es «algoritmos + una estructura de datos» (sección «¿Qué es un “medio”?»), ¿qué algoritmos y qué datos lo forman aquí?
5. ¿Hay **remezclabilidad profunda**, es decir, se mezclan métodos de trabajo y formas de representación, no solo contenidos (sección «Una remezclabilidad profunda»)?

> **Nota sobre las citas.** Cito por la edición castellana de *El software toma el mando* (Editorial UOC, 2013). Indico la página cuando el pasaje aparece paginado en el material docente de la asignatura (Adell Español, 2024). En los demás casos indico la sección del libro, porque la edición digital (EPUB) no tiene paginación fija.

---

## 2. Caso 1: Spline 3D

*Cuando el espacio tridimensional se convierte en interfaz.*

![Esquema de la hibridación en Spline: modelado 3D, animación, simulación física y diseño web convergen en una escena programable que responde al usuario.](assets/spline-hibridacion.svg)

*Figura 2. Esquema conceptual de Spline elaborado con asistencia de IA. No representa la arquitectura interna de la plataforma.*

**Enlaces:** [spline.design](https://spline.design/) · [Documentación](https://docs.spline.design/) · [Anuncio de Spline V2](https://spline.design/blog/spline-v2)

### 2.1. Qué es y cómo funciona

![Captura del editor de Spline V2 con una escena 3D en el lienzo central, el panel del agente de IA y conexión MCP a la izquierda, la barra superior con pestañas de edición, código y render, y el panel derecho de iluminación, simulación física, diseño adaptable y variables.](assets/spline.png)

*Figura 3. Interfaz real del editor de Spline V2: en un mismo entorno conviven el modelado 3D, el modo de código, la simulación física, las variables de datos, el ajuste adaptable y el agente de IA con soporte MCP. Captura propia.*

Spline es una herramienta que funciona en el navegador para crear experiencias interactivas en 3D y 2D y publicarlas en la web, iOS y Android sin escribir código (Spline, s. f.-a). Dentro de un mismo editor se modelan objetos, se aplican materiales, luces y cámaras, y se añaden física y partículas. Lo decisivo, sin embargo, es lo que ocurre después: cada objeto puede tener **estados** y responder a **eventos**. La documentación enumera más de veinte tipos de evento, como el paso del ratón, el clic, el desplazamiento de la página, las colisiones, el arrastre, el cambio de una variable o la llamada a un *webhook* (Spline, s. f.-b). Desde 2022 incluye además controles de juego en primera y tercera persona, con gravedad y detección de colisiones (Spline, 2022).

La escena no se exporta como un vídeo, sino como un objeto vivo que el navegador calcula en tiempo real. En agosto de 2026, Spline V2 rehízo el motor de render sobre WebGPU e incorporó un agente de IA capaz de construir escenas interactivas con eventos y estados. También un servidor MCP que permite a herramientas externas, como Claude Code, ChatGPT o Cursor, controlar el editor (Spline, 2026).

### 2.2. Medios y técnicas que convergen

| Tradición mediática | Técnica que aporta | Qué hace en la escena |
|---|---|---|
| Modelado y render 3D | Geometría, materiales, luces | Objetos que se pueden recorrer |
| Cine y animación | Cámara, encuadre, transición | Cambios expresivos entre estados |
| Videojuego y simulación | Física, colisiones, controles | Comportamientos calculados al momento |
| Diseño y desarrollo web | Eventos, scroll, variables, APIs | Conexión con la página y con datos externos |

```mermaid
flowchart LR
    V([Visitante]) -- "hover · clic · scroll · tecla" --> E{{Evento}}
    E --> A["Acción<br/>transición animada"]
    A --> S["Nuevo estado<br/>posición · material · cámara"]
    S -- "variable · física · colisión" --> E
    S --> R["Respuesta visible<br/>en el navegador"]
    R --> V
```

*Figura 4. Bucle evento → acción → estado en una escena de Spline (diagrama Mermaid editable).*

### 2.3. Análisis con las gafas de Manovich

**¿Multimedia o hibridación?** Si una web incrusta un vídeo de un objeto 3D girando, tenemos multimedia: el vídeo y la página conviven, pero no se tocan. En Spline ocurre algo distinto: la lógica de eventos del desarrollo web pasa a gobernar la animación, y la física del videojuego pasa a gobernar el diseño gráfico. Como el *Aspen Movie Map*, una escena de Spline no es un vídeo, ni una página, ni un juego, sino un híbrido entre los tres.

**Estrategia.** La más clara es usar **un medio como interfaz de otro** (Manovich, 2013, sección «Estrategias de hibridación»). El objeto 3D deja de ser una ilustración y pasa a ser el botón, el menú o la barra de progreso de la página. Cuando la escena reacciona al *scroll*, además, el espacio 3D funciona como **envoltorio** del contenido web. Y los controles de juego introducen formas de **navegar** que no existían ni en el diseño gráfico ni en la web clásica (sección «Estrategias de hibridación»).

**Técnicas independientes del medio.** Modelar o iluminar son técnicas específicas de la imagen 3D. Pero los estados, las variables, la interpolación o la lógica condicional funcionan igual sobre una posición, un color o un texto (Manovich, 2013, pp. 142–143). En Spline, una variable puede controlar la posición, la escala o la rotación de un objeto (Spline, s. f.-c). La fórmula «Medio = algoritmos + una estructura de datos» (Manovich, 2013, sección «¿Qué es un “medio”?») se cumple al pie de la letra: la escena es un grafo de objetos con propiedades, y la interactividad es el conjunto de reglas que las modifican.

**Remezclabilidad profunda.** Lo que se mezcla no son contenidos, sino **métodos de trabajo**: el *keyframe* del animador, el motor físico del desarrollador de juegos y el *listener* del programador web conviven en un mismo panel (Manovich, 2013, sección «Una remezclabilidad profunda»). Con Spline V2 aparece una capa más, porque la escena también puede describirse en lenguaje natural y un agente la construye. Es una hibridación de segundo grado: el texto se convierte en interfaz de un medio que ya era híbrido.

**¿Nuevo lenguaje?** Creo que sí: un diseño ya no se define por cómo se ve, sino por **cómo se comporta**. El diseñador escribe reglas en lugar de fijar fotogramas, lo que encaja con la idea de Manovich de que, con el software, los medios dejan de ser documentos cerrados y pasan a ser «ejecuciones del software» que se producen en tiempo real en cada visita (2013, sección «De los documentos a la ejecución»).

### 2.4. Valoración personal

Como persona interesada en el desarrollo web, Spline me parece un buen ejemplo de cómo la hibridación cambia **quién** puede hacer qué: tareas que antes exigían programar WebGL a mano ahora están al alcance de alguien con formación en diseño. Pero la hibridación también tiene un coste. Una escena 3D pesa más que una imagen, consume batería en el móvil y puede ser difícil de usar con teclado o lector de pantalla. Si se respeta la preferencia de «movimiento reducido» del sistema y se ofrece una alternativa estática, la escena 3D amplía el lenguaje web. Si no, se queda en efecto decorativo. A mi juicio, la hibridación es valiosa cuando el comportamiento **comunica algo** (cómo funciona un producto, qué pasa si tocas una pieza), y no solo cuando impresiona.

---

## 3. Caso 2: Suno

*Cuando la escritura pasa a funcionar como interfaz de composición sonora.*

![Esquema de Suno: escritura, composición, interpretación y producción convergen en un modelo generativo que produce canciones a partir de texto y permite iterar sobre ellas.](assets/suno-hibridacion.svg)

*Figura 5. Esquema conceptual de Suno elaborado con asistencia de IA. No representa la arquitectura interna del modelo.*

**Enlaces:** [suno.com](https://suno.com/) · [Centro de ayuda](https://help.suno.com/) · [Suno v5.5](https://suno.com/blog/v5-5)

### 3.1. Qué es y cómo funciona

![Captura de la interfaz de creación de Suno con el panel de letra etiquetada por secciones como Bridge y Chorus, la vista de forma de onda para extender la pista manteniendo o recreando tramos y el listado central con varias versiones generadas mediante los modelos v6-mini y v6.1.](assets/suno_ai.png)

*Figura 6. Interfaz real de Suno en modo avanzado: la escritura estructurada con etiquetas (`[Bridge]`, `[Chorus]`, `[Outro]`) y las descripciones de estilo controlan la generación de varias versiones comparables sobre las que se puede extender, recrear fragmentos o emitir valoraciones. Captura propia.*

Suno es una plataforma que genera canciones completas (instrumentación, voz cantada y mezcla) a partir de texto. Quien la usa escribe una descripción de estilo y, si quiere, su propia letra, que puede organizar con etiquetas estructurales como `[Verse]` o `[Chorus]`. También puede pedir una pieza instrumental (Suno, s. f.-a). El sistema devuelve varias versiones, que se pueden escuchar, descartar, extender o reutilizar (Suno, s. f.-b).

Su evolución reciente es muy reveladora. En 2024, la versión v3 ya producía canciones completas con indicaciones breves (Freyberg, 2024). En septiembre de 2025, la empresa lanzó **Suno Studio**, presentado como una «estación de trabajo de audio generativa»: un editor multipista que genera pistas separadas (*stems*) de voz, batería o sintetizador y las exporta en audio y MIDI a otros programas (Suno, 2025). En marzo de 2026, la v5.5 permitió afinar el modelo con canciones propias (Shulman, 2026a). Por último, tras el acuerdo con Warner Music Group de noviembre de 2025, en septiembre de 2026 Suno lanzó la familia **v6** y anunció que retiraría todos los modelos anteriores. La v6 se desarrolló con catálogo licenciado de Warner, BMG y Believe y se ajusta con las preferencias de usuarios que eligen entre dos versiones generadas (Shulman, 2026b; Music Business Worldwide, 2025, 2026).

### 3.2. Medios y técnicas que convergen

| Tradición mediática | Técnica que aporta | Qué hace en Suno |
|---|---|---|
| Escritura | Letra, descripción, etiquetas | Condiciona el carácter y la estructura |
| Composición | Forma, armonía, ritmo, estilo | Organiza la pieza musical |
| Interpretación | Voz e instrumentos (sintetizados) | Da cuerpo sonoro a la indicación |
| Producción de estudio | Mezcla, pistas, multipista | Entrega un audio acabado y editable |
| Software generativo | Variación, selección, iteración | Permite explorar alternativas |

```mermaid
flowchart LR
    T["Texto<br/>letra + estilo + etiquetas"] --> M[["Modelo generativo"]]
    M --> A["Versión A"]
    M --> B["Versión B"]
    A --> S{"Escuchar y elegir"}
    B --> S
    S -- "reescribir" --> T
    S -- "extender · variar stems" --> M
    S --> ST["Suno Studio<br/>multipista · MIDI"]
    ST --> D["Otro DAW<br/>(import / export)"]
```

*Figura 7. Ciclo de creación en Suno (diagrama Mermaid editable).*

### 3.3. Análisis con las gafas de Manovich

**¿Multimedia, remediación o hibridación?** Una canción con letra es, en sí, una combinación tradicional de texto y música: eso no sería nada nuevo. Tampoco basta hablar de remediación, porque Suno no imita el estudio de grabación, sino que **lo esquiva**. Lo híbrido está en el proceso: el lenguaje escrito, que siempre había **descrito** la música (en críticas, partituras o notas de producción), ahora la **produce**. La escritura deja de ser un medio paralelo y pasa a ser el mando del medio sonoro.

**Estrategia.** De nuevo, **un medio como interfaz de otro** (Manovich, 2013, sección «Estrategias de hibridación»), pero llevado al extremo. En Spline el 3D es la interfaz de la web; en Suno el texto es la interfaz de la música. Suno Studio añade la estrategia del **envoltorio**: lo generado se integra en una línea de tiempo multipista clásica, de modo que el modelo generativo queda «dentro» de la remediación de un estudio.

**Técnicas independientes del medio.** Ritmo, timbre y armonía son técnicas específicas del sonido. Pero generar variantes, elegir entre ellas, extender un fragmento o reutilizar un *prompt* son operaciones que el mismo tipo de software aplica hoy a imagen, vídeo, código o 3D (Manovich, 2013, pp. 142–143). La IA generativa es, en este sentido, la técnica independiente del medio más poderosa hasta ahora.

**Remezclabilidad profunda.** Manovich y Arielli (2024, cap. 7) explican la IA generativa como una continuación de la lógica digital de **separar y recombinar**: el modelo aprende patrones de millones de obras y los reensambla. Los *stems* de Suno Studio llevan esa lógica al usuario, porque cada canción puede descomponerse en capas que se regeneran por separado y que se exportan como audio y MIDI a otro programa. Esto conecta con la importancia que Manovich da a los formatos de archivo (2013, sección «Formatos de archivo») y con el flujo de trabajo de importación y exportación entre aplicaciones (sección «Importar/exportar: el flujo de trabajo del diseño»).

**¿Cambia el papel del autor?** Sí. Componer pasa a parecerse a **dirigir**: formular, escuchar, seleccionar y corregir. Y en la v6 hay un elemento de cultura participativa poco visible: cada vez que alguien elige entre dos versiones, alimenta el modelo que usarán todos (Music Business Worldwide, 2026). El *crowdsourcing* ya no ocurre solo en el contenido, sino en el propio instrumento.

### 3.4. Valoración personal

Suno me interesa porque democratiza la producción musical de forma radical: alguien sin formación puede obtener en segundos una canción que suena profesional. Pero esa facilidad plantea dudas que no se pueden ignorar. La primera es de **control**: describir no es lo mismo que componer, y el resultado depende de decisiones estéticas que toma el modelo, no la persona. La segunda es de **autoría y legitimidad**. El propio recorrido de la empresa (demandas de las discográficas en 2024, acuerdos y modelos licenciados en 2025 y 2026, y Universal y Sony todavía en litigio cuando se lanzó la v6) muestra que el debate sobre con qué música se entrena un modelo está lejos de cerrarse. Creo que el caso más interesante no es la canción generada «de un solo clic», sino Suno Studio: cuando lo generado vuelve a ser material editable, la IA deja de sustituir al músico y se convierte en un instrumento más.

---

## 4. Los cinco principios de los nuevos medios, revisitados

En *El lenguaje de los nuevos medios*, Manovich (2001) propuso cinco principios para describir los objetos digitales. Aplicados a los dos casos, muestran que siguen vigentes, aunque desplazados.

| Principio (Manovich, 2001) | Spline 3D | Suno |
|---|---|---|
| **Representación numérica** | La escena es un conjunto de vértices, colores y propiedades numéricas | El sonido y el texto se convierten en representaciones numéricas dentro del modelo |
| **Modularidad** | Objetos, componentes y estados independientes | Secciones etiquetadas y *stems* separables |
| **Automatización** | Física, interpolación y agente de IA | Composición, interpretación y mezcla automatizadas |
| **Variabilidad** | La escena cambia con cada visitante | Cada *prompt* produce versiones distintas |
| **Transcodificación cultural** | El diseño adopta la lógica de eventos del programador | La música adopta la lógica de la búsqueda y la selección |

![Matriz de estrategias de hibridación de Manovich aplicada a Spline y Suno.](assets/estrategias-hibridacion.svg)

*Figura 8. Intensidad de cada estrategia de hibridación (Manovich, 2013, sección «Estrategias de hibridación») en los dos casos. Esquema elaborado con asistencia de IA.*

La diferencia más interesante está en la **variabilidad**. En Spline se manifiesta **al consumir**: la misma escena se comporta distinto según quién la visite. En Suno se manifiesta **al crear**: la canción terminada es fija, pero el proceso que lleva a ella es una búsqueda entre infinitas variantes.

---

## 5. ¿Y si Manovich escribiera hoy el libro?

El propio Manovich ya ensayó esta respuesta. *El software toma el mando* circuló primero, en 2008, como borrador en PDF con licencia Creative Commons y con número de versión, como si fuera un programa (Manovich, 2008). La edición de 2013 se publicó en acceso abierto con licencia CC BY-NC. Y *Artificial Aesthetics* se fue publicando capítulo a capítulo en la web entre 2021 y 2024 (Manovich y Arielli, 2024). Incluso hay una traducción al japonés publicada en GitHub con licencia Creative Commons, el proyecto [STCja](https://github.com/sugi2000/STCja) (Sugimoto, 2014).

![Línea temporal de los formatos de Manovich y maqueta de un hipotético libro-repositorio.](assets/manovich-reloaded-formato.svg)

*Figura 9. Del libro cerrado al libro-repositorio. Maqueta hipotética elaborada con asistencia de IA.*

Mi propuesta es que hoy lo escribiría como un **repositorio vivo**, igual que este:

- **Capítulos en Markdown**, versionados con *tags* (v1.0 en 2013, v2.0 en 2026), para que se pueda ver qué ha cambiado y cuándo.
- **Casos ejecutables**: escenas de Spline incrustadas y ejemplos de audio comparados, en lugar de capturas estáticas. Un libro sobre medios híbridos debería ser, él mismo, un medio híbrido.
- **Issues** para que los lectores propongan casos nuevos (como esta misma PEC) y **pull requests** revisadas por el autor.
- **Licencia Creative Commons**, que permita bifurcar el libro en traducciones o versiones temáticas.

Es la misma lógica con la que se construyó Linux: un núcleo inicial abierto que crece gracias a una comunidad (Torvalds, 1991-1992). El libro dejaría de ser un objeto terminado y se comportaría como un programa, algo que el propio Manovich ya anunciaba en 2008, cuando advertía de que su texto recibiría periódicamente nuevas «funciones» y correcciones de errores (Manovich, 2008).

---

## 6. Conclusiones

| Dimensión | Spline 3D | Suno |
|---|---|---|
| Medios que se fusionan | Imagen 3D, animación, juego y web | Escritura, composición, interpretación y producción |
| Estrategia dominante | El 3D como interfaz de la web | El texto como interfaz de la música |
| Dónde está la variabilidad | En la experiencia del visitante | En el proceso de creación |
| Papel de la persona | Diseñar reglas de comportamiento | Formular, escuchar y seleccionar |
| Riesgo principal | Accesibilidad y rendimiento | Control creativo, autoría y datos de entrenamiento |

Los dos casos confirman la tesis central de Manovich: cuando los medios se convierten en software, no solo se suman, sino que **intercambian técnicas** y producen especies nuevas. Spline lleva el comportamiento del videojuego y la lógica de eventos de la web al diseño 3D. Suno lleva la escritura al interior de la producción musical.

Pero también muestran algo que en 2013 apenas se intuía. Primero, que el **lenguaje natural** se está convirtiendo en una interfaz universal: en Suno desde el principio, y en Spline desde la llegada de su agente de IA. Segundo, que con la nube y la IA generativa la hibridación ya no ocurre solo en la herramienta, sino en **la comunidad que la entrena y la alimenta**. Si el primer Manovich estudiaba cómo se mezclan los medios dentro del ordenador, un Manovich «reloaded» tendría que estudiar también cómo se mezclan las personas dentro de los modelos.

---

## 7. Bibliografía

### Marco teórico

- Adell Español, F. (2024). *Fundamentos y evolución de la multimedia* [Recurso de aprendizaje textual] (1.ª ed.). Universitat Oberta de Catalunya (FUOC).
- Bolter, J. D., y Grusin, R. (1999). *Remediation: Understanding new media*. MIT Press.
- Manovich, L. (2001). *The language of new media*. MIT Press. [Ed. cast.: *El lenguaje de los nuevos medios de comunicación*. Paidós, 2005].
- Manovich, L. (2008). *Software takes command* (versión del 20 de noviembre de 2008) [Borrador con licencia CC BY-NC-ND 3.0]. http://manovich.net/
- Manovich, L. (2013). *El software toma el mando* (Y. Garcia Porres, Trad.). Editorial UOC. [Ed. original: *Software takes command*. Bloomsbury Academic, 2013].
- Manovich, L., y Arielli, E. (2024). *Artificial aesthetics: Generative AI, art and visual media*. https://manovich.net/index.php/projects/artificial-aesthetics
- Sugimoto, T. (Trad.). (2014). *STCja* [Traducción al japonés de *Software takes command*, de L. Manovich; repositorio de GitHub]. https://github.com/sugi2000/STCja
- Torvalds, L. (1991-1992). *Linux history* [Recopilación de mensajes]. Recuperado el 15 de diciembre de 2026 de https://www.cs.cmu.edu/~awb/linux.history.html

### Caso 1: Spline

- Spline. (2022, 17 de agosto). *Game Controls feature introduction*. https://updates.spline.design/changelog/game-controls-feature-introduction
- Spline. (2026, 20 de agosto). *Introducing Spline V2*. https://spline.design/blog/spline-v2
- Spline. (s. f.-a). *Getting started*. Recuperado el 15 de diciembre de 2026 de https://docs.spline.design/
- Spline. (s. f.-b). *Events & interactivity*. Recuperado el 15 de diciembre de 2026 de https://docs.spline.design/interaction-states-events-and-actions/concepts/events-interactivity
- Spline. (s. f.-c). *Variables*. Recuperado el 9 de diciembre de 2026 de https://docs.spline.design/interaction-states-events-and-actions/variables-and-data/variables

### Caso 2: Suno

- Freyberg, K. (2024, 21 de marzo). *Introducing v3*. Suno. https://suno.com/blog/v3
- Music Business Worldwide. (2025, 25 de noviembre). *Warner Music Group strikes 'landmark' deal with Suno; settles copyright lawsuit against AI music generator*. https://www.musicbusinessworldwide.com/warner-music-group-settles-with-suno-strikes-first-of-its-kind-deal-with-ai-song-generator/
- Music Business Worldwide. (2026, 9 de septiembre). *Suno launches v6 AI music models in partnership with WMG, BMG, and Believe*. https://musicbusinessworldwide.com/suno-v6-ai-music-models-launch-in-partnership-with-wmg-bmg-and-believe
- Shulman, M. (2026a, 26 de marzo). *Suno v5.5: More expressive. More you*. Suno. https://suno.com/blog/v5-5
- Shulman, M. (2026b, 9 de septiembre). *Introducing v6*. Suno. https://suno.com/blog/introducing-v6
- Suno. (2025, 25 de septiembre). *Suno introduces "Suno Studio", a generative audio workstation built for all creatives, from seasoned pros to aspiring artists* [Nota de prensa]. PR Newswire. https://www.prnewswire.com/news-releases/suno-introduces-suno-studio-a-generative-audio-workstation-built-for-all-creatives-from-seasoned-pros-to-aspiring-artists-302567486.html
- Suno. (s. f.-a). *Can I use my own lyrics?* Recuperado el 9 de diciembre de 2026 de https://help.suno.com/en/articles/2415873
- Suno. (s. f.-b). *How do I make my song longer?* Recuperado el 9 de diciembre de 2026 de https://help.suno.com/en/articles/2409601

### Herramientas de IA

- OpenAI. (2026). *ChatGPT* [Modelo de lenguaje de gran tamaño]. https://chatgpt.com

---

## 8. Uso de inteligencia artificial

De acuerdo con la [guía de la Biblioteca de la UOC para citar la IA](https://uoc2thefuture.uoc.edu/es/recursos-conozco/citar-ia-trabajos-academicos/), declaro el siguiente uso:

| Herramienta | Fecha | Uso |
|---|---|---|
| ChatGPT (OpenAI) | 09/12/2026 | Revisión gramatical; esquemas de las figuras 1, 2, 5, 8 y 9; ilustración de portada. |

Las valoraciones personales y la selección de los casos son responsabilidad de la autora. Todas las afirmaciones factuales se han contrastado con las fuentes enlazadas en la bibliografía. Las figuras elaboradas con IA son esquemas conceptuales y no capturas de las plataformas.

---

## 9. Licencia

Las aportaciones originales de este repositorio (texto y esquemas) se publican bajo licencia [Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.es), la misma que figura en el archivo [LICENSE](LICENSE). Puedes compartirlas y adaptarlas citando la autoría y publicando las obras derivadas con la misma licencia. Las marcas, citas y recursos de terceros (Spline, Suno, Manovich y demás fuentes) conservan sus propias licencias y derechos.

¿Conoces otro caso de hibridación que encajaría en un *Manovich Reloaded*? Abre un [*issue*](https://github.com/LaraLoveira/PEC3_Manovich_Reloaded/issues) y proponlo :)
