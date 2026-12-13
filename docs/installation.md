# Guía de instalación

← [Volver al inicio](../README.md)

## Requisitos

- n8n (probado con Community Edition 3.5.6, instalado con Docker)
- Una cuenta de Gmail que reciba los avisos del formulario web (el disparador filtra `from:netlify diagnostico`; hay que cambiar la búsqueda si se usa otro formulario)
- Una hoja de Google Sheets que hará de CRM
- Una clave de la API de Anthropic
- Un bot de Telegram y el identificador del chat donde debe escribir

## Arrancar n8n en local (Docker)

Ejemplo mínimo. Lo importante es publicar el puerto solo en el propio equipo, para que el editor no quede expuesto en la red:

```bash
docker volume create n8n_data
docker run -d --name n8n --restart unless-stopped \
  -p 127.0.0.1:5678:5678 \
  -e GENERIC_TIMEZONE=Europe/Madrid -e TZ=Europe/Madrid \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Abrir `http://localhost:5678` y crear la cuenta de administrador.

## Preparar los flujos

1. **Importar primero el gestor de errores:** *Create workflow* → `⋯` → *Import from file* → `workflows/AOS-00-SYS-01_gestor-de-errores.json`. Poner el identificador del chat en su paso de Telegram y publicarlo.
2. Importar igual `AOS-01-LEAD-01_recepcion-y-registro.json` y `AOS-01-LEAD-04_seguimiento-24h.json`.
3. **Crear credenciales propias** en n8n (Gmail, Google Sheets, API de Anthropic y Telegram) y elegirlas en cada paso que salga en rojo. Las credenciales solo se guardan en n8n, nunca en los archivos de los flujos.
4. **Crear el CRM:** una hoja de Google con dos pestañas, `Leads` y `Log`, cuyas cabeceras son las de [`kit/crm/crm-leads-columnas.csv`](../kit/crm/crm-leads-columnas.csv) y [`kit/crm/crm-log-columnas.csv`](../kit/crm/crm-log-columnas.csv).
5. **Rellenar el bloque `Config cliente`** en LEAD-01 y LEAD-04: cambiar `TU_ID_DE_HOJA_DE_GOOGLE`, `TU_TELEGRAM_CHAT_ID`, `correo@tuempresa.com`, el nombre del negocio y la firma.
6. **Adaptarlo al negocio:** sectores y puntos en `Puntuar` (ver [`kit/reglas-puntuacion.json`](../kit/reglas-puntuacion.json)), instrucciones de la IA en `Preparar petición IA` y `Preparar borrador IA` (ver [`kit/prompts/`](../kit/prompts/)) y el texto de `Enviar acuse`.
7. En LEAD-01 y LEAD-04: `⋯` → *Settings* → **Error Workflow** = el gestor de errores.

## Probar antes de ponerlo en marcha

1. **Desactivar** los pasos `Enviar acuse` y `Crear borrador`, para que no salga ningún correo real.
2. Ejecutar el flujo principal desde el **Manual Trigger** (la rama del examen).
3. Abrir la salida de `Corregir examen`: nota total, nota por campo y cada fallo con lo esperado y lo obtenido.
4. Para aprobar: spam y sector correctos en todos los casos, necesidad correcta en al menos 13 de 15 y ninguna respuesta mal formada. Si no aprueba, ajustar las instrucciones y repetir.
5. Borrar de la hoja las filas de prueba, volver a activar los dos pasos y publicar.
