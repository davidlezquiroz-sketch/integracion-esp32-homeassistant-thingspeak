# Integración ESP32 + Home Assistant + ThingSpeak

**Parcial Final — IE8322 Tecnologías de Comunicación Moderna**
Institución Universitaria de Envigado (IUE)

Repositorio: `integracion-esp32-homeassistant-thingspeak`

---

## 1. Descripción del proyecto

Integración adicional sobre la solución IoT del trabajo final (*Sala de Sistemas IoT*): un
**ESP32** con firmware **ESPHome** adquiere temperatura y humedad de un sensor **DHT11**
(Zona 1, GPIO26) y las publica en **Home Assistant** mediante la API nativa de ESPHome.
Home Assistant gestiona las entidades y, con una **automatización** y un **`rest_command`**,
retransmite los valores a la nube **ThingSpeak** mediante **HTTP POST**, donde se almacenan en
los *Fields* de un canal y se visualizan históricamente.

## 2. Objetivo

Integrar Home Assistant con un servicio básico en la nube implementando los mecanismos de
comunicación, transmisión, almacenamiento y visualización de datos, y evidenciar el
funcionamiento de la cadena completa: **sensor → ESP32 → Home Assistant → ThingSpeak**.

## 3. Arquitectura

```mermaid
flowchart LR
    A[DHT11 Z1<br/>Temp + Humedad] -- "Bus de 1 hilo<br/>GPIO26" --> B[ESP32<br/>ESPHome<br/>sala-sistemas]
    B -- "API nativa ESPHome<br/>TCP 6053 cifrada, WiFi" --> C[Home Assistant<br/>Docker localhost:8123]
    C --> D[Automatización<br/>cada 1 min]
    D --> E[rest_command<br/>thingspeak_update]
    E -- "HTTPS POST /update<br/>field1, field2" --> F[(ThingSpeak<br/>Field1, Field2)]
    F --> G[Gráficos e<br/>histórico]
```

| Etapa (lineamientos) | Implementación | Archivo |
|---|---|---|
| 1. Adquisición | DHT11 Z1 en GPIO26, lectura cada 10 s | `ESPHome/esp32_esphome.yaml` |
| 2. Integración local | API nativa ESPHome cifrada → integración ESPHome de HA (por IP) | `ESPHome/esp32_esphome.yaml` |
| 3. Gestión | Entidades `sensor.sala_sistemas_*_z1`, automatizaciones y script | `HOME_ASSISTANT/automations.yaml`, `scripts.yaml` |
| 4. Comunicación HTTP | `rest_command.thingspeak_update` (POST) | `HOME_ASSISTANT/rest_command.yaml`, `configuration.yaml` |
| 5. Almacenamiento | Canal ThingSpeak: `field1` = temperatura, `field2` = humedad | `THINGSPEAK/channel_configuration.md` |
| 6. Visualización | Gráficos Field 1 / Field 2 e histórico (CSV / `feeds.json`) | `THINGSPEAK/screenshots/` |

### Correspondencia de variables

| Variable | Entidad Home Assistant | Field ThingSpeak |
|---|---|---|
| Temperatura (°C) | `sensor.sala_sistemas_temperatura_z1` | `field1` |
| Humedad (%) | `sensor.sala_sistemas_humedad_z1` | `field2` |

### Entorno de ejecución
Home Assistant y ESPHome corren en **Docker Desktop** (Windows) junto con InfluxDB y Grafana del
trabajo final (`localhost:8123` y `localhost:6052`). Como Docker Desktop no propaga mDNS, el
ESP32 se agrega a Home Assistant por IP y ESPHome usa `use_address` (secreto `esp32_ip`).

## 4. Hardware y conexión

| DHT11 (Zona 1) | ESP32-D (HW-463) |
|---|---|
| VCC (+) | 3V3 |
| DATA (S / OUT) | GPIO26 (D26) |
| GND (−) | GND |

Módulo DHT11 de 3 pines (trae resistencia *pull-up*). Para el parcial basta con el DHT11 de Z1;
el firmware conserva Z2–Z4 del trabajo final, que quedan sin valor si no se conectan.

## 5. Procedimiento

### 5.1 ESP32 con ESPHome
1. Firmware `ESPHome/esp32_esphome.yaml` (copia exacta de `sala-sistemas.yaml` del trabajo final),
   credenciales en `secrets.yaml` (ver `ESPHome/secrets.yaml.example`).
