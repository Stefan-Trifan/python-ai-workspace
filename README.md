# Proyectos de aprendizaje automático con Python

Tres prácticas de clasificación de imágenes y texto. La idea es partir de un modelo sencillo, plantear qué puede mejorar y comparar los resultados para decidir qué probar después. Los notebooks recogen los experimentos y lo que se aprendió en cada uno.

## 1. Clasificación de gatos y perros

El objetivo es distinguir fotos de gatos y perros. Se comparan tres enfoques.

- **CNN de referencia.** Una red convolucional entrenada desde cero.
- **CNN con normalización.** La misma arquitectura, pero con los valores de los píxeles escalados entre 0 y 1.
- **MobileNetV2 preentrenada.** Se usa la red para extraer características de las imágenes y se entrena un clasificador nuevo.

MobileNetV2 logró el mejor resultado, con un **85 % de aciertos** en las 300 fotos adicionales.

[Abrir el notebook de gatos y perros](proyecto-1-CNN-stefan.ipynb)

## 2. Detección de spam

El objetivo es distinguir los mensajes de spam de los legítimos.

- **Bag of Words.** Se parte de Naive Bayes y se prueba a eliminar palabras muy frecuentes, añadir pares de palabras y cambiar a regresión logística.
- **Embeddings de palabras.** Se comparan los vectores aprendidos desde cero con los inicializados con GloVe.
- **LSTM bidireccional.** Se comparan entrenamientos de 10 y 2 épocas para ver el efecto del sobreajuste.
- **BERT.** Se extraen representaciones del texto y se clasifican con regresión logística.
- **TF-IDF.** Se prueba la regresión logística con dos niveles de regularización.

BERT con regresión logística obtuvo el mejor resultado en validación, con un **coeficiente de correlación de Matthews (MCC) de 0,8520**.

[Abrir el notebook de spam](proyecto-2-NLP-stefan.ipynb)

## 3. Detección de sarcasmo en titulares

El proyecto final explora qué pistas del texto ayudan a detectar el sarcasmo en titulares de noticias.

- **Bag of Words con regresión logística.** Se comparan el modelo de referencia, una variante que elimina palabras muy frecuentes y otra que añade pares de palabras.
- **TF-IDF de palabras.** Se ponderan palabras y pares de palabras para clasificarlos con regresión logística.
- **Redes neuronales.** Se prueban embeddings aprendidos con una red densa y una LSTM unidireccional que tiene en cuenta el orden de las palabras.
- **BERT.** Se extraen representaciones de los titulares y se clasifican con regresión logística.
- **TF-IDF de caracteres.** Se usan grupos de 3 a 5 caracteres consecutivos con regresión logística.

El modelo con TF-IDF de caracteres obtuvo el mejor resultado en validación y acertó el **85,80 %** de los titulares del conjunto de prueba. Como los titulares proceden de dos medios distintos, el modelo también podría estar aprendiendo sus estilos de redacción.

[Abrir el notebook de sarcasmo](proyecto-3-final-stefan.ipynb)

Los notebooks de clase y los ejercicios están en [`temario/`](temario/).
