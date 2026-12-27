# Dashboard de ventas Café Andino

![Estado](https://img.shields.io/badge/estado-en%20construcci%C3%B3n-yellow)

Café Andino registra miles de ventas diarias sin una herramienta que las centralice. Este proyecto construye un modelo de datos y un dashboard en Power BI para identificar qué canales, productos y clientes impulsan la facturación y si los descuentos restan rentabilidad.


## Avance del proyecto
- [x] Definición del problema de negocio
- [ ] Limpieza y transformación de datos
- [ ] Modelo estrella
- [ ] Medidas DAX
- [ ] Dashboard
- [ ] Insights y recomendaciones


#### Contexto

Café Andino vende café en grano, molido y en cápsulas por tres canales: Online, Tienda y Mayorista. Tiene cinco sucursales repartidas en tres regiones (Occidente, Oriente y Sur). Cada día se registran ventas con detalle de producto, cliente, canal, precio y descuento. El problema es que esos datos están en un único archivo plano y nadie los consolida. Por eso la gerencia no puede ver con claridad qué está funcionando y qué no.


#### Preguntas que el análisis tiene que responder

1. ¿Cómo evolucionan la facturación neta y la cantidad de unidades entre 2022 y 2024? ¿Hay estacionalidad?
2. ¿Qué canal y qué sucursal aportan más ingreso neto y mejor ticket promedio?
3. ¿Qué productos, líneas y presentaciones son los más rentables?
4. ¿Cuánto ingreso se pierde por descuentos? ¿Las ventas con descuento tienen más unidades por transacción?
5. ¿Qué tipo de cliente (Minorista, Horeca, Corporativo) y qué segmento conviene priorizar?
6. ¿En qué franjas horarias se concentran las ventas?


#### tabla cruda

<img width="226" height="530" alt="image" src="https://github.com/user-attachments/assets/6c881709-73d7-419d-9780-c4b320731c52" />



El dataset tiene **838.080 filas y 24 columnas**. Cada fila es una venta de Café Andino, entre el 01/01/2022 y el 31/12/2024. Todas las cifras de abajo usan el total de filas, incluidas las repetidas.

## Columnas y tipos

| Tipo | Cantidad | Columnas |
|---|---|---|
| Identificadores | 2 | `id_venta` (único por fila), `id_cliente` (1.480 distintos) |
| Fecha y hora | 2 | `fecha_venta` (día/mes/año), `hora_venta` (de 08:00 a 21:45, cada 15 min) |
| Texto: venta | 3 | `canal_venta` (3 valores), `sucursal` (5), `region_sucursal` (3) |
| Texto: cliente | 5 | `nombre_cliente` (400), `tipo_cliente` (3), `segmento_cliente` (3), `ciudad_cliente` (8), `zona_cliente` (8) |
| Texto: producto | 6 | `nombre_producto` (5), `categoria_producto` (3), `linea_producto` (4), `presentacion` (3), `origen_cafe` (2), `tipo_tueste` (3) |
| Numéricas | 6 | `precio_unitario`, `cantidad`, `descuento_porcentaje`, `total_bruto`, `total_descuento`, `total_neto` |


