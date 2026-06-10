# Proyecto Final Inteligencia Artificial - Regresión y Visión Artificial

Este repositorio contiene el código y la memoria del proyecto final para la asignatura de Inteligencia Artificial Aplicada a Internet de las Cosas (IAIC), perteneciente al Máster en Internet De Las Cosas (IoT) de la Universidad Complutense de Madrid. 

El proyecto ha sido desarrollado conjuntamente por [Álvaro](https://github.com/alvaromartinez27) y [Jorge](https://github.com/Holasv1). Su objetivo principal es aplicar técnicas avanzadas de Machine Learning y Deep Learning para resolver dos problemas relacionados con el sector automovilístico, con el objetivo de aplicar diferentes técnicas de **Inteligencia Artificial**, y el uso de **Inteligencia Artificial Explicable (XAI)** para entender cómo y por qué los modelos toman sus decisiones.

Para lograrlo, el trabajo de investigación y desarrollo está dividido en dos grandes bloques:
1. **Análisis Tabular:** Predicción del precio de mercado de vehículos mediante modelos de regresión, partiendo de sus características mecánicas y de diseño.
2. **Visión Artificial:** Detección de daños estructurales en vehículos tras sufrir accidentes, procesando fotografías mediante Redes Neuronales Convolucionales (CNN) y Transfer Learning.

## 1. Dataset Tabular (Predicción de Precios de Coches)
El objetivo de esta parte es predecir el precio de venta de coches en base a sus características físicas y mecánicas (Regresión).

* **Archivo principal:** `tabular_dataset.ipynb`
* **Preprocesado:** Extracción de marca, limpieza de datos, One-Hot Encoding y estandarización (StandardScaler).
* **Modelos Evaluados (8):**
  * Clásicos: Regresión Lineal, KNN, SVR, Decision Tree.
  * Avanzados (Ensembles): Random Forest, XGBoost, LightGBM, CatBoost.
* **Técnicas de Inteligencia Artificial Explicable (XAI):** Permutation Feature Importance (PFI), SHAP, Partial Dependence Plots (PDP) y LIME.

## 2. Dataset de Imágenes (Detección de Daños en Coches)
El objetivo de esta parte es clasificar si una imagen de un coche presenta daños o está intacto (Clasificación Binaria).

* **Archivo principal:** `imagenes_dataset.ipynb`
* **Preprocesado:** Redimensionamiento a 224x224, normalización y Data Augmentation (rotación, brillo, volteo) usando `torchvision.transforms`.
* **Modelos Evaluados (8):**
  * Clásicos (Estadísticos): Regresión Logística, Random Forest, SVM.
  * Red Neuronal propia: Custom CNN (entrenada desde cero).
  * Transfer Learning: EfficientNet-B0, MobileNetV3, ShuffleNetV2, MnasNet.
* **Técnicas de Inteligencia Artificial Explicable (XAI):** Occlusion Sensitivity, Saliency Maps, Integrated Gradients y Grad-CAM.

## Estructura del repositorio
* Los notebooks de Jupyter (`.ipynb`) contienen el código documentado.
* El archivo `Memoria proyecto final.pdf` contiene el informe técnico y metodológico detallado del proyecto.

*(Nota: Los datasets originales no se incluyen en el repositorio por su elevado peso).*