2. Primera carga por USB desde web.esphome.io (Chrome/Edge); posteriores por OTA desde
   `http://localhost:6052`.
3. Verificar en **LOGS**: `[dht] Got Temperature=…°C Humidity=…%` cada 10 s.

### 5.2 Integración con Home Assistant
1. *Ajustes > Dispositivos y servicios > ESPHome* → host = IP del ESP32, puerto 6053, clave `api_key`.
2. Entidades usadas: `sensor.sala_sistemas_temperatura_z1` y `sensor.sala_sistemas_humedad_z1`.

### 5.3 Canal ThingSpeak
1. *Channels > New Channel*: Field 1 = `Temperatura`, Field 2 = `Humedad`.
2. Copiar la **Write API Key** a `/config/secrets.yaml` (`thingspeak_write_api_key`).
3. Detalle en [`THINGSPEAK/channel_configuration.md`](THINGSPEAK/channel_configuration.md).

### 5.4 Modificaciones realizadas en Home Assistant
Los archivos de `HOME_ASSISTANT/` son la configuración completa realmente usada (`/config`).
Cambios agregados para este parcial (marcados con el encabezado *Parcial final IE8322*):

| Archivo | Cambio |
|---|---|
| `configuration.yaml` | `rest_command: !include rest_command.yaml` y `logger` en debug para `rest_command` (al final) |
| `rest_command.yaml` | **Nuevo**: servicio `thingspeak_update` (POST a `https://api.thingspeak.com/update`) |
| `automations.yaml` | **Nuevas**: `ThingSpeak - Enviar DHT11 Z1` (cada minuto) y `ThingSpeak - Alerta ESP32 desconectado` |
| `scripts.yaml` | **Nuevo**: `ThingSpeak - Enviar DHT11 Z1 (prueba manual)` |
| `secrets.yaml` (no versionado) | Clave `thingspeak_write_api_key` |

El resto (plantillas de control, InfluxDB, Google Home, panel `dashboards/sala_sistemas.yaml`)
pertenece al trabajo final y no se modificó.

Aplicar: *Herramientas para desarrolladores > YAML > Comprobar configuración* y reiniciar
(`docker compose restart homeassistant`).

### 5.5 Prueba y operación
1. Ejecutar el script **ThingSpeak - Enviar DHT11 Z1 (prueba manual)**: la notificación debe
   mostrar `HTTP 200 - entry_id N` (N > 0).
2. La automatización **ThingSpeak - Enviar DHT11 Z1** envía cada minuto (segundo 5), solo si ambos
   sensores tienen valor, y registra la respuesta en el **Registro** (logbook).

### 5.6 Límite de frecuencia
ThingSpeak (licencia gratuita) acepta 1 actualización cada 15 s por canal. Se envía 1 cada 60 s;
si ThingSpeak responde `0`, la entrada fue rechazada (frecuencia o API Key).

## 6. Seguridad de credenciales

- Ninguna clave real se versiona; los YAML usan `!secret`.
- `.gitignore` excluye `secrets.yaml` en cualquier carpeta, bases de datos, logs y binarios.
- Ejemplos con valores ficticios: [`secrets.yaml.example`](secrets.yaml.example),
  [`HOME_ASSISTANT/secrets.yaml.example`](HOME_ASSISTANT/secrets.yaml.example),
  [`ESPHome/secrets.yaml.example`](ESPHome/secrets.yaml.example).
- La Write API Key viaja en la cabecera HTTP `THINGSPEAKAPIKEY` sobre HTTPS, no en el payload.

```yaml
# Ejemplo de secrets.yaml (no incluir valores reales)
thingspeak_write_api_key: "REEMPLAZAR_CON_API_KEY"
```

## 7. Resultados

### Evidencias incluidas

| Evidencia (lineamientos) | Archivo | Marca temporal |
|---|---|---|
| 2. Entidades en Home Assistant (Z1: 27.0 °C, 59 %; ESP32 *Connected*) | [`EVIDENCIAS/02_home_assistant_entities.png`](EVIDENCIAS/02_home_assistant_entities.png) | — |
| 3. Automatización y REST Command | [`EVIDENCIAS/03_home_assistant_automation.png`](EVIDENCIAS/03_home_assistant_automation.png) | — |
| 3. Ejecución HTTP POST (`HTTP 200 - entry_id 22`) | [`EVIDENCIAS/04_http_post_execution.png`](EVIDENCIAS/04_http_post_execution.png) | 5 dic 2026, 10:18:05 a. m. |
| 4 y 5. Recepción y datos históricos en ThingSpeak (exportación del canal) | [`THINGSPEAK/data_history.csv`](THINGSPEAK/data_history.csv) | Columna `created_at` por registro |
| 4. Canal, Fields y gráficos en vivo | Acceso de lectura al canal 3610822 (Read API Key enviada por correo) | Tiempo real |

