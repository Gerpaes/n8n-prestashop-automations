# n8n-prestashop-automations
Automatizaciones n8n para tiendas PrestaShop

## Cómo añadir una categoría al bot (runbook)

Los botones de categoría son fijos (ver #7: el nodo Telegram de n8n no admite teclados dinámicos sin sacar el token de la credencial). Para ofrecer una categoría nueva:

1. Crear la categoría en el backoffice de PrestaShop y apuntar su **ID**.
2. En el workflow `Bot productos v1 (#3)`, nodo **`Responder OK`** → Reply Markup → añadir un botón con el nombre y `Callback Data`: `cat:{{ $('Crear producto').item.json.body.product.id }}:<ID>`.
3. Nodo **`Validar pulsación`** → añadir `<ID>: '<Nombre>'` al objeto `CATEGORIAS`.
4. Publicar y hacer una prueba de humo: foto de prueba → pulsar el botón nuevo → comprobar la categoría en el backoffice → borrar el producto.
5. Exportar el workflow al repo (sin `pinData` ni `webhookId`).

Si solo se hace el paso 2, el botón aparece pero la pulsación se rechaza («Esa categoría no está disponible»).

## Comandos del bot

| Comando | Qué hace |
|---|---|
| Foto + pie (título / precio / cantidad) | Crea el producto desactivado y ofrece categorías → Publicar / Descartar |
| `/buscar <texto>` | Lista hasta 10 productos cuyo nombre contiene el texto, con su estado, su stock y el comando para cambiarlo |
| `/activar_<id>` | Activa el producto (no si sigue en Inicio) |
| `/desactivar_<id>` | Desactiva el producto |
| `/productos` | Botones de categoría → lista de esa categoría con stock (🟢 activo · ⚪ desactivado · 🗑️ descartado) |
| `/ver_<id>` | Ficha del producto: estado, categoría, stock y botones −1 / +1 / +5 (editan el mismo mensaje) |
| `/fijar_<id> <n>` | Fija el stock exacto (0–999). A 0, una pieza única se desactiva sola (no se reactiva sola: usa `/activar_<id>`); un producto encargable sigue activo |
| `/unica_<id>` | Marca el producto como pieza única (`out_of_stock = 0`): al agotarse se desactiva |
| `/encargable_<id>` | Marca el producto como encargable (`out_of_stock = 1`): al agotarse sigue visible. Es el valor de los productos nuevos |

Los productos con `out_of_stock = 2` siguen el ajuste general de PrestaShop «Permitir ventas de productos que están fuera de stock». El bot los trata como encargables, así que ese ajuste debe quedarse en **Sí**.

Los comandos se pueden tocar directamente en los resultados de `/buscar`. Solo responden a usuarios de la Data table `usuarios_autorizados`.

## Avisos de pedidos de la tienda

El módulo `pagoacordado` (repo `Arte-y-Crochet`) avisa a n8n por la red interna de Docker cuando entra un pedido.

| Workflow | Qué hace |
|---|---|
| `avisos-pedidos.json` | Webhook `pedido-nuevo` (Header Auth `X-Arte-Secreto`) → mensaje de Telegram con botón «Abrir WhatsApp» hacia el cliente |
| `avisos-pendientes.json` | Cada 15 min pide a la tienda que reenvíe los avisos que fallaron; si siguen fallando, salta `Avisos de error` |

Al importarlos: asignar las credenciales y poner los ID de Telegram en `DESTINATARIOS`.
