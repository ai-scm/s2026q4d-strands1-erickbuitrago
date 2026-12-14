# Strands frente a los servicios de agentes administrados en AWS

## Qué es Strands

Strands es un framework de código abierto creado por AWS que permite construir y orquestar uno o varios agentes desde nuestro propio código. La gran ventaja de usarlo es que nos da libertad y control total sobre lo que queremos que haga el agente, cómo razona y qué herramientas utiliza.

Con Strands podemos conectar nuestro agente con servicios propios de Amazon, como bases de conocimiento o funciones en la nube, pero también podemos crear nuestras propias herramientas a la medida o conectarnos a APIs externas fuera de AWS. Además, al ser código abierto, es gratuito y podemos ejecutarlo y probarlo de forma local sin depender de una plataforma cerrada.

## Qué ofrecen los servicios administrados de AWS

En AWS existen servicios administrados donde la plataforma se encarga de manejar la infraestructura y gran parte de la lógica por detrás. Entre ellos encontramos opciones con distintos niveles de gestión:

* **Amazon Q** es un asistente listo para usar en tareas muy puntuales de empresa o desarrollo, donde todo viene configurado de fábrica para ese propósito.
* **Amazon Bedrock Agents** permite crear agentes desde la consola definiendo instrucciones y conectando acciones, dejando que AWS maneje automáticamente el flujo de razonamiento y la orquestación sin tener que programar el ciclo del agente.
* **Amazon Bedrock AgentCore** funciona como una plataforma administrada para llevar agentes a producción con seguridad, memoria, monitoreo y escalado listos, permitiendo ejecutar agentes creados con frameworks como Strands sin preocuparse por los servidores.

## Cuál es la diferencia principal

La diferencia está en el equilibrio entre comodidad y libertad.

Los servicios administrados como Amazon Q o Bedrock Agents son muy rápidos de poner en marcha porque ya vienen listos y resuelven tareas específicas con poca configuración. Sin embargo, al venir tan empaquetados, siguen reglas definidas por la plataforma y no siempre permiten la personalización profunda que un proyecto necesita cuando queremos integrar lógica muy propia, varios proveedores o herramientas fuera de la nube de AWS.

Ahí es donde destaca Strands. Al trabajar directamente con el framework se tiene el control completo del agente, se puede elegir qué modelo usar como cerebro, diseñar exactamente qué herramientas tiene a su alcance y decidir cómo guarda su memoria o cómo interactúa con otros sistemas.

## Cuándo elegir cada uno

* **Servicios administrados:** Ideales cuando buscamos rapidez, tenemos un caso de uso estándar dentro de AWS y preferimos que la plataforma gestione la orquestación sin mantener código de control.
* **Strands:** La mejor opción cuando necesitamos personalizar cada paso del agente, integrar herramientas propias o externas sin atarnos a un solo proveedor y hacer pruebas locales de forma gratuita antes de llevarlo a producción.