El archivo `data_history.csv` es la exportación directa del canal desde la API de ThingSpeak
(`/channels/3610822/feeds.csv`, zona horaria America/Bogota): cada fila es una entrada recibida
por HTTP POST desde Home Assistant con su marca de tiempo, `entry_id`, `field1` y `field2`.

### Resultados obtenidos (5 de diciembre de 2026)

Canal ThingSpeak **3610822** — https://thingspeak.mathworks.com/channels/3610822

| Indicador | Valor medido |
|---|---|
| Periodo registrado | 9:35 a. m. – 10:42 a. m. (hora de Colombia) en la exportación; el envío continúa |
| Entradas en el canal | 46 (45 con datos de sensor + 1 prueba inicial de la API Key solo con `status`) |
| Frecuencia de envío | 1 cada 60 s (`time_pattern` minuto, segundo 5) |
| Respuesta de ThingSpeak | `HTTP 200` con `entry_id` creciente (p. ej. `entry_id 22` a las 10:18:05) |
| Temperatura (`field1`) | mín. 24.9 °C, máx. 30.7 °C, promedio 27.5 °C |
| Humedad (`field2`) | mín. 53 %, máx. 99 %, promedio 61.6 % |

Observaciones:
- El DHT11 de Z1 no respondía en GPIO4 (`Communication failed`); se movió el cable de datos a
  **GPIO26** y se actualizó el firmware por OTA. Desde entonces las lecturas son continuas.
- Los picos de humedad (hasta 99 %) y temperatura (30.7 °C) corresponden a manipulación del
  sensor durante las pruebas.
- Las zonas Z2–Z4 del trabajo final no tienen sensor conectado en este montaje y aparecen como
  *Desconocido*; no intervienen en el envío a ThingSpeak.

## 8. Conclusiones

- La API nativa de ESPHome integra el ESP32 con Home Assistant sin broker intermedio y con cifrado,
  entregando entidades listas para automatizar.
- `rest_command` con plantillas Jinja2 permite retransmitir entidades de Home Assistant a un servicio
  REST en la nube sin código adicional, separando credenciales mediante `!secret`.
- Enviar cada 60 s respeta el límite de ThingSpeak (15 s) y evita entradas rechazadas.
- Registrar la respuesta HTTP (`entry_id`) en el *logbook* da trazabilidad extremo a extremo con
  marcas de tiempo, lo que permite validar que el dato del sensor llegó a la nube.
- La integración se agregó sin alterar la lógica existente: Home Assistant sigue siendo el punto de
  gestión local y ThingSpeak actúa como almacenamiento y consulta remota.

## 9. Guía de navegación del repositorio

```text
integracion-esp32-homeassistant-thingspeak/
├── README.md                        ← este documento
├── .gitignore                       ← excluye secrets.yaml y archivos temporales
├── secrets.yaml.example             ← ejemplo de secreto de ThingSpeak (valor ficticio)
├── ESPHome/
│   ├── esp32_esphome.yaml           ← firmware real del ESP32 (DHT11 Z1 en GPIO26)
│   └── secrets.yaml.example
├── HOME_ASSISTANT/
│   ├── configuration.yaml           ← configuración completa (incluye rest_command)
│   ├── automations.yaml             ← control del trabajo final + envío a ThingSpeak
│   ├── scripts.yaml                 ← scripts del trabajo final + prueba manual HTTP POST
│   ├── rest_command.yaml            ← HTTP POST a api.thingspeak.com/update
│   ├── scenes.yaml                  ← vacío (requerido por configuration.yaml)
│   ├── dashboards/sala_sistemas.yaml← panel referenciado por configuration.yaml
│   └── secrets.yaml.example
├── THINGSPEAK/
│   ├── channel_configuration.md     ← canal, Fields, correspondencia y payload
│   ├── data_history.csv             ← histórico exportado del canal (con created_at)
│   └── screenshots/                 ← 01..04 capturas del canal
└── EVIDENCIAS/                      ← 01..05 capturas de funcionamiento
```
