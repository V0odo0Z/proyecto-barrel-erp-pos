# PROYECTO BARREL ERP & POS - Sistema Integral de Gestión de Restauración con IA y Telemetría IoT

[🇬🇧 English](README.md) | 🇪🇸 Español
---


![Imagen principal de presentación de la app](docs/pb-principal.png)

**AVISO:** Por motivos de seguridad, este repositorio funciona como un repositorio escaparate/demo de una app actualmente desplegada en producción en un pequeño restaurante. Por este motivo, el código no estará subido en este repositorio y solo se mostrarán algunos *snippets*. Si forma usted parte de un equipo de selección y desea ver más a fondo este aspecto para valorar mi candidatura, siéntase libre de escribir un mail a **jagaloren@gmail.com** con el asunto "codigo GitHub Barrel". Gracias por su tiempo y atención.


## Índice

* [Contexto, problema y solución](#contexto-problema-y-solución)
* [¿Qué hace esta aplicación?](#qué-hace-esta-aplicación)
* [Arquitectura y Stack Tecnológico](#arquitectura)
* [Decisiones técnicas](#decisiones-técnicas)
  * [Seguridad *Stateless* y filtro JWT personalizado](#seguridad-stateless-y-filtro-jwt-personalizado)
  * [Guardarraíles en la IA y gestión de memoria](#guardarraíles-en-la-ia-y-gestión-de-memoria)
  * [Daemons, IoT y Server-Sent Events (SSE)](#daemons-iot-y-server-sent-events-sse)
  * [Pedidos, `@Transactional` y `BigDecimal`](#pedidos-transactional-y-bigdecimal)
* [Snippets](#snippets)



## Contexto, problema y solución

Este proyecto tiene su origen en un curso de desarrollo Full Stack. Un tiempo antes, un amigo abrió un pequeño restaurante y se me ocurrió preguntarle si querría una aplicación que a él le solucionara algún problema y, a la vez, yo pudiera usarla para estudiar y meterla en mi portafolio.
Lo que empezó como una aplicación móvil para tomar comandas, tras pasar por este curso y necesitar hacer un proyecto final, se convirtió en un sistema de base de datos, backend en Spring Boot y frontend con Astro que es ahora.

## ¿Qué hace esta aplicación?

Ayuda con la gestión diaria de un restaurante enfocándose en varios puntos críticos.

1. **Gestión de inventario, caja y operativa de sala:** Sistema de ventas de productos con escandallo y precisión decimal financiera (uso de `BigDecimal`). Descuenta automáticamente las cantidades de los productos utilizados (stock) para elaborar cada plato mediante un sistema de "recetas". Toma de comandas por mesas, cobro, generación de tickets en PDF y gráficas de datos. Esta es su labor principal.

2. **Control de estado de los equipos:** Esta idea surgió de mi experiencia trabajando en hostelería en el extranjero. A veces, en momentos de mucha agitación durante la jornada laboral, o por algún error o desgaste del equipo, alguna puerta de alguna cámara puede no quedar bien cerrada o mal sellada. Si esto pasa en un mal momento, puede producir pérdidas de miles de euros en inventario.

Por esta razón, se me ocurrió implementar un **sistema IoT** dentro del programa.
Es más una prueba de concepto (PoC) que una característica completamente implementada (habría que adaptarlo a cada negocio de forma individual), pero la idea es un sistema de avisos lanzados desde el back a la UI para que, en cuanto algo vaya mal, alguien pueda ponerle solución rápida.

**¿Cómo funciona exactamente en este caso?** Hay implementado un sistema basado en **Arduino** que, mediante un sensor DHT11 recoge mediciones de temperatura y humedad cada pocos segundos. La temperatura ha de mantenerse en un umbral y si los valores se salen de este, el backend lanza un aviso al frontend mediante un sistema SSE (Server-Sent Events) y sale un aviso en la UI (Interfaz de Usuario) de la aplicación.

![Foto del front con el aviso](docs/pb-alerta.png)

**NOTA:** Como este sistema se demostró en la presentación, deduje que sería más sencillo jugar con la humedad que con la temperatura en el *live demo*. Por eso en el snippet del código se verá el uso de esos valores.

3. **Ayuda con el contexto operativo mediante IA respetando reglas de seguridad estrictas y roles:** Camareros, personal de sala, nuevas contrataciones... no todo el mundo sabe todo en todo momento. Con esta idea en mente (y la de posible automatización de pedidos mediante una app móvil y códigos QR en la mesa) implementé un asistente. Un chatbot con **IA con *function calling***. Este asistente está conectado a la BBDD y se le pueden hacer preguntas única y exclusivamente sobre el contexto del restaurante tales como recomendaciones o ficha técnica de platos, stock disponible, pronóstico de fechas con flujo anormal de clientes (más adelante llegaremos a esto), etc.

![Foto demostración del chatbot](docs/pb-demo-ia.png)

4. **Diferenciación de roles y seguridad:** Sistema de roles y privilegios instaurados mediante el uso de tokens.
Al trabajar gente con distintos papeles dentro del equipo, no todo el mundo debe ni necesita acceder a todos los datos. Por este motivo, se ha implementado un sistema de roles, pensados con mayores y menores privilegios, para el gerente y los trabajadores bajo la política de que cada uno pueda acceder únicamente a la información necesaria para desarrollar de la mejor manera su trabajo. Un administrador podrá acceder a todo (stock, facturas, métricas...) mientras que un trabajador solo podrá acceder a la información que le corresponda para desarrollar su labor (stock real en el momento, tomar comandas, realizar cobros...). Este sistema sigue el estándar de **mínimo privilegio** posible para cada rol.

5. **Previsión de demanda mediante uso de datos externos (Web Scraping):** Para centralizar toda la operativa en un único sistema — y como prueba de concepto de integración entre tecnologías y demostración de adaptabilidad —, desarrollé un scraper en **Python con Playwright**. Si el local se encuentra cerca de un foco de afluencia (como un estadio, un teatro o una sala de conciertos), este módulo extrae automáticamente el calendario de próximos eventos de la zona. Esta información queda conectada al asistente de IA, que la consulta mediante sus herramientas internas para advertir al gerente sobre fechas con alta probabilidad de picos de clientes y ayudarle a planificar compras o turnos.

<br>

## Arquitectura

```mermaid
flowchart LR
    subgraph Cliente ["Frontend (Astro + Vanilla JS)"]
        UI[Interfaz Táctil POS / ERP]
    end

    subgraph Servidor ["Backend (Java 17 + Spring Boot 4)"]
        SEC[Spring Security + Filtro JWT]
        API[Controladores REST & Lógica de Negocio]
        AI[Agente IA - LangChain4j Tool]
        IOT_THREAD[Hilo Dedicado jSerialComm + SseEmitter]
    end

    subgraph Datos_Externos ["Persistencia e Integraciones"]
        DB[(MySQL - Stock, Recetas, Caja)]
        LLM[API LLM - OpenAI / Groq]
        SCRAPER[Script Python + Playwright]
        ARDUINO[Arduino + Sensor DHT11]
    end

    UI <-->|HTTPS + Bearer JWT| SEC
    SEC --> API
    IOT_THREAD -.->|Alertas Cámara SSE en Vivo| UI
    API <-->|JPA / BigDecimal| DB
    API <--> AI
    AI <-->|Function Calling| LLM
    AI -->|Consulta Stock y Recetas| DB
    API -.->|Ejecuta Proceso| SCRAPER
    SCRAPER -->|POST text/plain en Memoria| AI
    ARDUINO -->|Puerto Serie| IOT_THREAD
    IOT_THREAD -->|Telemetría en Memoria| AI
```

<br>
<br>


### Stack Tecnológico

| Capa | Tecnologías y librerías |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 4.0.5, Spring Data JPA, Log4j2, OpenPDF 3.0.3 |
| **Seguridad** | Spring Security, JJWT 0.13.0 (Autenticación *stateless* con filtro *custom*) |
| **Base de Datos** | MySQL |
| **Frontend** | Astro, Vanilla JavaScript, CSS (Interfaz oscura táctil para hostelería) |
| **IA & Automatización** | LangChain4j 0.35.0 (`@Tool` *Function Calling* con OpenAI / Groq), Python + Playwright |
| **IoT & Tiempo Real** | Arduino + Sensor DHT11, `jSerialComm` 2.11.4, `SseEmitter` (Server-Sent Events) |

<br>
<br>


## Decisiones técnicas

### Seguridad *Stateless* y filtro JWT personalizado
Al hacer el *login* en la aplicación, desde el backend se genera un token caduco que se envía al frontend y se guarda como una *cookie*. En cada petición HTTP, como cabecera *bearer*, este token es enviado al backend. Spring Security intercepta esta cabecera, comprueba la firma, la caducidad y a qué rol corresponde, permitiendo así, o denegando, las peticiones al *endpoint* conforme las reglas personalizadas estipuladas en el filtro de seguridad.

### Guardarraíles en la IA y gestión de memoria
Para evitar que el chatbot alucine con datos o ejecute tareas que no debe (sí, el meme de McDonald's puede convertirse en una problemática real) el asistente está acotado con un *system prompt* restrictivo y una temperatura de modelo baja. Esto, junto con el uso de *Tools*, propicia que el bot dé respuestas fidedignas y acotadas a su contexto.

Además, los datos efímeros (como los extraídos por el *scraper*) o la telemetría en tiempo real del Arduino, son consultados directamente desde memoria con las *Tools*, evitando así sobrecargas innecesarias a la BBDD.

### Daemons, IoT y Server-Sent Events (SSE)
Para el uso de telemetría IoT con Arduino, se usa un hilo dedicado en segundo plano que, conceptualmente, trabaja como un *daemon*. Esto es necesario para que el backend siga operando de manera correcta, ya que el proceso de lectura del puerto serie con `jSerialComm` es bloqueante.
Si los valores se salen del umbral, se manda un aviso al frontend mediante SSE. Esto se hizo así para no sobrecargar el sistema con constantes peticiones a un *endpoint* y que solo haya tráfico de red real cuando haya una justificación para ello.

### Pedidos, `Transactional` y `BigDecimal`
Al confirmar los pedidos, un problema es el proceso de persistencia. No podemos permitir ir guardando datos con cada línea de código y que al final del todo falte cantidad de algún ingrediente o alguna parte dé un error. Por eso, la parte crítica de la transacción está anotada con `@Transactional`. De esta forma toda esta parte del código se ejecuta como un bloque y, si hay un error en alguna línea, se hace un *rollback* automático, asegurando la integridad de los datos.
Otra pequeña práctica que resulta indispensable es el uso de `BigDecimal` en todo lo relacionado al tema monetario. Pequeños errores de redondeo, si tenemos un flujo de caja abultado, pueden traducirse en enormes pérdidas a no tan largo plazo. Para evitar exactamente esto, está el uso de `BigDecimal`, con el que conseguimos precisión decimal exacta en cada operación monetaria.


<br>
<br>

## Snippets

### Gestión con `@Transactional` y escandallo

```java
@Transactional
public String guardarComanda(ComandaDTO comanda) {

    Optional<Pedido> cuentaExistente = pedidoRepository.buscarPedidoActivo(comanda.getPuntoVentaId());
    Pedido pedidoActual;

    if (cuentaExistente.isPresent()) {
        logger.info("Se ha encontrado el pedido ID: {} para la mesa {}",
                cuentaExistente.get().getId(), comanda.getPuntoVentaId());
        pedidoActual = cuentaExistente.get();
    } else {
        logger.warn("No se encontró pedido activo para la mesa {}. Se creará uno nuevo.",
                comanda.getPuntoVentaId());
        Pedido nuevoPedido = new Pedido();
        nuevoPedido.setFecha(LocalDateTime.now());
        nuevoPedido.setEstado("PENDIENTE");

        Punto_venta mesa = pvr.findById(comanda.getPuntoVentaId())
                .orElseThrow(() -> new RuntimeException("Mesa no encontrada con ID: " + comanda.getPuntoVentaId()));

        nuevoPedido.setPuntoVenta(mesa);
        pedidoActual = pedidoRepository.save(nuevoPedido);
    }

    for (ProductoDTO item : comanda.getItems()) {
        Detalle_pedido detalle = new Detalle_pedido();
        detalle.setPedido(pedidoActual);

        Producto producto = pr.findById(item.getId())
                .orElseThrow(() -> new RuntimeException("Producto con ID " + item.getId() + " no encontrado"));

        detalle.setProducto(producto);
        detalle.setCantidad(item.getCantidad());
        detalle.setPrecioUnitario(item.getPrecioActual());

        detallePedidoRepository.save(detalle);
    }

    restarCantidadIngrediente(comanda.getItems());

    logger.info("Metodo guardarComanda completado para el pedido #{}", pedidoActual.getId());
    return "Pedido #" + pedidoActual.getId() + " guardado con éxito";
}
```

### Telemetría con Arduino
```cpp
#include "DHT.h"

#define DHTPIN 2     // El pin de conexion del cable de DATA
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(9600);
  dht.begin();
}

void loop() {
  delay(2000); // El DHT11 necesita 2 segundos entre lecturas
  float h = dht.readHumidity();
  float t = dht.readTemperature();

  if (isnan(h) || isnan(t)) {
    Serial.println("Error al leer el sensor!");
    Serial.print("%  Temperatura: "); Serial.print(t); Serial.println("°C");
    return;
  }

  Serial.print("H:"); Serial.print(h);
  Serial.print(" T:"); Serial.print(t);
  Serial.println();
}

```

### Herramientas de IA (*Function Calling* con LangChain4j)

```java
@Tool("Consulta la ficha técnica completa de los platos: muestra el nombre del plato, sus ingredientes, cantidades y notas de preparación.")
public String obtenerFichaTecnicaPlatos() {
    return recetaRepository.findAll().stream()
        .map(receta -> {
            var dto = recetaService.recetaToDTO(receta);
            return String.format("PLATO: %s | INGREDIENTE: %s | CANTIDAD: %s %s | NOTAS: %s",
                receta.getProducto().getNombre(),
                dto.getNombreIngrediente(),
                dto.getCantidad(),
                dto.getUnidadMedida(),
                dto.getNotas() != null ? dto.getNotas() : "Sin notas"
            );
        })
        .collect(Collectors.joining("\n"));
}

@Tool("Herramienta que devuelve un texto plano con los eventos de un estadio cercano. Consúltala para saber posibles fechas con mayor afluencia de clientes. Responde incluyendo el evento y la fecha por la que se espera más clientela.")
public String datosScrapper() {
    String datos = getDataScrapper();
    if (datos == null || datos.trim().isEmpty()) {
        return "No hay eventos programados próximamente en el estadio.";
    }
    return datos;
}

@Tool("Herramienta que devuelve las mediciones, recogidas de un microcontrolador en el almacén del stock, de temperatura y humedad.")
public String datosSensor() {
    return "Datos de temperatura y humedad: \nTemperatura: " 
        + arduinoService.getDatoTemperaturaTratado() + "ºC" 
        + " Humedad: " + arduinoService.getDatoHumedadTratado() + "%";
}
```
