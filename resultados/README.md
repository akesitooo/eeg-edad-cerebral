# Resultados

Aquí van solo archivos pequeños: tablas `.csv` y gráficas `.png`.

## Verificación del dataset (notebook `01_verificacion_dataset.ipynb`)

PhysioNet/CinC Challenge 2018, 994 pacientes de entrenamiento, todos con edad registrada.

| Grupo | Criterio | Personas |
| --- | --- | --- |
| Controles | IAH < 5 | 140 |
| Apnea leve | IAH 5–15 | 287 |
| Apnea moderada | IAH 15–30 | 422 |
| Apnea grave | IAH ≥ 30 | 145 |
| **Total** | | **994** |

Edad de los controles: 18 a 90 años (media 48.9, desviación estándar 16.5, mediana 49.5; la mitad entre 36 y 61).

Nota: el IAH es aproximado. Cuenta los eventos anotados, sin aplicar criterios de desaturación.

## Gráficas

**Una apnea en las tres señales** (paciente tr03-0005). La apnea está en naranja. Unos 30 segundos después baja el oxígeno, y en el minuto 11 hay un pico en el EEG (microdespertar) con un ligero aumento del pulso.

![Apnea en EEG, pulso y oxígeno](grafica_apnea_tr03-0005.png)

**Distribución del IAH** en los 994 pacientes.

![Histograma del IAH](histograma_iah.png)
