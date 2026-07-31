# 📞 CallMeMaybe - Telecom Operator Performance Analysis

CallMeMaybe-Telecom-Operator-Performance/

│
├── README.md
├── requirements.txt
│
├── images/
│   ├── inefficient_by_operator.png
│   ├── missed_calls_by_operator.png
│   └── waiting_time_by_operator.png
│
└── notebooks/
    ├── CallMeMaybe - Telecom Operator Performance Analysis.ipynb
    └── Data/
        ├── telecom_clients.csv
        └── telecom_dataset_new.csv


## 📌 Descripción del proyecto

Este proyecto tiene como objetivo analizar el desempeño de operadores de un servicio de telecomunicaciones para identificar aquellos con menor eficiencia operativa.

A partir de los registros de llamadas se realizó un análisis exploratorio de datos, limpieza de información, creación de indicadores y pruebas estadísticas con el fin de encontrar oportunidades de mejora en la atención al cliente.

El análisis busca proporcionar información útil para los supervisores y apoyar la toma de decisiones basada en datos.

---

##  Objetivo del proyecto

La empresa desea identificar operadores que puedan estar presentando problemas de desempeño considerando indicadores como:

- Cantidad de llamadas perdidas.
- Tiempo de espera de los clientes.
- Cantidad de llamadas gestionadas.
- Duración de las llamadas.

El objetivo final es detectar oportunidades de mejora y optimizar la calidad del servicio.

---

##  Estructura del proyecto 


CallMeMaybe-Telecom-Operator-Performance/
│
├── README.md
│
├── notebooks/
│ └── CallMeMaybe_Telecom_Operator_Performance_Analysis.ipynb
│
└── data/
├── telecom-clients.csv
└── telecom_dataset_new.csv


---

##  Herramientas utilizadas

- Python 
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- SciPy
- SQLAlchemy

---

## Metodologia del analisis 

### 1. Carga y exploración de datos

Se realizó la lectura del conjunto de datos y una revisión inicial para conocer:

- Número de registros.
- Tipos de datos.
- Valores faltantes.
- Distribución de variables.

---

### 2. Limpieza y preparación de datos

Se realizaron procesos como:

- Conversión de tipos de datos.
- Tratamiento de valores ausentes.
- Creación de nuevas métricas.
- Preparación del dataset para análisis.

---

### 3. Análisis exploratorio de datos (EDA)

Se analizaron variables relacionadas con el desempeño de los operadores:

- Llamadas entrantes.
- Llamadas perdidas.
- Tiempo promedio de espera.
- Cantidad de llamadas gestionadas.

Se utilizaron agrupaciones por operador para comparar comportamientos.

---

## 📞 Análisis de llamadas perdidas

Las llamadas perdidas son un indicador clave para evaluar la capacidad de respuesta de los operadores.

Se comparó la distribución de llamadas perdidas entre operadores eficientes e ineficientes con el objetivo de identificar diferencias en el comportamiento operativo.

![Llamadas perdidas por operador](images/missed_calls_by_operator.png)

**Interpretación:**

El análisis permite observar diferencias en la cantidad de llamadas perdidas entre grupos de operadores. Los operadores clasificados como ineficientes presentan mayores niveles de llamadas no atendidas, lo que puede afectar la calidad del servicio y la experiencia del cliente.

---

## ⏳ Análisis del tiempo de espera

El tiempo de espera de las llamadas entrantes fue analizado para identificar operadores con mayores dificultades en la gestión de solicitudes de los clientes.

![Tiempo de espera por operador](images/waiting_time_by_operator.png)

**Interpretación:**

Los operadores con tiempos de espera elevados pueden representar oportunidades de mejora en los procesos de atención, ya que una demora prolongada puede incrementar la probabilidad de abandono de llamadas.

---

## 🚨 Identificación de operadores ineficientes

A partir de los indicadores definidos se realizó una clasificación de operadores para identificar aquellos que presentan comportamientos asociados a menor eficiencia operativa.

