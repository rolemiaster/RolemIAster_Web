# 📢 Mensaje del desarrollador (Acceso anticipado)

¡Te damos la bienvenida a RolemIAster!

Antes de que te lances a tu próxima gran aventura, quiero robarte un minuto para contarte algunas cosas. Prometo ser breve… aunque, como desarrollador de un juego de rol, ya sabes que las misiones secundarias tienden a complicarse. 🎲

RolemIAster continúa en **Acceso anticipado (Early Access)**.

Detrás de este proyecto sigo estando solo, acompañado de mi teclado, cantidades preocupantes de café y una inteligencia artificial que a veces parece tener sus propios planes para dominar el mundo.

El juego ha evolucionado enormemente desde sus primeras versiones. Muchas de sus mecánicas se han revisado, otras se han reconstruido desde cero y algunas terminaron directamente en el cementerio de las malas ideas.

Todavía queda trabajo por hacer, pero cada actualización nos acerca más al juego que siempre he querido crear y que muchos de ustedes me han ayudado a definir.

---

# 🚀 ¡BIENVENIDOS A QWEN 3.8! NUEVO CEREBRO, NUEVO MOTOR Y MUCHAS TUERCAS AJUSTADAS

## 🧠 Un máster de rol más inteligente

He actualizado la generación local de inteligencia artificial a **Qwen 3.8**, dando un nuevo salto respecto de la generación anterior, Qwen 3.5.

Pero cambiar el modelo y esperar que todo funcione mejor sería demasiado fácil. Y, por desgracia para mis horas de sueño, no funciona así.

También revisé cómo se comunica el juego con la inteligencia artificial, cómo le transmite las reglas, cómo interpreta sus respuestas y cómo comprueba que lo que cuenta tenga sentido dentro de la partida.

El objetivo es que nuestro máster de rol sea más competente en aspectos como:

- 📖 Mantener la coherencia narrativa y recordar acontecimientos anteriores.
- 🌍 Respetar la ambientación, las particularidades y las reglas de cada mundo.
- 🎭 Interpretar personajes y desarrollar situaciones más naturales.
- ⚔️ Aplicar correctamente las mecánicas de combate, habilidades y hechizos.
- 🎒 Gestionar inventarios, equipo, objetos y economía.
- 🎲 Respetar tus decisiones sin quitarte el control de tu personaje.

En definitiva, que se dedique a dirigir la aventura y no a reinventar el reglamento cada vez que le dé la gana.

## ⚙️ Renovación del motor de inteligencia artificial

También actualicé el corazón tecnológico que permite ejecutar la inteligencia artificial directamente en tu computadora.

Esta actualización incorpora mejoras en el motor de inferencia, la gestión de memoria, el procesamiento del contexto y la generación de respuestas.

Entre las principales novedades:

- **Actualización del núcleo de llama.cpp** y de sus componentes de ejecución local.
- **Mejor aprovechamiento de la memoria gráfica (VRAM)** disponible.
- **Optimización del procesamiento de las instrucciones** que recibe la inteligencia artificial.
- **Mejoras en la gestión de la ventana de contexto**, es decir, la cantidad de información que la IA puede procesar al mismo tiempo.
- **Generación especulativa (MTP)** en configuraciones compatibles, una tecnología que permite anticipar y verificar varios fragmentos de una respuesta para acelerar su generación.
- **Mejoras en las protecciones contra respuestas incompletas**, que también evitan que el motor descarte innecesariamente respuestas que sí podría generar.

Uno de mis principales objetivos sigue siendo reducir los tiempos de espera, especialmente para quienes tienen tarjetas gráficas con menos memoria.

Porque, seamos sinceros: una cosa es que tu personaje tenga que esperar tres días a que el herrero termine su espada y otra muy distinta es que tú también tengas que esperar. 🔨

## 📚 Menos burocracia para el máster, más aventura para ti

Uno de los mayores desafíos de RolemIAster es lograr que una inteligencia artificial relativamente pequeña pueda manejar la complejidad de un juego de rol completo.

No basta con pedirle que escriba una historia bonita. Tiene que entender el mundo, los personajes, sus relaciones, las reglas, el inventario, las consecuencias de tus acciones y muchas otras cosas.

Por eso dediqué mucho trabajo a revisar las instrucciones internas del juego, eliminar contradicciones y mejorar la distribución de responsabilidades entre la inteligencia artificial y el propio motor.

**La filosofía es sencilla: que la IA se encargue de la creatividad y que el motor se ocupe de lo que puede calcular y comprobar con mayor precisión.**

Cuantas menos oportunidades le demos a la IA de equivocarse con cuestiones mecánicas, más capacidad tendrá para dedicarse a lo que realmente nos interesa: construir una buena aventura.

---

# 🖥️ ¿Qué modelo de inteligencia artificial debería usar?

RolemIAster ofrece modelos locales de distintos tamaños para adaptarse a las capacidades de tu equipo.

- **🟢 Qwen 3.8 — 2B:** La alternativa más ligera. Prioriza el bajo consumo de recursos y la velocidad, a cambio de una menor capacidad de razonamiento y comprensión.
- **🟡 Qwen 3.8 — 4B:** Una opción intermedia para quienes buscan un equilibrio entre rendimiento y calidad.
- **🔵 Qwen 3.8 — 9B:** La opción recomendada si tu hardware lo permite. Ofrece más capacidad para interpretar situaciones complejas, seguir instrucciones y desarrollar la narrativa.

