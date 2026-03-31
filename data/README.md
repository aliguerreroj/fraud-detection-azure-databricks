# Dataset — instrucciones

## Dataset completo (requerido para correr el proyecto)

El dataset completo de PaySim no está incluido en este repositorio por su tamaño (~470 MB).

### Pasos para obtenerlo:

1. Ve a [Kaggle — PaySim1](https://www.kaggle.com/datasets/ealaxi/paysim1)
2. Descarga el archivo `PS_20174392719_1491204439457_log.csv`
3. Renómbralo a `data.csv`
4. Súbelo a tu ADLS Gen2 en la ruta:
   `/Volumes/adb_fraude_streaming/default/raw_data/data.csv`

## Muestra incluida

El archivo `paysim_sample.csv` contiene 10 filas representativas del dataset
para que puedas ver el formato de los datos sin necesidad de descargar el completo.

## Estructura del dataset

| Columna | Tipo | Descripción |
|---|---|---|
| step | int | Unidad de tiempo (1 = 1 hora) |
| type | string | CASH_OUT, TRANSFER, PAYMENT, CASH_IN, DEBIT |
| amount | float | Monto de la transacción |
| nameOrig | string | ID de la cuenta origen |
| oldbalanceOrg | float | Saldo antes de la transacción |
| newbalanceOrig | float | Saldo después de la transacción |
| nameDest | string | ID de la cuenta destino |
| oldbalanceDest | float | Saldo destino antes |
| newbalanceDest | float | Saldo destino después |
| isFraud | int | 1 = fraude real, 0 = normal |