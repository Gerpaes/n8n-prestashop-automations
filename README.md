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
