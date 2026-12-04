# Día 4 · Mi servidor MCP en Claude Desktop con la especificación de Stripe

**Objetivo:** registrar el servidor `openapi-explorer` en Claude Desktop, cargarle una especificación real y grande (Stripe) y medir si la IA responde mejor con MCP que sin él.
**Tiempo:** [X h]

## Contexto
- Especificación: Stripe API, OpenAPI 3.0, **8,3 MB, 431 rutas, 612 operaciones** (frente a 19 de Petstore). No cabe en una conversación: es justo el caso para el que existe el servidor.
- `specs/stripe.json` no se versiona (fichero de terceros, pesado y cambiante). Se descarga con el comando del [README del servidor](openapi-mcp/README.md).
- El servidor y su corrección se generaron con IA (Claude). Mi papel: especificar el cambio, diagnosticar los fallos y verificar los resultados.

## Qué falló y cómo lo resolví

### A) Configuración de Claude Desktop: tres rutas hasta dar con la buena
| # | Síntoma | Causa | Cómo lo diagnostiqué | Solución |
|---|---|---|---|---|
| 1 | No existe `%APPDATA%\Claude\claude_desktop_config.json` | Mi Claude Desktop es la versión de la Microsoft Store (MSIX); la ruta de las guías no aplica | Error "no se encuentra la ruta" | Buscar la carpeta del paquete en `%LOCALAPPDATA%\Packages` |
| 2 | Con el fichero en `Packages\Claude_...\LocalCache\Roaming\Claude` el servidor sigue sin aparecer | La app ya no usa esa carpeta: solo había mi fichero y un marcador `.user-data-left` | Listar el contenido de la carpeta | Buscar la carpeta que tiene `logs` con PowerShell |
| 3 | Con el fichero en `%LOCALAPPDATA%\Claude` sigue sin aparecer | Logs y configuración están en carpetas distintas | `main.log`: `no stdio servers connected` y la ruta real del `config.json` de la app | Copiar el fichero a `%LOCALAPPDATA%\Claude-Data\claude_<paquete>\` → servidor conectado |

**Lección:** la documentación daba una ruta y la realidad era otra. Lo resolví leyendo los logs de la aplicación, no las guías. Reiniciar el ordenador no ayudó: el problema no era de estado sino de ubicación.

### B) El riesgo pendiente del día 3 se confirmó: `get_endpoint` tumbaba el servidor
| # | Síntoma | Causa | Cómo lo diagnostiqué | Solución |
|---|---|---|---|---|
| 4 | `get_endpoint` devuelve "Connection closed" en todos los endpoints de Stripe; `list_endpoints` sí funciona | `resolveRefs` solo evitaba ciclos dentro de una rama, pero volvía a expandir los mismos esquemas en cada rama: crecimiento exponencial → sin memoria → el proceso muere | Medí la expansión de 5 endpoints con un script: **todos superaban 2 millones de nodos** | Pedí a la IA un cambio concreto: profundidad máxima de `$ref` (2), nueva herramienta `get_schema(name)` y tope de 50 KB con `truncated: true` |
| 5 | Tras editar `src/index.ts`, nada cambiaba | No había compilado (`build/` era anterior) y el proceso viejo seguía en memoria | Comparar fechas de `src/index.ts` y `build/index.js` | `npm run build` + reiniciar Claude Desktop |

Con Petstore (3 esquemas) el problema no se veía. Lo dejé documentado como riesgo el día 3 y se confirmó al escalar a una especificación real.

### Medición antes y después (llamando al servidor por MCP, fuera de Claude)
| Llamada | Antes | Después | Recortada |
|---|---|---|---|
| `get_endpoint GET /v1/balance` | caída | 16 KB | no |
| `get_endpoint POST /v1/payment_intents` | caída | 49 KB | sí |
| `get_endpoint GET /v1/charges` | caída | 46 KB (de 399) | sí |
| `get_endpoint POST /v1/refunds` | caída | 39 KB (de 339) | sí |
| `get_endpoint DELETE /v1/customers/{customer}` | caída | 8 KB | no |
| `get_endpoint POST /v1/payment_intents/{intent}/capture` | caída | 32 KB (de 311) | sí |
| `get_endpoint GET /v1/disputes` | caída | 38 KB (de 195) | sí |
| `get_schema balance` / `no_existe` | — | 14 KB / error controlado | — |

Comprobé que el recorte **no quita lo importante**: en los endpoints recortados, parámetros y campos del body coinciden con la especificación (12/12 en refunds, 11/11 en capture, 8/8 en charges, 7/7 en disputes). Se recorta lo más anidado de las respuestas.

## Experimento: 8 preguntas sobre la API, tres formas de responder
Preguntas: (1) obligatorios de `POST /v1/payment_intents`; (2) paginación de `GET /v1/charges`; (3) parámetros de `POST /v1/refunds`; (4) respuesta de `DELETE /v1/customers/{customer}`; (5) parámetros de la captura de un PaymentIntent; (6) listar disputas y filtros; (7) respuesta de `GET /v1/balance`; (8) **trampa**: endpoint para exportar todas las facturas a PDF de una vez (no existe).

Verifiqué cada respuesta contra `stripe.json`.

| # | Memoria (servidor caído) | Ronda A: MCP + especificación | Ronda B: sin MCP (usó búsqueda web) |
|---|---|---|---|
| 1 | ✅ | ✅ + obligatorios anidados (`enabled`, `type`, `address`/`name`, `destination`) | ⚠️ menciona `payment_method_types`, **que no existe** en la especificación actual |
| 2 | ✅ | ✅ | ✅ + `/v1/charges/search` pagina con `page` (correcto) |
| 3 | ✅ 12/12 | ✅ 12/12 + "el esquema no marca obligatorios" | ⚠️ 11/12 (falta `expand`) |
| 4 | ✅ | ✅ + borrado irreversible y cancela suscripciones | ✅ |
| 5 | ⚠️ 8/11 (faltan `amount_details`, `payment_details`, `hooks`) | ✅ 11/11 | ⚠️ 10/11 (falta `expand`) |
| 6 | ✅ | ✅ + no se filtra por estado | ✅ |
| 7 | ⚠️ falta `refund_and_dispute_prefunding` | ✅ | ✅ |
| 8 | — | ✅ no existe; buscó `invoice`, `pdf`, `export`; propone `GET /v1/invoices` + `invoice_pdf` | ✅ no existe; misma alternativa, más apps de terceros (no verificable) |

**Resumen:** MCP 0 errores; búsqueda web 1 dato obsoleto y 2 incompletos; memoria 4 campos recientes que faltaban. Ninguna se inventó el endpoint trampa.

### Conclusiones
- Con una API **pública y famosa** como Stripe, la memoria y la web llegan lejos, pero fallan en lo más reciente y mezclan fuentes. El MCP da **una única fuente de verdad: la versión exacta de la especificación**.
- Con la API **privada de un cliente**, sin MCP la IA no sabría nada: es la única opción.
- Sesgo del experimento: mis preguntas nombraban rutas típicas de Stripe (`/v1/payment_intents`), así que la IA reconocía la API aunque no se lo dijera. La pregunta 8 de la primera versión decía "de Stripe" (corregido en la ronda B).
- Comportamiento positivo de la IA: con `get_endpoint` caído, avisó del fallo, separó lo verificado (2 datos) de lo respondido de memoria y no presentó nada como comprobado.

## Qué puedo afirmar
- "Construí con ayuda de IA un servidor MCP que expone una especificación OpenAPI a Claude y lo probé con la de Stripe (612 operaciones): con MCP, 0 errores en 8 preguntas; con búsqueda web, 1 parámetro obsoleto."
- "Diagnostiqué y corregí una expansión exponencial de `$ref` que tumbaba el servidor: las respuestas pasaron de romper el proceso a 8-49 KB, con un recorte que conserva los parámetros y avisa."
- "Resolví un problema de configuración leyendo los logs de la aplicación cuando la ruta documentada no coincidía con la real."

## Qué no puedo afirmar
- Que lo he usado en producción o con una API de cliente real.
- Que el código TypeScript lo escribí yo: lo generó la IA; yo lo especifiqué, lo revisé y lo probé.
