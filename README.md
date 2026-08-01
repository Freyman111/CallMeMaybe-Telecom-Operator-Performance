# 📞 CallMeMaybe - Telecom Operator Performance Analysis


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
## 📊 Resultados clave

| Indicador | Resultado |
|------------|----------:|
| Registros analizados | 53,902 |
| Registros después de limpieza | 41,491 |
| Operadores evaluados | 1,092 |
| Operadores identificados como ineficientes | 127 |
| Porcentaje de operadores ineficientes | 11.63% |

## 📈 KPIs analizados

Durante el análisis se construyeron indicadores para evaluar el desempeño de cada operador:

- 📞 Total de llamadas gestionadas
- ❌ Número de llamadas perdidas
- ⏳ Tiempo promedio de espera
- ☎️ Cantidad de llamadas salientes
- ⏱️ Duración total de llamadas

## 💼 Valor para el negocio

El análisis permitió identificar operadores con menor desempeño operativo mediante indicadores cuantitativos y validación estadística.

Los resultados pueden utilizarse para:

- Optimizar la asignación de operadores.
- Detectar necesidades de capacitación.
- Reducir tiempos de espera.
- Disminuir llamadas perdidas.
- Mejorar la experiencia del cliente.

## 🔍 Principales hallazgos

- Se identificaron operadores con tiempos de espera significativamente superiores al promedio.
- Los operadores clasificados como ineficientes concentraron un mayor número de llamadas perdidas.
- La prueba Mann–Whitney confirmó diferencias estadísticamente significativas en las llamadas perdidas entre operadores eficientes e ineficientes.
- La clasificación basada en percentiles permitió detectar operadores que requieren seguimiento operativo.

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

Se realizó la lectura del conjunto de datos y una revisión inicial por conocer:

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

###  Análisis exploratorio de datos (EDA)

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


Se definieron criterios para detectar operadores con bajo rendimiento utilizando métricas estadísticas.

Los operadores fueron evaluados considerando:

- Mayor cantidad de llamadas perdidas.
- Mayor tiempo de espera.
- Menor nivel de actividad.

---

###  Pruebas estadísticas

Se aplicaron pruebas de hipótesis utilizando la prueba no paramétrica:

**Mann-Whitney U Test**

para determinar si existían diferencias estadísticamente significativas entre operadores eficientes e ineficientes.

Nivel de significancia utilizado:


α = 0.05

Los resultados indicaron diferencias estadísticamente significativas principalmente en la variable de llamadas perdidas, evidenciando una relación entre este indicador y la clasificación de eficiencia operativa.
---

## 📈 Resultados del análisis

Después del proceso de limpieza y transformación de datos, se evaluó el desempeño operativo de los operadores mediante indicadores clave y pruebas estadísticas.

### Identificación de operadores con bajo desempeño

Para clasificar los operadores se analizaron:

- Cantidad de llamadas perdidas.
- Tiempo promedio de espera.
- Cantidad de llamadas salientes.

Se definieron como potencialmente ineficientes aquellos operadores que presentaron valores superiores al percentil 75 en llamadas perdidas y tiempo de espera.

El análisis permitió identificar **127 operadores críticos**, equivalentes al **11.63%** del total evaluado.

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


### Conclusión

El análisis permitió identificar operadores con oportunidades de mejora relacionadas principalmente con llamadas perdidas y tiempos elevados de espera.

Se recomienda revisar estos operadores para evaluar factores como carga laboral, distribución de llamadas, disponibilidad y posibles necesidades de capacitación.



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

## ▶️ Ejecución del proyecto

1. Clonar el repositorio:

```bash
git clone https://github.com/Freyman111/CallMeMaybe-Telecom-Operator-Performance.git

2. instalar dependencias 
pip install -r requirements.txt

3. ejecutar el notebook

notebooks/CallMeMaybe_Telecom_Operator_Performance_Analysis.ipynb

## 👤 Autor

**Freyma Rodríguez Álvarez**

Ingeniero Industrial | Analista de Datos

Python | SQL | Análisis Exploratorio | Optimización de procesos