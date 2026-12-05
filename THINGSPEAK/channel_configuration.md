# Configuración del canal ThingSpeak

## 1. Identificación del canal

| Parámetro | Valor |
|---|---|
| Nombre del canal | `ESP32 DHT11 - Home Assistant IE8322` *(ajustar si se usa otro nombre)* |
| Channel ID | `REEMPLAZAR_CON_CHANNEL_ID` |
| Descripción | Temperatura y humedad del sensor DHT11 (ESP32 + ESPHome) reenviadas desde Home Assistant por HTTP POST |
| Acceso | Privado (lectura con Read API Key) — o público temporal durante la evaluación |
| Enlace al canal | `https://thingspeak.mathworks.com/channels/REEMPLAZAR_CON_CHANNEL_ID` |
| Zona horaria de la cuenta | America/Bogota (GMT-5) — *Account > My Profile > Time Zone* |

> Las API Keys **no** se publican en este repositorio. La Write API Key se guarda en
> `/config/secrets.yaml` de Home Assistant (`thingspeak_write_api_key`). La Read API Key
> se entrega únicamente en el correo al docente.

## 2. Definición de Fields

| Field | Nombre en ThingSpeak | Unidad | Rango DHT11 | Precisión |
|---|---|---|---|---|
| `field1` | Temperatura | °C | 0 – 50 °C | ±2 °C, 1 decimal |
| `field2` | Humedad | % HR | 20 – 90 % HR | ±5 % HR, entero |

Los Fields 3 a 8 no se usan (casillas desmarcadas en *Channel Settings*).

## 3. Correspondencia Home Assistant ↔ ThingSpeak

| Variable física | Entidad ESPHome (`esp32_esphome.yaml`) | `entity_id` en Home Assistant | Parámetro HTTP | Field ThingSpeak |
|---|---|---|---|---|
| Temperatura | `sensor: dht > temperature` (`name: "Temperatura Z1"`, GPIO26) | `sensor.sala_sistemas_temperatura_z1` | `field1` | Field 1 – Temperatura |
| Humedad | `sensor: dht > humidity` (`name: "Humedad Z1"`, GPIO26) | `sensor.sala_sistemas_humedad_z1` | `field2` | Field 2 – Humedad |

El `entity_id` se forma como `sensor.<friendly_name del dispositivo>_<nombre del sensor>`
(`Sala Sistemas` + `Temperatura Z1` → `sensor.sala_sistemas_temperatura_z1`).

## 4. Configuración de recepción

- **Endpoint:** `POST https://api.thingspeak.com/update`
- **Autenticación:** Write API Key en la cabecera HTTP `THINGSPEAKAPIKEY`
  (equivalente al parámetro `api_key`).
- **Content-Type:** `application/x-www-form-urlencoded`
- **Origen:** servicio `rest_command.thingspeak_update` (`HOME_ASSISTANT/rest_command.yaml`)
  invocado por la automatización `ThingSpeak - Enviar DHT11 Z1` (`HOME_ASSISTANT/automations.yaml`).
- **Frecuencia:** 1 envío por minuto (límite de cuenta gratuita: 1 cada 15 s).
- **Respuesta:** ThingSpeak responde `HTTP 200` con el número de entrada creada
  (`entry_id`, p. ej. `57`). Si responde `0`, la actualización fue rechazada
  (envío antes de 15 s o API Key incorrecta).
- **Marca de tiempo:** la asigna ThingSpeak al recibir el dato (`created_at`, UTC; se
  muestra en la zona horaria de la cuenta).

## 5. Ejemplo de payload (sin API Keys reales)

Solicitud HTTP generada por Home Assistant:

```http
POST /update HTTP/1.1
Host: api.thingspeak.com
THINGSPEAKAPIKEY: REEMPLAZAR_CON_API_KEY
Content-Type: application/x-www-form-urlencoded

field1=24.5&field2=61
```

Plantilla que produce ese cuerpo (`rest_command.yaml`):

```jinja
field1={{ states('sensor.sala_sistemas_temperatura_z1') | float(0) | round(1) }}&field2={{ states('sensor.sala_sistemas_humedad_z1') | float(0) | round(0) | int }}
```

Equivalente con `curl` para pruebas manuales:

```bash
curl -X POST "https://api.thingspeak.com/update" \
  -H "THINGSPEAKAPIKEY: REEMPLAZAR_CON_API_KEY" \
  -d "field1=24.5" -d "field2=61"
# Respuesta: número de entrada (p. ej. 58) o 0 si fue rechazada
```

Respuesta del servicio registrada en Home Assistant (Registro / logbook):

```text
ThingSpeak HTTP POST: HTTP 200 - entry_id 58 | field1=24.5 °C, field2=61 %
```

## 6. Visualización y lectura de datos

- **Gráficos:** *Private View* / *Public View* del canal → *Field 1 Chart* (Temperatura) y
  *Field 2 Chart* (Humedad). Opciones recomendadas: *Results* = 60, *Dynamic* = true,
  tipo *line*, título y etiquetas de eje en español.
- **Widgets opcionales:** *Gauge* o *Numeric Display* para el último valor.
- **Histórico:** *Data Import / Export > Export* (CSV con columna `created_at`) o API de lectura:

```text
https://api.thingspeak.com/channels/REEMPLAZAR_CON_CHANNEL_ID/feeds.json?api_key=REEMPLAZAR_CON_READ_API_KEY&results=20
https://api.thingspeak.com/channels/REEMPLAZAR_CON_CHANNEL_ID/fields/1.json?api_key=REEMPLAZAR_CON_READ_API_KEY&results=20
```

## 7. Capturas asociadas (`THINGSPEAK/screenshots/`)

| Archivo | Contenido |
|---|---|
| `01_channel_configuration.png` | *Channel Settings*: nombre, descripción, Channel ID |
| `02_channel_fields.png` | Fields 1 y 2 habilitados con sus nombres |
| `03_data_visualization.png` | Gráficos de Field 1 y Field 2 con datos recibidos |
| `04_data_history.png` | Registros con marca de tiempo (`created_at`) — CSV exportado o `feeds.json` |
