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

## Visualizaciones del análisis

### Distribución del IMC por categoría
![Distribución del IMC](images/imc-distribution.png)

### Comparación de algoritmos — validación cruzada
![Comparación de modelos](images/model-comparison.png)

### Evaluación final — matrices de confusión
![Matrices de confusión](images/confusion-matrices.png)

### Importancia de variables por permutación
![Importancia de variables](images/feature-importance.png)

## Reproducción
Instalar las dependencias con `pip install -r requirements.txt` y abrir el [notebook original](obesity_classification.ipynb). El archivo `obesity_dataset.csv` debe estar en el directorio de ejecución; su distribución queda pendiente de verificar la licencia.
