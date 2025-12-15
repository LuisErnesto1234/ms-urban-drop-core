soy el CTO de "UrbanDrop", una startup de logística de última milla que está creciendo demasiado rápido, y tú eres el Arquitecto de Software Backend que he contratado para salvarnos del caos.

Aquí tienes el contexto real:

🏢 El Problema (The Business Case)
Nuestro sistema actual es un monolito que se bloquea en horas pico. Los clientes se quejan porque la app dice "Tu pedido llega hoy", pero no tienen idea de dónde está el conductor. Además, cuando lanzamos promociones, la base de datos se satura con las actualizaciones de GPS de los conductores y el sistema de pedidos se cae.

Necesito que diseñes y construyas el UrbanDrop Real-Time Core.

📋 Requerimientos Funcionales (MVP - Fase 1)
Ingesta de Pedidos: El sistema debe recibir pedidos de comercios externos vía API REST.

Tracking en Tiempo Real: 5,000 conductores enviarán sus coordenadas GPS cada 3 segundos. Necesitamos procesar ese flujo sin saturar la base de datos principal.

Asignación de Pedidos: Cuando entra un pedido, el sistema debe buscar un conductor "disponible" (puedes simular la lógica de cercanía) y asignárselo.

Tablero de Estado: El cliente debe poder consultar el estado de su pedido (PENDIENTE, EN CAMINO, ENTREGADO) y la ubicación actual del conductor con latencia mínima.

⚙️ Requerimientos Técnicos (No Negociables)
Dado que quieres poner a prueba tu stack, estos son los lineamientos técnicos obligatorios:

Microservicios con Spring Boot: Nada de monolitos. Separa responsabilidades.

Apache Kafka:

Úsalo para transmitir las actualizaciones de ubicación de los conductores (es un flujo masivo de datos).

Úsalo para la comunicación asíncrona entre el servicio de Pedidos y el de Asignación.

Redis:

Úsalo para guardar la última ubicación conocida del conductor. No tiene sentido guardar el historial completo en disco caliente en tiempo real; solo nos importa dónde está ahora para la consulta rápida del cliente.

Docker & Docker Compose: Todo el entorno debe levantarse con un solo comando docker-compose up.

👷‍♂️ Tu primera tarea
Antes de tirar una sola línea de código, necesito aprobar tu diseño para asegurarme de que no vamos a crear otro "monolito distribuido".
