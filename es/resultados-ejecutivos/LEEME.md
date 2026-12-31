# Resultados Ejecutivos
Informe mensual de resultados: ventas, cuenta de resultados y productos, frente a presupuesto y año anterior.

## Cómo abrirlo
1. Descomprime la carpeta en una ruta corta, por ejemplo `C:\informes`. Con rutas largas, Power BI Desktop puede no abrirlo.
2. Abre `Resultados Ejecutivos.pbip` con un Power BI Desktop reciente. Probado con la versión 2.161.
3. Pulsa Actualizar. El proyecto no incluye datos guardados y los gráficos salen vacíos hasta que lo haces.
4. En Desktop, usa Ctrl+clic en el menú y en el botón Filtros. Una vez publicado, basta un clic.

## En qué fijarte
- `Headline`: el título de la página es una medida. Dice el resultado, el desvío y el cambio en una frase.
- `Time view`: un grupo de cálculo. Un botón cambia todas las cifras a mes, acumulado o 12 meses.
- `Statement`: cada fila es una partida de la cuenta de resultados. Añade una fila para añadir una cuenta de coste.
- Los botones con foto filtran la página. Son la segmentación de botones nativa con una columna de imagen.
- Las flechas, barras y tendencias son imágenes SVG escritas en DAX. No hay visuales personalizados.

## Usa tus datos
1. En Power Query, cambia el origen de `Sales` y `Costs`. Conserva los nombres de las columnas.
2. `Region`, `Channel` y `Product` son las listas de los filtros. Sus claves deben coincidir.
3. El presupuesto va en las mismas filas. Si solo lo tienes por mes, repártelo antes de cargarlo.
4. Las fotos están en `Product[Category image]`. Usa una dirección web o tu imagen en texto.
5. En Ver > Temas puedes importar otro tema. Los colores de las imágenes están en las medidas de la carpeta 6 Imágenes.

## Ten en cuenta
- Las tablas, columnas y medidas tienen el nombre en inglés. Los textos, los datos y las descripciones están en español.
- El verde es bueno para el resultado y el naranja es malo. Un coste por encima del presupuesto sale en naranja aunque la cifra sea mayor.
- Los gastos operativos no se reparten por producto. Si eliges un producto, el resultado operativo sale en blanco.
- El separador decimal de los números sigue la configuración regional de quien abre el informe.
- Cada página tiene su diseño para el móvil, para la app de Power BI. No lleva el menú, porque la app ya tiene el suyo. Para cambiarlo: Ver > Diseño para móviles.

## Condiciones
Puedes usarlo y adaptarlo gratis en tus proyectos personales o de trabajo. Por favor, no revendas los archivos.
Se entrega tal cual, sin garantía. Todos los datos son ficticios. Hecho por Eric Sabaté Muga: https://ericsabate.com/es/
Power BI y Microsoft Fabric son marcas de Microsoft. Este es un proyecto independiente.
