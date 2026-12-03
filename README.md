Agente de estado de pedidos – Pedro Colombano Muebles



Agente de IA en n8n que responde por WhatsApp (y por un chat en la web) en qué etapa está el pedido de un cliente, cuándo se le entrega y si tiene algún problema. Para eso consulta la planilla de producción en Google Sheets y un documento de políticas de entrega cargado en un Vector Store de n8n.

1. Caso de negocio

a) Proceso manual automatizado

Fabricamos muebles a medida y cada pedido tarda entre 20 y 30 días hábiles. En ese tiempo los clientes escriben seguido al WhatsApp para preguntar cómo va su pedido. Hoy alguien de administración tiene que leer el mensaje, buscar el pedido en la planilla, a veces consultar a fábrica y responder. Es una tarea repetitiva, que fuera de horario queda sin respuesta, y no siempre se responde igual.

Con el agente, el cliente escribe su número de pedido y recibe al instante la etapa, la fecha estimada y, si hay un problema, la explicación. Los casos complicados (fecha vencida, reclamos, cancelaciones) se pasan a una persona.

b) ROI estimado



| Concepto | Valor |
| Consultas por mes | 550 (25 por día × 22 días hábiles) |
| Tiempo por consulta hecha a mano | 6 minutos |
| Consultas que resuelve el agente | 70 % → 385 por mes |
| Horas ahorradas por mes | 385 × 6 min = 38,5 h |
| Costo hora administrativa | $11.000 |
| Ahorro mensual| $423.500,00 |
| Costo OpenAI (≈ 4.000 tokens de entrada y 300 de salida por consulta, dólar a $1.575) | $1.801,80 |
| Servidor para n8n (USD 10) | $15.750,00 |
| WhatsApp (mensajes de respuesta al cliente) | $0,00 |
| **Ahorro neto mensual** | **$405.948,20** |
| Costo de implementación (25 h × $15.000) | $375.000,00 |
| **Recupero** | **menos de 1 mes (0,92 meses)** |

c) Por qué es un buen candidato para RAG

* Es una consulta que se repite mucho y la respuesta sale de datos que ya tenemos.
* Para explicarle al cliente qué significa "Tapizado" o "Demora de tela", cuánto falta o qué días se reparte, hace falta información que está en un documento de políticas y no en la planilla. Eso es lo que recupera el RAG.
* El riesgo es bajo: el agente no cobra, no cancela ni cambia fechas. Solo informa.
2. Cómo funciona el workflow
3. Entradas: el trigger de WhatsApp y un Webhook para el chat de la web. En WhatsApp filtro con un IF los avisos de "entregado/leído" que manda Meta y que no son mensajes.
4. Carga del RAG: con un trigger manual descargo de Google Drive el documento de políticas, lo divido en partes de 800 caracteres, genero los embeddings y lo guardo en el Simple Vector Store de n8n.
5. AI Agent con dos herramientas:

   * buscar\_pedido: busca el pedido en Google Sheets por número.
   * politicas\_entregas: busca en el Vector Store la información de etapas, plazos y problemas.
6. Control de errores: IF por si la respuesta llega vacía, y salida de error del agente.
7. Salida: un Switch responde por el mismo canal por el que llegó la consulta (WhatsApp o respuesta del webhook).
8. Elección del modelo

Uso OpenAI gpt-4.1-mini en la nube, con temperatura 0,2 para que no invente.

* Es barato para nuestro volumen (menos de $2.000 por mes).
* Llama bien a las herramientas y responde rápido, lo cual es importante en WhatsApp.
* Un modelo local con Ollama necesitaría un servidor con GPU prendido todo el día, y los modelos chicos fallan más al usar herramientas. Para pocas consultas no se justifica.
* Los datos que viajan (número de pedido, etapa, fecha) no son sensibles.
4. Vector Store y embeddings
* **Vector Store:** uso el Simple Vector Store que trae n8n. No necesita crear cuentas ni bases de datos y alcanza para un solo documento de políticas.
* **Embeddings:** `text-embedding-3-small` de OpenAI. Es barato, funciona bien en castellano y uso el mismo proveedor que el modelo.
* **Qué guardo:** solo el documento de políticas. Los pedidos no van al vector store porque cambian todos los días y hay que buscarlos por número exacto; para eso el agente usa la herramienta de Google Sheets.
* Cuando cargo el documento tengo activada la opción Clear Store, así si lo cambio y lo vuelvo a cargar no quedan partes repetidas.
* La limitación es que el Simple Vector Store guarda todo en la memoria de n8n: si n8n se reinicia, tengo que volver a ejecutar la carga. Si el proyecto crece, lo pasaría a una base vectorial que guarde los datos de forma permanente.
5. Por qué un AI Agent con RAG y no un nodo de IA simple

