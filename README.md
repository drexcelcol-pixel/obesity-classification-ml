# Obesity classification | Machine Learning

**Dr. Excel & BI — Daniel Alfredo Rubio Pedraza**

Proyecto académico de la Maestría en Analítica Aplicada, Universidad de La Sabana.

## Pregunta de investigación
¿Cuánto aporta el IMC a la clasificación del nivel de obesidad?

## Metodología
2.087 registros depurados, siete clases, división estratificada 80/20, validación cruzada de cinco particiones. Comparación de regresión logística, SVM y Gradient Boosting frente a un baseline. Optimización mediante GridSearchCV.

## Resultados
| Escenario | F1 macro CV | F1 macro prueba | Accuracy prueba |
|---|---:|---:|---:|
| Completo | 97.73% | 97.79% | 97.85% |
| Sin antropometría | 81.56% | 82.78% | 83.25% |
| Solo IMC | 93.30% | 93.37% | 93.30% |

Gradient Boosting fue el mejor algoritmo evaluado. La importancia por permutación del IMC fue 0.7911 en el escenario completo.

## Limitaciones
Posible dependencia de la etiqueta respecto al IMC, ausencia de validación externa y procedencia de datos pendiente de verificación. El escenario solo IMC es exploratorio. No constituye diagnóstico clínico ni predicción de obesidad futura.

Notebook y dependencias pendientes de incorporación.
