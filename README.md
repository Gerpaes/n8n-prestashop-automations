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
| `/fijar_<id> <n>` | Fija el stock exacto (0–999). A 0, el producto se desactiva solo; no se reactiva automáticamente (usa `/activar_<id>`) |

Los comandos se pueden tocar directamente en los resultados de `/buscar`. Solo responden a usuarios de la Data table `usuarios_autorizados`.
