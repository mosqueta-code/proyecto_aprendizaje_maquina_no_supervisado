# Proyecto: Segmentador inteligente de Clientes Minoristas (aprendizaje de máquina no supervisado)

El objetivo del proyecto es desarrollar un sistema de segmentación de clientes a partir de un dataset no etiquetado utilizando técnicas de aprendizaje no supervisado. Se busca aplicar algoritmos de clusterización y reducción dimensional para identificar grupos de comportamiento relevantes, visualizarlos y evaluar los hallazgos para su aplicación futura.

Para el desarrollo de este proyecto se utilizan utiliza el conjunto de datos **Customer Shopping Trends Dataset** disponible en el sitio de Kaggle, el cual cuenta con 3.900 observaciones. 

## Secciones del Proyecto:
El proyecto se encuentra estructurado en 5 secciones:

**1. Fundamentos del Aprendizaje No Supervisado**
* Identificar las principales tareas que resuelve el aprendizaje no supervisado.
* Clasificar técnicas por tipo (clusterización, reducción, asociación).
* Analizar casos reales de aplicación. 

**2. Técnicas de Clusterización**
* Definir escenarios donde se aplique clusterización. 
* Explicar ventajas y desventajas de la técnica. 
* Comparar K-Means, DBSCAN y agrupamiento jerárquico teóricamente. 
* Asociar cada algoritmo a un tipo de dato o problema real. 

**3. Reducción Dimensional y Preprocesamiento**
* Preparar un dataset de alta dimensión. 
* Implementar PCA y t-SNE con scikit-learn. 
* Visualizar y comparar los resultados. 
* Justificar cuál técnica conviene para el problema actual. 

**4. Aplicación práctica de Clusterización con Python**
* Aplicar los tres algoritmos sobre el dataset preprocesado. 
* Visualizar los resultados en 2D tras reducción. 
* Calcular coeficiente de silueta y método del codo. 
* Determinar el número óptimo de clústeres.

**5. Evaluación e Informe de Resultados**
* Comparar las segmentaciones generadas. 
* Evaluar la consistencia de los resultados. 
* Sugerir usos comerciales para los segmentos. 

## Instalación
1. Clonar el repositorio desde GitHub.
2. Descargar archivo con el código en formato .ipynb y archivo correspondiente al dataset.
3. Ejecutar el código Python.
