# Coca-Cola Sales Analysis 🥤📊

Proyecto final de la carrera **Data Analytics** (Coderhouse). Análisis del comportamiento de ventas de productos Coca-Cola en Estados Unidos (2022–2024), desde el modelado de datos hasta un dashboard interactivo en Power BI.

## Descripción del dataset

Dataset simulado de ventas de productos Coca-Cola en Estados Unidos, con **4.500 registros** correspondientes al período **03/01/2022 – 31/12/2024**. Cada registro representa una venta realizada por un retailer en una ciudad, estado y región determinados, e incluye marcas asociadas (Fanta, Sprite, Powerade, Fuze Tea, entre otras), valores nutricionales, precios, ubicación geográfica, logística y cantidades vendidas.

## Hipótesis

> Los productos sin azúcar presentan un crecimiento sostenido en sus ventas a lo largo del tiempo, especialmente en grandes cadenas minoristas y regiones urbanas, acompañado de una marcada estacionalidad: sus ventas aumentan significativamente durante los meses cálidos del año.

## Objetivo

Analizar el comportamiento de las ventas de productos Coca-Cola y sus marcas asociadas en Estados Unidos entre 2022 y 2024, para identificar tendencias de consumo, patrones estacionales y preferencias regionales, diferenciando entre productos con y sin azúcar. El proyecto sigue una metodología **SMART** (específico, medible, alcanzable, relevante y temporal) y está orientado a generar insights accionables para estrategias comerciales, optimización de inventarios y segmentación de clientes.

**Alcance**: análisis exploratorio, segmentación por región/retailer/producto/nivel de azúcar, estudio de estacionalidad, y evaluación del impacto de precio y envase sobre la demanda, cerrando con un dashboard interactivo.

**Usuario final**: áreas de marketing, ventas y planeamiento comercial, con aplicación tanto táctica (precios, inventario, campañas) como estratégica (tendencias de consumo a largo plazo).

## Estructura del repositorio

```
├── data/       Dataset fuente (Excel) con la tabla de hechos y dimensiones de ventas
├── docs/       Modelo entidad-relación (esquema en estrella) del dataset
├── powerbi/    Dashboard interactivo (.pbix)
└── reports/    Informe final del proyecto (PDF)
```

## Modelo de datos

El dataset sigue un **esquema en estrella**, con `Ventas_CocaCola` como tabla de hechos y 12 dimensiones: Retailer, Region, State, City, Marca, Tipo de Producto, Nivel de Azúcar, Con Edulcorantes, Con Cafeína, Tipo de Sabor, Tipo de Envase y Delivery Company.

![Modelo Entidad-Relación](docs/Modelo_Entidad_Relacion_CocaCola.png)

**Métricas clave en la tabla de hechos**: valor calórico, azúcares totales, unidades vendidas, precio por unidad, ventas totales, margen y ganancia operativa, días de entrega.

## Dashboard (Power BI)

El modelo se completó con una **tabla Calendario** (año, mes, día, trimestre, estación) y una **tabla de Medidas** en DAX (ventas totales, ticket promedio, rentabilidad promedio y total, precio promedio, unidades totales, promedio de días de entrega, entre otras).

El dashboard se organiza en 4 vistas:

- **Portada** — contextualiza marca y período analizado (2022–2024), con navegación directa a las demás pestañas.
- **Análisis general** — KPIs de facturación, ticket promedio, ventas y unidades totales; segmentadores por estación, envase y contenido de azúcar; tabla de detalle anual/trimestral; mapa de facturación por estado y distribución por región.
- **Comportamiento comercial** — detalle mensual de ventas, facturación, rentabilidad y unidades; comparación de facturación y rentabilidad por marca; crecimiento interanual por tipo de producto; distribución por tramo de margen; ventas por operador de delivery.
- **Tooltips** — información contextual dinámica (facturación, ganancia acumulada, cantidad de operaciones) para complementar el mapa sin sobrecargar las visuales principales.

## Conclusión

El análisis de ventas 2022–2024 muestra un crecimiento sostenido en facturación y volumen, con una rentabilidad estable pero presionada por la alta participación de productos de bajo margen. Se identifica estacionalidad clara en la demanda y una fuerte concentración geográfica de las ventas, lo que abre oportunidades de optimización comercial y logística.

## Herramientas utilizadas

| Herramienta | Uso |
|---|---|
| Excel / Power Query | Limpieza, transformación y modelado de datos |
| Power BI / DAX | Tabla de medidas, tabla calendario y dashboard interactivo |
| Draw.io | Diagramación del modelo entidad-relación |

## Cómo explorar el proyecto

1. Revisar el modelo de datos en [`docs/`](docs/) para entender la estructura del dataset.
2. Abrir el dashboard en [`powerbi/`](powerbi/) con Power BI Desktop para explorar los datos de forma interactiva.
3. Leer el informe completo en [`reports/`](reports/) para el detalle metodológico, las tablas del modelo y las conclusiones.

## Autor

**Nicolás Menna** — Proyecto final, Data Analytics, Coderhouse (Comisión 79100).
