# Stock y Pedidos
Qué pedir hoy, cuánto y qué productos se acaban antes de que llegue el pedido. Los datos son ficticios.

## Cómo abrirlo
1. Descomprime la carpeta en una ruta corta, por ejemplo `C:\informes`. Con rutas largas, Power BI Desktop puede no abrirlo.
2. Abre `Stock y Pedidos.pbip` con un Power BI Desktop reciente. Probado con la versión 2.161.
3. Pulsa Actualizar. El proyecto no incluye datos guardados y los gráficos salen vacíos hasta que lo haces.
4. En Desktop, usa Ctrl+clic en el menú. Una vez publicado, basta un clic.

## En qué fijarte
- `Order kilos`: la regla del punto de pedido, producto a producto, redondeada a sacos enteros.
- `Just in case`: el stock de seguridad. Junta dos sorpresas: ventas que cambian y proveedores que tardan.
- `Jar`: la imagen del tarro lleno, cortada al nivel real, con una marca en el punto de pedido. Es un SVG escrito en DAX.
- `Stock if you order` y `Stock if you do not`: las próximas 8 semanas, una línea por cada opción.
- Las cifras se compararon con un cálculo aparte: 950 valores, ninguno distinto.

## Usa tus datos
1. En Power Query, cambia el origen de `Sales`, `Stock`, `Incoming` y `Delivery`. Conserva los nombres de las columnas. Los kilos pueden ser unidades, cajas o litros.
2. En `Product`, escribe el coste, el precio y lo que pesa un saco. En `Supplier`, los días que prometen.
3. En `Assumptions`, escribe cada cuánto pides y cuándo cuentas el stock como parado.
4. Las imágenes están en `Family[Picture]`. Usa una dirección web o tu propia imagen como texto.

## Conviene saber
- Usa los últimos 90 días. No sabe de temporadas, ofertas ni caducidades.
- El stock de seguridad supone que las ventas varían de forma normal. Revisa a mano los productos que venden muy poco.
- Un cliente que no encuentra stock cuenta como venta perdida, no como venta retrasada.
- Cada página tiene su diseño para el móvil, para la app de Power BI. No lleva el menú, porque la app ya tiene el suyo. Para cambiarlo: Ver > Diseño para móviles.

## Condiciones
Puedes usarlo y adaptarlo gratis en tus proyectos personales o de trabajo. Por favor, no revendas los archivos.
Se entrega tal cual, sin garantía. Todos los datos son ficticios. Hecho por Eric Sabaté Muga: https://ericsabate.com/es/
Power BI y Microsoft Fabric son marcas de Microsoft. Este es un proyecto independiente.
