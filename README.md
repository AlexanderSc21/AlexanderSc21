<div align="center">

# ¡Hola! Soy Alexander Sinte 👋

### Estudiante de Ingeniería de Sistemas · Data Engineering & Data Analytics

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=18&pause=1000&color=4285F4&center=true&vCenter=true&width=650&lines=Estudiante+apasionado+por+los+datos;Transformando+datos+en+decisiones;Siempre+aprendiendo+y+construyendo" alt="Typing SVG" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alexandersintecobenas/)
[![Gmail](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:alexandersinte21@gmail.com)
![Location](https://img.shields.io/badge/Lima%2C_Per%C3%BA-555555?style=flat-square&logo=googlemaps&logoColor=white)

</div>

---

## 👨‍💻 Sobre mí

- 🎓 Estudiante de **Ingeniería de Sistemas e Informática** en la Universidad Tecnológica del Perú (7mo ciclo · egreso previsto Dic. 2027)
- 📊 Enfocado en **ingeniería y análisis de datos**: pipelines ETL, modelado dimensional, SQL analítico y modelos predictivos
- ☁️ Experiencia construyendo soluciones **serverless en GCP** (Cloud Workflows, Cloud Functions, BigQuery)
- 🌱 Profundizando en arquitecturas Cloud, BigQuery GIS y buenas prácticas de Data Engineering
- 🤝 Aprendizaje autodidacta constante, complementado con asistencia a eventos tecnológicos
- 🎯 Buscando mi primera oportunidad profesional en **Data Engineering / Data Analytics**
- 💬 Español (nativo) · Inglés (B2)

---

## 🛠️ Stack Tecnológico

**Análisis y Ciencia de Datos**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Ingeniería de Datos y Cloud**

![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**Visualización y BI**

![PowerBI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)

**Bases de Datos**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**Desarrollo y DevOps**

![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

## 🚀 Proyectos Destacados

### ☁️ [Sistema Automatizado de Reportes Vecinales — GCP Data Pipeline](https://github.com/AlexanderSc21/gcp-data-pipeline-ves)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

Pipeline **ETL serverless** que automatiza la ingesta y clasificación de reportes de incidencias urbanas (basura, infraestructura, seguridad) en Villa El Salvador, Lima. Los datos —que simulan webhooks de WhatsApp— pasan por Cloud Storage y Cloud Functions para su validación, son orquestados con Cloud Workflows, y se estructuran en BigQuery bajo una arquitectura medallón de dos saltos.

<p align="center">
  <img src="https://github.com/AlexanderSc21/gcp-data-pipeline-ves/raw/main/images/Arquitectura.png" width="700" alt="Arquitectura del pipeline GCP">
</p>

**Highlights técnicos:**
- Orquestación tolerante a fallos con **Dead Letter Queue** para archivos inválidos
- Modelado dimensional **Star Schema** (`fact_complaints`, `dim_zonas`, `dim_usuarios`)
- Procesos **idempotentes** mediante borrado por lotes, evitando registros duplicados
- Stored Procedures en SQL para estandarización de texto y resolución de llaves subrogadas

📂 **[Ver repositorio →](https://github.com/AlexanderSc21/gcp-data-pipeline-ves)**

---

### 💳 [Credit Risk Analysis](https://github.com/AlexanderSc21/credit-risk-analysis)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![PowerBI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Progreso](https://img.shields.io/badge/Progreso-95%25-success?style=flat-square)

Análisis de riesgo crediticio sobre **+1.2M préstamos** de LendingClub (2007–2018, dataset de 2.2M registros / 151 columnas). Pipeline completo: limpieza con Python/Pandas (tratamiento de outliers vía IQR y Winsorizing), modelado dimensional Bronze → Silver → Gold, consultas analíticas en DuckDB y dashboard ejecutivo interactivo en Power BI.

<p align="center">
  <img src="https://github.com/AlexanderSc21/credit-risk-analysis/raw/main/images/image.png" width="700" alt="Dashboard ejecutivo de riesgo crediticio">
</p>

**Insights clave encontrados:**
- Las calificaciones crediticias predicen fuertemente el *default*: Grado A (&lt;5%) vs. Grado G (&gt;55%) — 11x de diferencia
- Los préstamos para pequeños negocios son los de mayor riesgo, muy por encima del promedio (21.21%)
- **Paradoja de verificación:** los prestatarios "verificados" incumplen más (25%) que los "no verificados" (15.75%), explicado al cruzar con su FICO score promedio
- Relación inversa clara entre ingresos y *default*: &lt;$40k → 25.4% vs. &gt;$120k → 16.8%

📂 **[Ver repositorio →](https://github.com/AlexanderSc21/credit-risk-analysis)**

---

### 📉 [Customer Churn Prediction — IBM Telco](https://github.com/AlexanderSc21/customer-churn-prediction)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![ROC-AUC](https://img.shields.io/badge/ROC--AUC-0.838-success?style=flat-square)

Entrenamiento y comparación de 4 modelos de clasificación (Regresión Logística y Random Forest, con y sin balanceo de clases) para predecir la fuga de clientes sobre el dataset IBM Telco (7,043 clientes, 26.6% de churn). Incluye un EDA riguroso —detección de valores faltantes ocultos validada con test de Mann-Whitney U— y un pipeline de preprocesamiento sin fugas de datos (split antes del encoding, encoders ajustados solo en train).

**Resultados del modelo final** *(Regresión Logística balanceada)*:

| Métrica | Valor |
|---|---|
| ROC-AUC | **0.838** |
| Recall | **77.8%** |
| CV (5-fold) ROC-AUC | 0.844 ± 0.014 |

**Hallazgos clave:**
- El servicio de **fibra óptica** es el predictor más fuerte de fuga (coeficiente +0.81)
- Contratos a largo plazo y mayor antigüedad reducen significativamente el riesgo de churn
- Recomendaciones de negocio: migrar clientes a contratos anuales y reforzar servicios de retención (Online Security, Tech Support)

📂 **[Ver repositorio →](https://github.com/AlexanderSc21/customer-churn-prediction)**

---

## 📚 Certificaciones

- 🎓 **AWS Architect** — Programa PIT, Universidad Nacional de Ingeniería · [Ver certificado](https://certificados.uni.edu.pe/verificador/search.php?cert_id=cert_509434e633b43e51ab200af08e8babb6)
- 🇬🇧 **EF SET English Certificate — B2** — EF Education First (2026) · [Ver certificado](https://cert.efset.org/Zvp88R)

---

<div align="center">

## 📫 Conectemos

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alexandersintecobenas/)
[![Gmail](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alexandersinte21@gmail.com)

*Abierto a prácticas y primeras oportunidades en Data Engineering / Data Analytics* 🚀

</div>