**El modelo más grande no siempre es la mejor opción para tu equipo.**

Si seleccionas un modelo que supera la capacidad de tu tarjeta gráfica, parte del trabajo tendrá que hacerse con otros recursos del sistema, lo que puede aumentar considerablemente los tiempos de respuesta.

Un modelo más pequeño que funcione con fluidez puede ofrecer una experiencia mucho más agradable que uno grande que funcione a trompicones.

## ⚠️ Información importante sobre el hardware

### 🏠 Modo local — Sin costos por consulta y con mayor privacidad

La inteligencia artificial se ejecuta en tu propia computadora.

El rendimiento dependerá principalmente de tu tarjeta gráfica, la memoria VRAM disponible, el modelo seleccionado y la cantidad de contexto que tenga que procesar.

Los requisitos indicados en la tienda de Steam siguen siendo la referencia recomendada. Sin embargo, las mejoras introducidas en el motor y la disponibilidad de modelos más pequeños buscan ampliar las posibilidades de disfrutar el juego en equipos más modestos.

RolemIAster cuenta con distintas tecnologías de aceleración:

- **NVIDIA:** aceleración mediante CUDA.
- **AMD e Intel:** aceleración mediante Vulkan en configuraciones compatibles.

No todas las tecnologías de optimización están disponibles para todas las tarjetas gráficas ni ofrecen los mismos resultados.

Ten en cuenta también que otros programas abiertos pueden estar consumiendo memoria gráfica que el juego necesita para funcionar correctamente.

### ☁️ Modo Cloud — Inteligencia artificial externa

Si prefieres utilizar servicios externos de inteligencia artificial, como Google Gemini, OpenAI, DeepSeek, Groq u OpenRouter, puedes configurarlos directamente desde el panel de configuración de IA del juego.

**¡Ahora todos los jugadores tienen desbloqueadas todas las opciones de configuración de inteligencia artificial!** Ya no es necesario usar comandos especiales ni parámetros de lanzamiento.

En este modo, la inteligencia artificial se procesa en los servidores del proveedor, lo que reduce considerablemente las exigencias de hardware local.

Necesitarás conexión a Internet y configurar las credenciales correspondientes. Algunos proveedores pueden aplicar costos o límites de uso según el servicio contratado.

---

# 🤖 Una pequeña dosis de realidad

Por mucho que haya mejorado nuestro máster de rol, sigue siendo una inteligencia artificial.

Y, en el caso de la ejecución local, hablamos de modelos relativamente pequeños que deben funcionar en una computadora doméstica, no en un centro de datos con suficientes tarjetas gráficas como para calentar una ciudad entera.

Si incluso los gigantes de Silicon Valley, con sus enormes infraestructuras, siguen teniendo problemas para distinguir la realidad de una alucinación especialmente convincente, imagina el desafío de lograr que un modelo doméstico dirija una campaña de rol completa.

Puede equivocarse, interpretar mal una situación, olvidar algún detalle o tomar decisiones narrativas discutibles.

Mi trabajo consiste tanto en mejorar su rendimiento como en crear un sistema que reduzca esos errores, los detecte cuando sea posible y evite que arruinen tu aventura.

**El objetivo no es que la inteligencia artificial escriba una historia predeterminada por ti, sino que pueda crear una historia contigo.**

Esa libertad es precisamente lo que hace especial a RolemIAster y, al mismo tiempo, lo que lo convierte en un proyecto tan endiabladamente complicado de desarrollar.

---

# ❤️ Gestión de expectativas y garantía de satisfacción

Si llegaste hasta aquí esperando una superproducción AAA completamente terminada y libre de errores, todavía no estamos en ese punto.

RolemIAster es un proyecto independiente, experimental y en constante evolución. Algunas de sus tecnologías avanzan a tal velocidad que lo que ayer era una solución revolucionaria hoy puede convertirse en una reliquia arqueológica.

Si consideras que el juego todavía está demasiado verde para ti, o que tu equipo no ofrece la experiencia que esperabas, entenderé perfectamente que solicites un reembolso de acuerdo con las condiciones de Steam.

Me encantará recibirte de vuelta cuando el juego esté más desarrollado y, por supuesto, que entonces pagues los 40 o 60 dólares que podría costar cuando esté terminado. 😉

El precio actual es mi manera de agradecer a quienes decidieron confiar en este proyecto desde sus primeras etapas.

A todos los que siguen aquí, enviando informes de errores, compartiendo sus aventuras, proponiendo mejoras y soportando las ocasionales crisis existenciales de nuestro máster virtual:

**GRACIAS.**

Muchas de las mejoras que disfrutan hoy existen precisamente porque alguno de ustedes se tomó el tiempo de explicarme qué no estaba funcionando o cómo podría funcionar mejor.

**RolemIAster se está creando pensando en ustedes, no a sus espaldas.**

Y ahora sí, dejemos de hablar de tarjetas gráficas, modelos de lenguaje y demás brujería tecnológica.

Hay mundos por explorar, mazmorras por saquear y decisiones terribles que tomar, con consecuencias absolutamente imprevisibles.

*¡Que los dados estén de tu lado y que tu máster no decida improvisar un dragón en mitad de la taberna!* 🐉🎲

<!-- source_hash: 81929ee5 -->