# AluraStore: Análisis de Ventas y Rendimiento de Tiendas

Este proyecto realiza un análisis detallado de los datos de ventas de cuatro tiendas de Alura Store. A través del procesamiento de datos con Python, se extraen métricas clave sobre facturación, categorías de productos, satisfacción del cliente y eficiencia logística.

📋 #**Propósito del Análisis**

El objetivo principal de este notebook es transformar datos crudos de ventas en información estratégica para la toma de decisiones. El análisis busca identificar:

El rendimiento financiero comparativo entre las distintas sucursales.

Los hábitos de consumo por categoría de producto.

Los niveles de satisfacción del cliente mediante el análisis de calificaciones.

Identificar las tiendas con menor rendimiento para proponer estrategias de reestructuración o mejora.

🗂️ #**Estructura del Proyecto**

El proyecto está organizado en las siguientes secciones lógicas dentro del notebook:

Importación de Datos: Carga de archivos CSV directamente desde fuentes externas (GitHub) utilizando la librería pandas.

Análisis de Facturación: Cálculo del valor total de ventas para cada una de las cuatro tiendas.

Ventas por Categoría: Desglose del volumen y monto de ventas por tipo de producto (Electrónicos, Muebles, etc.).

Calificación Promedio: Evaluación del servicio al cliente basado en las reseñas de los usuarios.

Productos Estrella y Críticos: Identificación de los 3 productos que más y menos ingresos generan por tienda.

Análisis Logístico: Cálculo del costo de envío promedio por sucursal.

Visualización de Datos: Generación de gráficos comparativos para facilitar la interpretación de los resultados.

📊 #**Insights y Gráficos Obtenidos**

A través de las visualizaciones (utilizando matplotlib y seaborn), se obtuvieron los siguientes hallazgos:

Facturación Total: La Tienda 1 lidera los ingresos con un total de $1,150,880,400.0, mientras que la Tienda 4 presenta el rendimiento más bajo con $1,038,375,700.0.

Categorías Dominantes: Los productos Electrónicos y Electrodomésticos son los motores principales de ingresos, superando significativamente a categorías como Libros o Artículos para el hogar.

Satisfacción del Cliente: Las calificaciones promedio son consistentes entre las tiendas, oscilando entre 3.98 y 4.05, lo que indica una percepción de servicio estable.

Logística: Existe una correlación entre el volumen de ventas y el costo de envío promedio; la Tienda 1 tiene el costo de envío promedio más alto ($26,018.61), lo que podría estar influyendo en su alta facturación pero requiere optimización.

Insight Clave: La Tienda 4 no solo tiene el volumen y lucro más bajo, sino que su rendimiento histórico muestra una tendencia de crecimiento menor al resto del grupo, lo que justifica una recomendación de venta o reestructuración profunda.

🚀 #**Instrucciones para Ejecutar el Notebook**

Para replicar este análisis, sigue estos pasos:

**Entorno:**
Abre el archivo .ipynb en Google Colab o en un entorno local de Jupyter Notebook.

**Librerías Necesarias:**
Asegúrate de tener instaladas las siguientes librerías:

Bash
pip install pandas matplotlib seaborn

**Ejecución:**

Ejecuta la primera celda para importar las librerías y cargar los datos desde los repositorios de Alura.

Ejecuta las celdas de análisis secuencialmente para procesar los DataFrames.

Las visualizaciones se generarán automáticamente al final del notebook.

Conexión a Internet: Es necesaria una conexión activa a internet, ya que el notebook descarga los datasets directamente de GitHub durante la ejecución.
