# PROJECT BARREL ERP & POS - Comprehensive Restaurant Management System with AI and IoT Telemetry

🇬🇧 English | [🇪🇸 Español](README.es.md)
---

![Main app showcase image](docs/pb-principal.png)

**NOTICE:** For security reasons, this repository serves as a showcase/demo repository for an app currently deployed in production at a small restaurant. For this reason, the source code is not uploaded to this repository and only a few snippets will be shown. If you are part of a hiring team and wish to take a deeper look at this aspect to evaluate my candidacy, feel free to send an email to **jagaloren@gmail.com** with the subject "codigo GitHub Barrel". Thank you for your time and attention.


## Table of Contents

* [Context, problem and solution](#context-problem-and-solution)
* [What does this application do?](#what-does-this-application-do)
* [Architecture and Tech Stack](#architecture)
* [Technical decisions](#technical-decisions)
  * [Stateless Security and custom JWT filter](#stateless-security-and-custom-jwt-filter)
  * [AI Guardrails and memory management](#ai-guardrails-and-memory-management)
  * [Daemons, IoT and Server-Sent Events (SSE)](#daemons-iot-and-server-sent-events-sse)
  * [Orders, `Transactional` and `BigDecimal`](#orders-transactional-and-bigdecimal)
* [Snippets](#snippets)



## Context, problem and solution

This project originated during a Full Stack development course. Some time earlier, a friend opened a small restaurant and it occurred to me to ask him if he would like an application that solved a problem for him while allowing me to use it to study and include it in my portfolio.
What started as a mobile application for taking orders, after going through this course and needing to build a final project, became the Database, Spring Boot backend, and Astro frontend system that it is today.

## What does this application do?

It assists with the daily management of a restaurant by focusing on several critical areas.

1. **Inventory, cash register, and floor operations management:** Product sales system with recipe costing (bill of materials) and financial decimal precision (use of `BigDecimal`). It automatically deducts the quantities of products used (stock) to prepare each dish through a "recipe" system. Table order taking, billing, PDF receipt generation, and data charts. This is its primary function.

2. **Equipment status monitoring:** This idea came from my experience working in hospitality abroad. Sometimes, during busy periods of the workday, or due to a mistake or equipment wear and tear, a walk-in cooler door might not be properly closed or sealed. If this happens at a bad time, it can result in thousands of euros in inventory losses.

For this reason, I came up with the idea of implementing an **IoT system** within the program.
It is more of a proof of concept (PoC) than a fully implemented feature (it would have to be adapted to each business individually), but the idea is an alert system triggered from the back to the UI so that, as soon as something goes wrong, someone can fix it quickly.

**How does it work exactly in this case?** An **Arduino**-based system is implemented that, using a DHT11 sensor, collects temperature and humidity measurements every few seconds. The temperature must remain within a threshold and, if the values go outside of it, the backend sends an alert to the frontend via an SSE (Server-Sent Events) system, displaying a notification in the application's UI (User Interface).

![Screenshot of the frontend showing the alert](docs/pb-alerta.png)

**NOTE:** Since this system was demonstrated during the presentation, I figured it would be easier to play around with humidity rather than temperature in the *live demo*. That is why the code snippet will show the use of those values.

3. **Operational context assistance via AI respecting strict security rules and roles:** Waiters, floor staff, new hires... not everyone knows everything at all times. With this idea in mind (as well as the potential automation of orders via a mobile app and QR codes at the table), I implemented an assistant: a chatbot powered by **AI with *function calling***. This assistant is connected to the database and can be asked questions strictly and exclusively about the restaurant's context, such as dish recommendations or spec sheets, available stock, forecasts of dates with unusual customer traffic (we will get to this later), etc.

![Screenshot demonstrating a chatbot feature](docs/pb-demo-ia.png)

4. **Role differentiation and security:** A system of roles and privileges enforced through the use of tokens.
Since people with different roles work within the team, not everyone should or needs to access all data. For this reason, a role system has been implemented, designed with higher and lower privileges for the manager and employees under the policy that each person can access only the information necessary to best perform their job. An administrator can access everything (stock, invoices, metrics...), while an employee can only access the information relevant to their duties (current live stock, taking orders, processing payments...). This system follows the standard of **least privilege** possible for each role.

5. **Demand forecasting using external data (Web Scraping):** To centralize all operations into a single system — and as a proof of concept for cross-technology integration and adaptability — I developed a scraper in **Python with Playwright**. If the venue is located near a major crowd magnet (such as a stadium, a theater, or a large concert hall), this module automatically extracts the schedule of upcoming events in the area. This information is connected to the AI assistant, which queries it through its internal tools to warn the manager about dates with a high probability of customer surges and help plan purchases or shifts.

<br>

## Architecture

```mermaid
flowchart LR
    subgraph Client ["Frontend (Astro + Vanilla JS)"]
        UI[POS / ERP Touch Interface]
    end

    subgraph Server ["Backend (Java 17 + Spring Boot 4)"]
        SEC[Spring Security + JWT Filter]
        API[REST Controllers & Business Logic]
        AI[AI Agent - LangChain4j Tool]
        IOT_THREAD[Dedicated Thread jSerialComm + SseEmitter]
    end

    subgraph External_Data ["Persistence & Integrations"]
        DB[(MySQL - Stock, Recipes, Cash Register)]
        LLM[LLM API - OpenAI / Groq]
        SCRAPER[Python + Playwright Script]
        ARDUINO[Arduino + DHT11 Sensor]
    end

    UI <-->|HTTPS + Bearer JWT| SEC
    SEC --> API
    IOT_THREAD -.->|Live Chamber SSE Alerts| UI
    API <-->|JPA / BigDecimal| DB
    API <--> AI
    AI <-->|Function Calling| LLM
    AI -->|Queries Stock & Recipes| DB
    API -.->|Executes Process| SCRAPER
    SCRAPER -->|POST text/plain in Memory| AI
    ARDUINO -->|Serial Port| IOT_THREAD
    IOT_THREAD -->|In-Memory Telemetry| AI
```

<br>
<br>


### Tech Stack

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 4.0.5, Spring Data JPA, Log4j2, OpenPDF 3.0.3 |
| **Security** | Spring Security, JJWT 0.13.0 (*Stateless* authentication with *custom* filter) |
| **Database** | MySQL |
| **Frontend** | Astro, Vanilla JavaScript, CSS (Dark touch UI for hospitality) |
| **AI & Automation** | LangChain4j 0.35.0 (`@Tool` *Function Calling* with OpenAI / Groq), Python + Playwright |
| **IoT & Real-Time** | Arduino + DHT11 Sensor, `jSerialComm` 2.11.4, `SseEmitter` (Server-Sent Events) |

<br>
<br>


## Technical decisions

### *Stateless* Security and custom JWT filter
Upon login to the application, the backend generates an expiring token that is sent to the frontend and stored as a *cookie*. In every HTTP request, as a *bearer* header, this token is sent to the backend. Spring Security intercepts this header, verifies the signature, expiration, and corresponding role, thus allowing or denying requests to the *endpoint* according to the custom rules stipulated in the security filter.

### AI Guardrails and memory management
To prevent the chatbot from hallucinating data or performing tasks it shouldn't (yes, the McDonald's meme can become a real issue), the assistant is constrained by a restrictive system prompt and a low model temperature. This, along with the use of *Tools*, ensures the bot provides reliable responses bounded to its context.

Furthermore, ephemeral data (such as data extracted by the *scraper*) or real-time telemetry from the Arduino are queried directly from memory using *Tools*, thereby avoiding unnecessary overhead on the database.

### Daemons, IoT and Server-Sent Events (SSE)
For IoT telemetry with Arduino, a dedicated background thread is used that, conceptually, operates like a *daemon*. This is necessary for the backend to continue operating properly, as the serial port reading process with `jSerialComm` is blocking.
If values go outside the threshold, a notification is sent to the frontend via SSE. This was designed this way to avoid overloading the system with constant requests to an *endpoint* and ensure real network traffic only occurs when there is a valid reason for it.

### Orders, `Transactional` and `BigDecimal`
When confirming orders, one challenge is the persistence process. We cannot afford to save data line by line only to find out at the very end that an ingredient is out of stock or that some step throws an error. Therefore, the critical part of the transaction is annotated with `@Transactional`. This way, the entire block of code executes as a single unit and, if an error occurs on any line, an automatic *rollback* is performed, ensuring data integrity.
Another small practice that proves indispensable is the use of `BigDecimal` for everything related to monetary values. Small rounding errors, if dealing with a high cash flow, can translate into huge losses in the not-so-long term. To prevent this exact issue, `BigDecimal` is used, achieving exact decimal precision in every monetary operation.


<br>
<br>

## Snippets

### Management with `@Transactional` and recipe costing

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

### Telemetry with Arduino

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

### AI Tools (Function Calling with LangChain4j)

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
