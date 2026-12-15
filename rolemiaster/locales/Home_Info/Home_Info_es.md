# 📢 Mensaje del desarrollador (Acceso Anticipado)

¡Bienvenido a RolemIAster!

Antes de que te sumerjas en tu próxima gran aventura, quiero robarte un minuto para contarte unas cuantas cosas. Prometo ser breve… aunque, siendo desarrollador de un juego de rol, ya sabes que las misiones secundarias tienen tendencia a complicarse. 🎲

RolemIAster continúa en **Acceso Anticipado (Early Access)**.

Detrás de este proyecto sigo estando yo solo, acompañado de mi teclado, cantidades preocupantes de café y una inteligencia artificial que, en ocasiones, parece tener sus propios planes para dominar el mundo.

El juego ha evolucionado enormemente desde sus primeras versiones. Muchas de sus mecánicas han sido revisadas, otras reconstruidas desde sus cimientos y algunas directamente enviadas al cementerio de las malas ideas.

Todavía queda trabajo por hacer, pero cada actualización nos acerca más al juego que siempre he querido construir y que muchos de vosotros me habéis ayudado a definir.

---

# 🚀 ¡BIENVENIDOS A QWEN 3.8! NUEVO CEREBRO, NUEVO MOTOR Y MUCHAS TUERCAS APRETADAS

## 🧠 Un máster de rol más inteligente

He actualizado la generación de inteligencia artificial local a **Qwen 3.8**, dando un nuevo salto respecto a la anterior generación Qwen 3.5.

Pero cambiar el modelo y esperar que todo funcione mejor sería demasiado fácil. Y, por desgracia para mis horas de sueño, esto no funciona así.

He revisado también la forma en la que el juego se comunica con la inteligencia artificial, cómo le transmite las reglas, cómo interpreta sus respuestas y cómo comprueba que lo que está contando tenga sentido dentro de la partida.

El objetivo es que nuestro máster de rol sea más competente en cuestiones como:

- 📖 Mantener la coherencia narrativa y recordar acontecimientos anteriores.
- 🌍 Respetar la ambientación, las particularidades y las reglas de cada mundo.
- 🎭 Interpretar personajes y desarrollar situaciones más naturales.
- ⚔️ Aplicar correctamente las mecánicas de combate, habilidades y hechizos.
- 🎒 Gestionar inventarios, equipamiento, objetos y economía.
- 🎲 Respetar tus decisiones sin apropiarse del control de tu personaje.

En definitiva, que se dedique a dirigir la aventura y no a reinventar el reglamento cada vez que le apetezca.

## ⚙️ Renovación del motor de inteligencia artificial

También he actualizado el corazón tecnológico que permite ejecutar la inteligencia artificial directamente en vuestro ordenador.

Esta actualización incorpora mejoras en el motor de inferencia, la gestión de memoria, el procesamiento del contexto y la generación de respuestas.

Entre las principales novedades:

- **Actualización del núcleo de llama.cpp** y de sus componentes de ejecución local.
- **Mejor aprovechamiento de la memoria gráfica (VRAM)** disponible.
- **Optimización del procesamiento de las instrucciones** que recibe la inteligencia artificial.
- **Mejoras en la gestión de la ventana de contexto**, es decir, la cantidad de información que la IA puede manejar simultáneamente.
- **Generación especulativa (MTP)** en configuraciones compatibles, una tecnología que permite anticipar y verificar varios fragmentos de una respuesta para acelerar su generación.
- **Mejoras en las protecciones contra respuestas incompletas**, evitando también que el motor descarte innecesariamente respuestas que sí podría generar.

Uno de mis principales objetivos sigue siendo reducir los tiempos de espera, especialmente para quienes disponéis de tarjetas gráficas con menos memoria.

Porque, seamos sinceros, una cosa es que tu personaje tenga que esperar tres días a que el herrero termine su espada y otra muy distinta es que tengas que hacerlo tú también. 🔨

## 📚 Menos burocracia para el máster, más aventura para ti

Uno de los mayores desafíos de RolemIAster es conseguir que una inteligencia artificial relativamente pequeña sea capaz de gestionar la complejidad de un juego de rol completo.

No basta con pedirle que escriba una historia bonita. Tiene que entender el mundo, los personajes, sus relaciones, las reglas, el inventario, las consecuencias de tus acciones y un largo etcétera.

Por eso he dedicado una cantidad considerable de trabajo a revisar las instrucciones internas del juego, eliminar contradicciones y mejorar la distribución de responsabilidades entre la inteligencia artificial y el propio motor.

**La filosofía es sencilla: que la IA se encargue de la creatividad y que el motor se encargue de aquello que puede calcular y comprobar con mayor precisión.**

Cuantas menos oportunidades le demos a la IA de equivocarse con cuestiones mecánicas, más capacidad tendrá para dedicarse a lo que realmente nos interesa: construir una buena aventura.

---

# 🖥️ ¿Qué modelo de inteligencia artificial debería utilizar?

RolemIAster dispone de diferentes tamaños de modelo local para adaptarse a las capacidades de vuestro equipo.

- **🟢 Qwen 3.8 — 2B:** La alternativa más ligera. Prioriza el consumo reducido de recursos y la velocidad, a cambio de una menor capacidad de razonamiento y comprensión.
- **🟡 Qwen 3.8 — 4B:** Una opción intermedia para quienes buscan un equilibrio entre rendimiento y calidad.
- **🔵 Qwen 3.8 — 9B:** La opción recomendada si vuestro hardware lo permite. Ofrece una mayor capacidad para interpretar situaciones complejas, seguir instrucciones y desarrollar la narrativa.