![Operadores ineficientes](images/inefficient_by_operator.png)

**Interpretación:**

La clasificación permitió identificar operadores que requieren seguimiento debido a una combinación de factores como mayor cantidad de llamadas perdidas y tiempos de espera superiores al comportamiento esperado.

### 4. Identificación de operadores ineficientes

Se definieron criterios para detectar operadores con bajo rendimiento utilizando métricas estadísticas.

Los operadores fueron evaluados considerando:

- Mayor cantidad de llamadas perdidas.
- Mayor tiempo de espera.
- Menor nivel de actividad.

---

### 5. Pruebas estadísticas

Se aplicaron pruebas de hipótesis utilizando la prueba no paramétrica:

**Mann-Whitney U Test**

para determinar si existían diferencias estadísticamente significativas entre operadores eficientes e ineficientes.

Nivel de significancia utilizado:


α = 0.05

Los resultados indicaron diferencias estadísticamente significativas principalmente en la variable de llamadas perdidas, evidenciando una relación entre este indicador y la clasificación de eficiencia operativa.
---

## 📈 Resultados principales

Después del análisis de desempeño por operador, se construyó una tabla de indicadores operativos que permitió evaluar la eficiencia individual.

Las principales métricas analizadas fueron:

- Cantidad total de llamadas gestionadas.
- Número de llamadas perdidas.
- Tiempo promedio de espera.
- Duración total de llamadas.
- Cantidad de llamadas salientes.

A partir de estos indicadores se clasificaron los operadores según su nivel de eficiencia.

Los operadores fueron considerados potencialmente ineficientes cuando presentaban valores elevados en métricas críticas como llamadas perdidas y tiempos de espera.

Ejemplo de indicadores obtenidos:

| Operador | Llamadas gestionadas | Llamadas perdidas | Tiempo de espera | Clasificación |
|----------|----------------------|-------------------|------------------|---------------|
| 879896 | 930 | 47 | 104.91 | Ineficiente |
| 879898 | 7312 | 89 | 459.69 | Ineficiente |
| 880020 | 45 | 6 | 14.00 | Eficiente |
| 880022 | 197 | 29 | 53.97 | Ineficiente |
---
## 📊 Visualizaciones del análisis

Durante el análisis exploratorio se generaron diferentes visualizaciones para comprender el comportamiento de las llamadas y evaluar el desempeño de los operadores.

Algunos análisis realizados fueron:

- Distribución de llamadas perdidas.
- Comparación del tiempo de espera entre operadores.
- Identificación de operadores con indicadores críticos.
- Evaluación gráfica de diferencias entre grupos.

## 🧪 Validación estadística

Para comprobar los resultados obtenidos se aplicó la prueba no paramétrica:

**Mann-Whitney U Test**

Nivel de significancia utilizado:

α = 0.05

Los resultados permitieron determinar qué indicadores presentaban diferencias estadísticamente significativas entre operadores eficientes e ineficientes.

---
##  Interpretación de resultados

El análisis permitió identificar operadores con indicadores críticos de desempeño.

Los principales factores asociados a una menor eficiencia fueron:

- Mayor cantidad de llamadas perdidas.
- Tiempos elevados de espera para los clientes.
- Diferencias en el volumen de llamadas gestionadas.

Estos resultados permiten orientar acciones de mejora como capacitación, seguimiento individual y revisión de procesos operativos.

##  Conclusiones

El análisis permitió establecer indicadores clave para evaluar el desempeño operativo del equipo de atención.

La metodología aplicada puede ser utilizada como herramienta de apoyo para supervisores, permitiendo identificar oportunidades de mejora y optimizar la experiencia del cliente.

---
## ▶️ Ejecución del proyecto

1. Clonar el repositorio:

```bash
git clone URL_DEL_REPOSITORIO

## Autor

**Freyma Rodríguez Álvarez**

Ingeniero Industrial | Analista de Datos

Python | SQL | Análisis Exploratorio | Optimización de procesos

