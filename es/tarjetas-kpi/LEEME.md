# Tarjetas KPI
Un proyecto de Power BI con un mismo número en 8 tarjetas KPI. Cada tarjeta es una medida DAX que devuelve un dibujo (SVG).

## Cómo abrirlo
1. Descomprime la carpeta en una ruta corta, por ejemplo `C:\informes`.
2. Abre `Tarjetas KPI.pbip` con un Power BI Desktop reciente. Probado con la versión 2.161.
3. Pulsa Actualizar. El proyecto no incluye datos guardados y las tarjetas salen vacías hasta que lo haces.
4. Elige un canal o un trimestre y mira cómo cambian las tarjetas.

Dos tarjetas miran el año entero: lo que falta y lo que hace falta cada mes. Los botones de trimestre no las cambian (Formato, Editar interacciones).

## Llevar una tarjeta a tu informe
1. Copia las medidas `Ingresos`, `Plan`, `Ingresos año anterior`, `Plan del año` y `Periodo`, y cambia sus tablas y columnas por las tuyas.
2. Copia la medida de la tarjeta. Su categoría de datos tiene que ser la de dirección URL de la imagen.
3. Añade un visual de imagen. En Formato, Estilo, Origen de la imagen, elige que salga de los datos y escoge la medida.
4. Muestra un solo año en la página.

La guía con todos los pasos: https://ericsabate.com/es/tarjetas-kpi-power-bi.html

## Condiciones
Puedes usarlo y adaptarlo gratis en tus proyectos personales o de trabajo. Por favor, no revendas los archivos.
Se entrega tal cual, sin garantía. Todos los datos son ficticios. Hecho por Eric Sabaté Muga: https://ericsabate.com/es/
Power BI y Microsoft Fabric son marcas de Microsoft. Este es un proyecto independiente.
