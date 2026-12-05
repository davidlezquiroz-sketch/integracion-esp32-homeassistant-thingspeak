# Capturas de ThingSpeak

Guardar aquí las capturas **con exactamente estos nombres** (PNG). En todas debe verse
una **etiqueta temporal** (reloj de Windows en la barra de tareas con fecha y hora, y/o
marcas de tiempo de ThingSpeak). No deben verse API Keys completas (recortar o tapar).

| Archivo | Qué debe mostrar | Etiqueta temporal |
|---|---|---|
| `01_channel_configuration.png` | Pestaña *Channel Settings*: nombre del canal, descripción, Channel ID | Reloj de Windows con fecha (pantalla completa) |
| `02_channel_fields.png` | *Channel Settings*: Field 1 = Temperatura y Field 2 = Humedad marcados | Reloj de Windows con fecha |
| `03_data_visualization.png` | *Private View*: gráficos Field 1 y Field 2 con varios puntos | Eje X de los gráficos (hora) + reloj de Windows; *Last entry: less than a minute ago* |
| `04_data_history.png` | `feeds.json` en el navegador o CSV exportado abierto, con varias filas | Columna `created_at` + reloj de Windows |

Este archivo y `.gitkeep` pueden conservarse junto a las imágenes.
