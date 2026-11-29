# ConnectaTel Analysis - Sprint 7
Proyecto de finalización del sprint 7 del Bootcamp Análisis de Datos de Tripleten. Se trata del análisis del comportamiento de los clientes de una empresa de telecomunicaciones con los datos reportados hasta el año 2024, tomando varias fuentes de datos, limpiando y ordenando para ejecutar el análisis y obtener respuestas concretas.

## Contenido del repositorio
- 'notebook/connectatel_analysis.ipynb'
- Notebook principal con limpieza, EDA, distribuciones, outliers y análisis ejecutivo.
- **Datasets utilizados**
- **plans.csv** → información de los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra)  
- **users.csv** → información de los clientes (edad, ciudad, fecha de registro, plan, churn)  
- **usage.csv** → detalle del **uso real** de los servicios (llamadas y mensajes)

- ## Herramientas
- Se hizo uso de Python, con las librerías de Pandas, NumPy, Matplotlib y Seaborn.

- ## Metodología
- Se hizo inicialmente exploración de los datasets
- **Limpieza:** Se revisó la presencia de duplicados, valores nulos, sentinels y outliers, luego se les dio manejo acorde a cada situación (se describe con más profundidad en el notebook).
- **Agregación:** Se hizo la unión de las tablas de usuarios y los registros, pare evaluar posteriormente el comportamiento de los usuarios.
- **Visualización:** Se usaron varias gráficas para evaluar la dispersión, los outliers y finalmente para evaluar el comporatmiento de los usuarios.
- **Segmentación:** Se segmentó la tabla de unión según el uso y la edad.

- ## Resultados
- Como observación principal, se obtuvo que los usuarios que más tienen participación en el mercado (según los datos evaluados) son los adultos con un 50.5%, y que un 73.5% de las personas hacen un uso medio del servicio (entre 5 y 10 llamadas y mensajes).
- Lo anterior indica, para futuras campañas, que el publico objetivo debería ser el de los adultos, y que si se piensa en crear varios planes según el público, el plan que mayor acogida podría tener es el de uso medio.

- ## Ejecución 
- Para acceder al Notebook, seguir la siguiente ruta: connectatel_analysis/notebooks/connectatel_analysis.ipynb
