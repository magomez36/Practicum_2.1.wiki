## 1. Apache Superset  
Apache Superset es una potente plataforma de código abierto para la exploración y visualización de datos. Desarrollada por la Apache Software Foundation, permite crear paneles interactivos, consultar bases de datos SQL y generar visualizaciones dinámicas sin necesidad de escribir mucho código. Está diseñada para ser altamente escalable y puede integrarse con una gran variedad de motores de bases de datos (como PostgreSQL, MySQL, Presto, BigQuery, entre otros).  

## 2. Metabase  

## 3. KNIME Analytics Platform 
KNIME (Konstanz Information Miner) es una plataforma de análisis de datos de código abierto enfocada en la automatización y el flujo visual del procesamiento de datos. Su enfoque principal es permitir a los usuarios diseñar flujos de trabajo (pipelines) mediante nodos visuales que representan pasos de análisis, limpieza, transformación y modelado predictivo. 

## 4. Grafana  

## 5. Kibana 
Kibana es la interfaz de visualización y análisis de datos del **Elastic Stack** (anteriormente ELK: Elasticsearch, Logstash y Kibana). Se utiliza principalmente para explorar grandes volúmenes de datos en tiempo real, como logs de aplicaciones, métricas del sistema o datos de seguridad.  
Proporciona dashboards interactivos, búsquedas potentes mediante el lenguaje KQL (Kibana Query Language), y una amplia variedad de visualizaciones (gráficos de líneas, mapas, métricas, etc.). Además, se integra con Elasticsearch para indexar y consultar datos de manera eficiente, convirtiéndolo en una herramienta fundamental para observabilidad y análisis de eventos.
 

## 6. Redash  

## 7. Looker Studio (Google Data Studio)  
Looker Studio (anteriormente Google Data Studio) es una herramienta gratuita de visualización de datos en la nube desarrollada por Google. Permite conectar fácilmente fuentes como BigQuery, Google Sheets, Analytics, y bases de datos externas para crear dashboards interactivos y reportes en tiempo real.  
Al ser una solución SaaS basada en el navegador, no requiere instalación ni configuración de servidores. Su interfaz intuitiva de arrastrar y soltar permite crear gráficos, filtros y segmentaciones sin necesidad de código. Es ideal para equipos que trabajan con Google Cloud y necesitan colaboración en línea.


## 8. Datawrapper  

## 9. Helical Insight
Helical Insight es una plataforma de Business Intelligence de código abierto que permite a las organizaciones diseñar reportes y dashboards personalizados mediante una interfaz web. Ofrece conectividad con múltiples fuentes de datos, gestión de usuarios, autenticación, reportes automatizados y API para integración con aplicaciones de terceros.  
Una de sus ventajas clave es la flexibilidad en la personalización de consultas y visualizaciones usando HTML, CSS y JavaScript. Aunque en sus versiones recientes se anunció soporte para Docker, no cuenta con una imagen pública en Docker Hub. Requiere instalación manual en Java y servidor web.
  

## 10. Seal Report  

## 11. Apache Zeppelin 
Apache Zeppelin es un notebook web interactivo de código abierto para análisis de datos, visualización y colaboración. Permite ejecutar código en diferentes motores de procesamiento (Spark, Flink, Python, SQL, R, etc.) y mostrar los resultados en gráficos interactivos.  
Su arquitectura modular se basa en "interpreters", lo que facilita conectarlo a diversas fuentes de datos y lenguajes sin instalar múltiples entornos. Es ideal para equipos de data science y big data que requieren una alternativa libre a Jupyter con mayor integración a Spark.


## 12. RStudio

---

## 🐳 ¿Qué es Docker Hub?

**Docker Hub** es el **repositorio oficial de imágenes de Docker**, una plataforma en línea donde los desarrolladores y organizaciones publican, comparten y descargan **imágenes de contenedores**.  
Funciona como el equivalente a un “App Store” o “GitHub” pero para aplicaciones empaquetadas en Docker.

---

## ⚙️ ¿Qué hace exactamente Docker Hub?

Docker Hub permite:

- **Almacenar imágenes** de aplicaciones, sistemas o servicios (por ejemplo, `grafana/grafana`, `metabase/metabase`).
- **Descargar imágenes** con el comando `docker pull` para ejecutar contenedores localmente o en servidores.
- **Actualizar versiones** fácilmente sin reinstalar nada (solo se descarga la nueva imagen).
- **Compartir imágenes** entre equipos o comunidades.
- **Gestionar repositorios privados o públicos** de imágenes Docker.
- **Integrarse con GitHub/GitLab** para crear imágenes automáticamente a partir del código fuente.

---

## 📦 Conceptos clave

| Término | Descripción |
|----------|--------------|
| **Imagen (Image)** | Es una plantilla inmutable que contiene todo lo necesario para ejecutar una aplicación: código, dependencias, entorno y configuración. |
| **Contenedor (Container)** | Es una instancia en ejecución de una imagen. Piensa en él como “la aplicación viva” que se ejecuta. |
| **Repositorio (Repository)** | Es un conjunto de versiones de una misma imagen. Ejemplo: `apache/superset:latest` o `apache/superset:2.1.0`. |
| **Tag** | Es la etiqueta que indica la versión específica de una imagen. Ejemplo: `latest`, `v1.2.3`. |

---

## 🐳 Disponibilidad en Docker Hub — Herramientas de Análisis y Visualización

| # | Herramienta | Imagen en Docker Hub | Tipo de soporte |
|---|--------------|----------------------|-----------------|
| 1 | **Apache Superset** | [apache/superset](https://hub.docker.com/r/apache/superset) | 🟢 **Oficial** — mantenido por Apache Software Foundation |
| 2 | **Metabase** | [metabase/metabase](https://hub.docker.com/r/metabase/metabase) | 🟢 **Oficial** — actualizado con versiones recientes y estables |
| 3 | **KNIME Analytics Platform** | *(no imagen oficial)* | 🔴 **Sin soporte oficial** — algunos contenedores comunitarios (`knime/knime-desktop`) |
| 4 | **Grafana** | [grafana/grafana](https://hub.docker.com/r/grafana/grafana) | 🟢 **Oficial** — mantenido por Grafana Labs, con nuevas versiones y estables |
| 5 | **Kibana** | [docker.elastic.co/kibana/kibana](https://hub.docker.com/_/kibana) | 🟢 **Oficial** — parte del stack Elastic, necesario tener Elasticsearch |
| 6 | **Redash** | [redash/redash](https://hub.docker.com/r/redash/redash) | 🟡 **Comunitario** — proyecto ya no mantenido activamente |
| 7 | **Looker Studio (Google Data Studio)** | *(no disponible)* | 🔴 **Sin soporte en Docker Hub** — servicio 100% en la nube |
| 8 | **Datawrapper** | *(no disponible)* | 🔴 **Sin soporte en Docker Hub** — servicio SaaS propietario |
| 9 | **Helical Insight** | *(no disponible)* | 🔴 **Sin imagen oficial** — imagen no disponible públicamente, requiere descarga especial |
| 10 | **Seal Report** | *(no disponible)* | 🔴 **Sin soporte oficial** — solo instalación local en Windows/Linux |
| 11 | **Apache Zeppelin** | [apache/zeppelin](https://hub.docker.com/r/apache/zeppelin) | 🟢 **Oficial** — mantenido por Apache Software Foundation |
| 12 | **RStudio** | [rocker/rstudio](https://hub.docker.com/r/rocker/rstudio) | 🟢 **Oficial** — mantenido por el proyecto Rocker (con soporte de RStudio PBC) |

---

### 🧭 Leyenda
- 🟢 **Oficial** → mantenido por los desarrolladores o fundación del proyecto  
- 🟡 **Comunitario** → imagen creada por la comunidad, sin garantía de mantenimiento  
- 🔴 **No disponible** → no existe imagen o no se distribuye vía Docker Hub.

---

### 💡 Conclusión
Las herramientas con **soporte oficial y activo** en Docker Hub son:  
**Apache Superset, Metabase, Grafana, Kibana, Apache Zeppelin y RStudio.**  
Las demás requieren instalación manual o uso de imágenes comunitarias.

---