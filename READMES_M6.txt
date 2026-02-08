Proyecto de Ingeniería de Datos: Pipeline de Ventas con Airflow y GCP
📖 Resumen Ejecutivo
He desarrollado este proyecto para diseñar e implementar un flujo de trabajo de datos (ETL) completo, demostrando capacidades de orquestación avanzadas utilizando Apache Airflow integrado con el ecosistema de Google Cloud Platform (GCP).

El sistema simula un entorno de producción real donde se ingieren órdenes de venta en streaming mediante Pub/Sub. Estos datos activan un DAG en Airflow que realiza el procesamiento con Python, archiva la información cruda en un Data Lake (Google Cloud Storage) y finalmente consolida los datos transformados en un Data Warehouse (BigQuery) para su posterior análisis.

Flujo de Datos Conceptual
Origen (Pub/Sub) ➡️ Orquestación y Procesamiento (Airflow/Python) ➡️ Data Lake (GCS) ➡️ Data Warehouse (BigQuery)

🛠️ Stack Tecnológico y Arquitectura
Este pipeline ha sido construido utilizando las siguientes tecnologías clave:

Orquestación: Apache Airflow (manejo de tareas, dependencias y XComs).

Ingesta en Streaming: Google Cloud Pub/Sub.

Lógica de Procesamiento: Python (pandas y librerías cliente de GCP).

Almacenamiento de Objetos: Google Cloud Storage (GCS).

Analítica y Almacenamiento: Google BigQuery.

Infraestructura y Despliegue: Docker y Docker Compose.

📋 Requisitos Previos
Para replicar el despliegue de este entorno localmente, es necesario cumplir con los siguientes pre-requisitos:

Tener instalado y configurado Docker Desktop y Docker Compose.

Disponer de una cuenta activa en Google Cloud Platform.

Generar y colocar el archivo de credenciales de cuenta de servicio (google_credentials.json) en la raíz del proyecto para permitir la autenticación de Airflow con GCP.

🚀 Guía de Despliegue y Ejecución
Sigue estos pasos para levantar la infraestructura y ejecutar el pipeline:

1. Clonar el repositorio Descarga el código fuente a tu máquina local:

Bash
git clone https://github.com/TU_USUARIO/airflow-gcp-lab.git
cd airflow-gcp-lab
2. Inicializar la infraestructura Construye las imágenes de Docker y levanta los servicios en segundo plano:

Bash
docker-compose build
docker-compose up -d
Opcional: Verifica que los contenedores estén corriendo correctamente con docker ps.

3. Acceder al orquestador Una vez que los servicios estén activos, accede a la interfaz web de Airflow en tu navegador:

➡️ http://localhost:8080

4. Ejecutar el Pipeline En la interfaz de Airflow, localiza el DAG correspondiente al pipeline de ventas, actívalo (Unpause) y ejecútalo manualmente (Trigger DAG) para iniciar el flujo de datos.

✅ Verificación de Resultados
Tras la ejecución exitosa del DAG, el sistema habrá completado las siguientes acciones de forma automatizada:

Consumo: Se han extraído los mensajes simulados desde el tópico de Pub/Sub.

Procesamiento: Los datos han sido transformados correctamente mediante scripts de Python.

Archivado: Los archivos resultantes se han depositado en el bucket designado de GCS.

Carga DW: Los datos estructurados se han insertado en la tabla correspondiente en BigQuery.