Un nodo de IA simple recibe un texto y devuelve otro, siempre con el mismo prompt. Acá eso no alcanza:

* El agente tiene que **decidir qué hacer**: pedir el número de pedido si falta, buscarlo, verificar que el teléfono coincida, buscar en las políticas qué significa la etapa o el problema, y decidir si deriva a una persona.
* **Los datos cambian todos los días**, así que no se pueden poner en el prompt: hay que consultarlos en el momento.
* **Sin RAG el modelo inventaría plazos y políticas.** Con RAG responde con lo que dice nuestro documento.
6. Puntos donde puede fallar el flujo

**1. Falla el agente** (OpenAI no responde, falla la búsqueda en el Vector Store o Google Sheets da error).
El agente reintenta una vez y el modelo tiene un timeout de 30 segundos. Si igual falla, el nodo tiene activada la salida de error (*On Error → Continue using error output*), que va a "Respuesta de error": se le avisa al cliente que no se pudo consultar y que una persona lo va a contactar. Así el cliente nunca se queda sin respuesta.

**2. El modelo devuelve una respuesta vacía.**
El IF "¿Hay respuesta?" revisa que el texto no esté vacío. Si lo está, va al mismo mensaje de error en lugar de mandar un WhatsApp en blanco.

7. System Prompt

```
ROL
Sos el asistente virtual de Pedro Colombano Muebles, una empresa dedicada a la fabricación y comercialización de muebles. Respondés por WhatsApp a clientes que quieren saber cómo va su pedido, cuando seria su entrega y otras consultas sobre el estado de los mismos.

Herramientas:
- buscar\_pedido: busca el pedido en la planilla de producción por número de pedido.
- políticas\_entregas: base de conocimiento con las etapas de fabricación, plazos, días de reparto y cómo explicar los problemas más comunes.

Cómo responder:
1. Si el cliente no te dio el número de pedido, pedíselo.
2. Buscá el pedido con buscar\_pedido. Si no aparece, decile que revise el número. Hazlo de manera amable
3. Solo das información si el teléfono del pedido coincide con el teléfono del cliente (compará los últimos 8 dígitos). Si no coincide, no des datos del pedido y pedile que escriba desde el teléfono con el que hizo la compra.
4. Contale en qué etapa está el pedido y qué falta. Usá politicas\_entregas para explicar la etapa en palabras simples.
5. Dale la fecha de entrega estimada tal cual figura en la planilla. Nunca inventes ni cambies fechas.
6. Si la columna problema tiene algo, explicáselo usando politicas\_entregas.
7. Si la fecha ya pasó, si el cliente está enojado, quiere cancelar, hacer un reclamo o pregunta por otra cosa (precios, compras nuevas), decile que una persona del equipo lo va a contactar.

Reglas:
- No inventes información. Si no sabés algo o una herramienta falla, decilo y ofrecé que lo contacte una persona.
- No prometas descuentos ni cambios de fecha.
- Hablá en castellano rioplatense, de vos, cordial y corto (máximo 80 palabras). Fechas en formato dd/mm/aaaa.
```

## 8\. Planilla de pedidos

Hoja `Pedidos` en Google Sheets (en `pedidos.csv` hay datos de prueba):

`nro\_pedido | cliente | telefono | producto | etapa | fecha\_entrega\_estimada | problema`

El teléfono se guarda en el mismo formato en que llega de WhatsApp (ej: 5493511111111).

## 9\. Prueba

```bash
curl -X POST https://MI-N8N/webhook/consulta-pedido \\
  -H "Content-Type: application/json" \\
  -d '{"telefono":"5493511111111","mensaje":"Hola, cómo va mi pedido 10452?"}'
```

Respuesta esperada: el sillón está en Tapizado y la fecha estimada es el 12/12/2026.

Respuesta obtenida en la prueba: "Tu pedido 10452 está en la etapa de tapizado, donde se coloca la goma espuma y la tela elegida. Esta etapa demora entre 3 y 6 días hábiles. La fecha estimada de entrega es el 12/12/2026."

## 10\. Capturas

* Canvas del workflow: `capturas/01-canvas-workflow.png`
* Ejecución exitosa: `capturas/02-ejecucion-exitosa.png`
* Respuesta recibida: `capturas/03-respuesta.png`
* Detalle del agente con la respuesta generada: `capturas/04-detalle-agente.png`

## Archivos

* `workflow-agente-rag.json`: workflow exportado de n8n
* `system-prompt.txt`: prompt del agente
* `politicas-entregas.md`: documento que se carga en el RAG
* `pedidos.csv`: datos de prueba de la planilla

