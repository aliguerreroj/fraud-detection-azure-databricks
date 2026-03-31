# Detección de Fraude Financiero en Tiempo Real
### Azure Databricks · Spark Structured Streaming · MLflow · Event Hubs

---

## Descripción

Sistema de detección de fraude financiero en tiempo real construido sobre **Azure Databricks** y **Spark Structured Streaming**. El pipeline procesa transacciones bancarias a medida que ocurren, aplica un modelo de Machine Learning entrenado con 6.3 millones de registros y clasifica cada transacción con un `fraud_score` antes de que el pago se autorice.

El proyecto implementa la **arquitectura Medallion** (Bronze → Silver → Gold) y demuestra un flujo completo de ingeniería de datos e MLOps en la nube de Azure.

---

## Arquitectura
```
Simulador / Banco
       │
       ▼
Azure Event Hubs  ←── cola de mensajes (protocolo Kafka)
       │
       ▼
Spark Structured Streaming  ←── procesa en milisegundos
       │
       ├──► Modelo GBT (MLflow) ──► fraud_score + risk_level
       │
       ├──► Delta Lake (Gold)   ──► resultados permanentes
       │
       └──► Azure CosmosDB      ──► alertas HIGH risk en tiempo real
```

---

## Tecnologías

| Categoría | Herramienta |
|---|---|
| Plataforma | Azure Databricks (Premium) |
| Procesamiento | Apache Spark / PySpark |
| Streaming | Spark Structured Streaming + Azure Event Hubs |
| Almacenamiento | Azure Data Lake Storage Gen2 (Delta Lake) |
| ML | GBTClassifier · MLflow · VectorAssembler |
| Alertas | Azure CosmosDB |
| Seguridad | Azure Key Vault · Secret Scopes |
| Gobernanza | Unity Catalog |

---

## Estructura del repositorio
```
fraud-detection-azure/
│
├── notebooks/
│   ├── 01_bronze_ingesta.ipynb          # Ingesta inmutable del dataset PaySim
│   ├── 02_silver_transformacion.ipynb   # Limpieza + feature engineering
│   ├── 03_gold_modelo_ml.ipynb          # Entrenamiento GBT + registro MLflow
│   ├── 04_cosmosdb_alertas.ipynb        # Escritura de alertas en CosmosDB
│   └── 05_streaming_real_time.ipynb     # Pipeline streaming en tiempo real
│
├── docs/
│   └── images/                          # Diagramas y capturas del proyecto
│
├── data/
│   ├── sample/paysim_sample.csv         # Muestra de 10 filas del dataset
│   └── README.md                        # Instrucciones para descargar el dataset
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Notebooks — orden de ejecución

### 01 · Bronze — Ingesta inmutable
Lee el dataset PaySim (6.3M transacciones) desde ADLS Gen2 y lo guarda como tabla Delta sin modificaciones. La capa Bronze actúa como archivo histórico inmutable.

### 02 · Silver — Transformación y feature engineering
Limpia los datos, elimina duplicados y construye las variables predictoras:
- `orig_balance_error` — detecta inconsistencias contables
- `is_account_drained` — cuenta vaciada a cero
- `amount_balance_ratio` — proporción monto / saldo disponible
- `is_new_dest_account` — cuenta destino sin historial
- Features de velocidad: `tx_count_24h`, `avg_amount_24h`

### 03 · Gold — Modelo ML
Entrena un **Gradient Boosted Tree (GBT)** con `scale_pos_weight` para manejar el desequilibrio de clases (fraude < 0.13%). Registra experimentos, métricas y el modelo en **MLflow**.

### 04 · CosmosDB — Alertas
Escribe las transacciones clasificadas como `HIGH risk` (fraud_score ≥ 0.8) en Azure CosmosDB para consumo en tiempo real por sistemas externos o dashboards.

### 05 · Streaming en tiempo real
Pipeline completo de extremo a extremo:
1. Simula 50 transacciones (45 normales + 5 fraudulentas) hacia Event Hubs
2. Spark lee el stream con protocolo Kafka
3. Aplica el mismo feature engineering del notebook 02
4. Carga el modelo GBT desde MLflow y puntúa cada transacción
5. Escribe resultados en tabla Delta con `fraud_score` y `risk_level`

---

## Resultados del modelo

| Métrica | Valor |
|---|---|
| Dataset | PaySim — 6,362,620 transacciones |
| Fraudes en dataset | 0.13% (clase muy minoritaria) |
| Algoritmo | Gradient Boosted Trees (GBT) |
| Latencia streaming | < 200 ms por transacción |
| Alertas HIGH risk generadas | 1,613 |

---

## Infraestructura en Azure

Todos los recursos viven dentro del Resource Group `rg-fraude-streaming`:

| Recurso | Tipo | Propósito |
|---|---|---|
| `adb-fraude-streaming` | Azure Databricks | Motor de procesamiento |
| `adlsgen2fraudestreaming` | ADLS Gen2 | Capas Bronze / Silver / Gold |
| `transacciones-raw-event` | Event Hubs Namespace | Cola de mensajes (Kafka) |
| `kv-fraude-ali-24` | Key Vault | Credenciales seguras |
| `cosmosfraude-db` | CosmosDB | Alertas en tiempo real |

---

## Configuración de seguridad

Las credenciales **nunca se escriben en el código**. Se acceden mediante Secret Scopes de Databricks conectados a Azure Key Vault:
```python
# Así se accede a cualquier credencial en el proyecto
conn_str = dbutils.secrets.get(scope="financial-vault", key="event-hub-connection-string")
```

---

## Dataset

Se utilizó **PaySim**, un dataset sintético generado con simulación basada en agentes que replica el comportamiento real de transacciones de dinero móvil, incluyendo patrones de fraude conocidos.

- Fuente: [Kaggle — PaySim Financial Dataset](https://www.kaggle.com/datasets/ealaxi/paysim1)
- Registros: 6,362,620 transacciones
- Variables clave: `type`, `amount`, `oldbalanceOrg`, `newbalanceOrig`, `isFraud`

> El dataset completo no está incluido en este repositorio por su tamaño (470 MB).
> Descárgalo desde Kaggle y sigue las instrucciones en `data/README.md`.

---

## Autor

**Ali Guerrero**
Data Engineer · Azure Databricks
[LinkedIn](www.linkedin.com/in/aliguerrero-data) · [GitHub](https://github.com/aliguerreroj)
