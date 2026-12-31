# Terremotos
105.343 terremotos reales en un mapa hecho sin visual de mapa, y cinco cortes para ver cómo se hunde una placa.

## Cómo abrirlo
1. Descomprime la carpeta en una ruta corta, por ejemplo `C:\informes`. Con rutas largas, Power BI Desktop puede no abrirlo.
2. Abre `Terremotos.pbip` con un Power BI Desktop reciente. Probado con la versión 2.161.
3. Pulsa Actualizar. El proyecto no incluye datos guardados y los gráficos salen vacíos hasta que lo haces.
4. En Desktop, usa Ctrl+clic en el menú. Una vez publicado, basta un clic.

## En qué fijarte
- El mapa es un gráfico de dispersión: longitud en X, latitud en Y y sin ejes. No necesita internet ni licencia de mapas.
- En Formato > General, el número de puntos de datos es 10.000, el máximo de un gráfico de dispersión. Por defecto son 3.500.
- `Kilometres along` es la distancia a la fosa. Los dos ejes del corte usan la misma escala, así que la forma es real.
- `Top five` y `Energy bars` son imágenes SVG escritas en DAX. No hay visuales personalizados.
- Las cifras se compararon con un cálculo aparte: 2.580 valores, ninguno distinto.

## Usa tus datos
1. En Power Query, cambia el origen de `Quake`. Vale cualquier lista con latitud y longitud: tiendas, entregas, averías.
2. Cambia los grupos de `Depth` y `Strength` por los tuyos, como el tipo de tienda y su tamaño.
3. Si tus puntos no están alrededor del Pacífico, quita los 360 que se suman en el paso de `Longitude`.

## Conviene saber
- Fuente: Servicio Geológico de Estados Unidos (USGS), catálogo ANSS, magnitud 5 o más, de 1900 a 2025. Dominio público. Los datos van dentro del archivo y no se actualizan solos.
- Los lugares se redujeron a un país o un mar. En 820 terremotos pone «Otro lugar».
- Antes de 1970 faltan muchos terremotos pequeños. Las líneas rectas a 10 y 33 km son profundidades que no se pudieron medir bien.
- Las dos páginas tienen diseño para el móvil, para la app de Power BI. Para cambiarlo: Ver > Diseño para móviles.
- Es para aprender. No lo uses para valorar riesgos.

## Condiciones
Puedes usarlo y adaptarlo gratis en tus proyectos personales o de trabajo. Por favor, no revendas los archivos.
Se entrega tal cual, sin garantía. Los terremotos son reales, del U.S. Geological Survey, y son de dominio público. Hecho por Eric Sabaté Muga: https://ericsabate.com/es/
Power BI y Microsoft Fabric son marcas de Microsoft. Este es un proyecto independiente.