**No siempre el modelo más grande es la mejor elección para vuestro equipo.**

Si seleccionáis un modelo que supera la capacidad de vuestra tarjeta gráfica, parte del trabajo tendrá que realizarse utilizando otros recursos del sistema, lo que puede aumentar considerablemente los tiempos de respuesta.

Un modelo más pequeño funcionando con soltura puede proporcionar una experiencia mucho más agradable que uno grande funcionando a pedales.

## ⚠️ Información importante sobre el hardware

### 🏠 Modo local — Sin costes por consulta y con mayor privacidad

La inteligencia artificial se ejecuta en vuestro propio ordenador.

El rendimiento dependerá principalmente de vuestra tarjeta gráfica, la memoria VRAM disponible, el modelo seleccionado y la cantidad de contexto que tenga que procesar.

Los requisitos indicados en la tienda de Steam siguen siendo la referencia recomendada. No obstante, las mejoras introducidas en el motor y la disponibilidad de modelos más pequeños buscan ampliar las posibilidades de disfrutar del juego en equipos más modestos.

RolemIAster dispone de diferentes tecnologías de aceleración:

- **NVIDIA:** aceleración mediante CUDA.
- **AMD e Intel:** aceleración mediante Vulkan en configuraciones compatibles.

No todas las tecnologías de optimización están disponibles en todas las tarjetas gráficas, ni ofrecen los mismos resultados.

Ten en cuenta también que otros programas abiertos pueden estar consumiendo memoria gráfica que el juego necesita para funcionar correctamente.

### ☁️ Modo Cloud — Inteligencia artificial externa

Si prefieres utilizar servicios externos de inteligencia artificial, como Google Gemini, OpenAI, DeepSeek, Groq u OpenRouter, puedes configurarlos directamente desde el panel de configuración de IA del juego.

**¡Todas las opciones de configuración de inteligencia artificial están ahora desbloqueadas para todos los jugadores!** Ya no es necesario utilizar comandos especiales ni parámetros de lanzamiento.

En este modo, el procesamiento de la inteligencia artificial se realiza en los servidores del proveedor, reduciendo considerablemente las exigencias de hardware local.

Necesitarás conexión a Internet y configurar las credenciales correspondientes. Algunos proveedores pueden aplicar costes o límites de uso según el servicio contratado.

---

# 🤖 Una pequeña dosis de realidad

Por mucho que haya mejorado nuestro máster de rol, sigue siendo una inteligencia artificial.

Y, en el caso de la ejecución local, estamos hablando de modelos relativamente pequeños que deben funcionar dentro de un ordenador doméstico, no en un centro de datos con suficientes tarjetas gráficas como para calentar una ciudad entera.

Si incluso los gigantes de Silicon Valley, con sus enormes infraestructuras, siguen teniendo problemas para distinguir la realidad de una alucinación especialmente convincente, imagina el desafío que supone conseguir que un modelo doméstico dirija una campaña de rol completa.

Puede equivocarse, interpretar mal una situación, olvidar algún detalle o tomar decisiones narrativas discutibles.

Mi trabajo consiste tanto en mejorar su rendimiento como en construir un sistema que reduzca esos errores, los detecte cuando sea posible y evite que arruinen vuestra aventura.

**El objetivo no es que la inteligencia artificial escriba por vosotros una historia predeterminada, sino que sea capaz de construir una historia con vosotros.**

Esa libertad es precisamente lo que hace especial a RolemIAster y, al mismo tiempo, lo que lo convierte en un proyecto tan endiabladamente complicado de desarrollar.

---

# ❤️ Gestión de expectativas y garantía de satisfacción

Si has llegado hasta aquí esperando una superproducción AAA completamente terminada y libre de errores, todavía no estamos en ese punto.

RolemIAster es un proyecto independiente, experimental y en constante evolución. Algunas de sus tecnologías avanzan a una velocidad que hace que lo que ayer era una solución revolucionaria hoy pueda convertirse en una reliquia arqueológica.

Si consideras que el juego todavía está demasiado verde para ti, o que tu equipo no proporciona la experiencia que esperabas, entenderé perfectamente que solicites una devolución conforme a las condiciones de Steam.

Estaré encantado de recibirte de vuelta cuando el juego esté más maduro y, por supuesto, de que entonces pagues los 40 o 60 dólares que podría costar cuando esté terminado. 😉

El precio actual es mi manera de agradecer a quienes habéis decidido confiar en este proyecto desde sus primeras etapas.

A todos los que seguís aquí, enviando informes de errores, compartiendo vuestras aventuras, proponiendo mejoras y soportando las ocasionales crisis existenciales de nuestro máster virtual:

**GRACIAS.**

Muchas de las mejoras que disfrutáis hoy existen precisamente porque alguno de vosotros se tomó la molestia de explicarme qué estaba funcionando mal o cómo podría funcionar mejor.

**RolemIAster se está construyendo a medida para vosotros, no de espaldas a vosotros.**

Y ahora sí, dejemos de hablar de tarjetas gráficas, modelos de lenguaje y demás brujería tecnológica.

Hay mundos que explorar, mazmorras que saquear y decisiones terribles que tomar con consecuencias absolutamente imprevisibles.

*¡Que los dados estén de vuestro lado y que vuestro máster no decida improvisar un dragón en mitad de la taberna!* 🐉🎲

<!-- source_hash: 81929ee5 -->