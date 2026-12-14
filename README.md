# Computer Vision Labs — Procesamiento de Imágenes y Detección con OpenCV

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-cv2-5C3EE8?logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Scientific-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)

Colección de **4 cuadernos Jupyter interactivos** desarrollados en **Python + OpenCV + NumPy + Matplotlib** que cubren técnicas fundamentales y aplicadas de **Visión por Computadora**: transformación de espacios de color, detección de bordes y contornos, coincidencia de plantillas (*Template Matching*), detección de patrones geométricos y detección de rostros con **Haar Cascades**.

---

## Evidencias Visuales Generadas

| 1. Procesamiento Básico | 2. Detección de Contornos (6 externos) |
| :---: | :---: |
| ![Procesamiento](01_procesamiento.jpg) | ![Contornos](02_contornos.jpg) |

| 3. Coincidencia de Plantilla (`(500, 250)`) | 4. Detección de Rostros (Haar Cascades — 3 rostros) |
| :---: | :---: |
| ![Plantilla](03_plantilla.jpg) | ![Rostros](04_rostros_detectados.jpg) |

---

## Cuadernos Incluidos

| Archivo | Técnicas Aplicadas | Resultados Verificados |
| :--- | :--- | :--- |
| [`actividad_1_procesamiento_completa.ipynb`](actividad_1_procesamiento_completa.ipynb) | Lectura BGR → RGB / escala de grises, redimensionamiento, filtros y histogramas | Evidencia `01_procesamiento.jpg` |
| [`actividad_2_contornos_completa.ipynb`](actividad_2_contornos_completa.ipynb) | Umbralización, detección de bordes (Canny) y extracción de contornos externos | **6 contornos externos** (`02_contornos.jpg`) |
| [`actividad_3_reconocimiento_completa.ipynb`](actividad_3_reconocimiento_completa.ipynb) | *Template Matching* (`cv2.matchTemplate`) y detección facial con `haarcascade_frontalface_default.xml` | Error mínimo `0.0001` en `(500, 250)` + **3 rostros detectados** (`03_plantilla.jpg`, `04_rostros_detectados.jpg`) |
| [`reto_integrador_vision.ipynb`](reto_integrador_vision.ipynb) | Pipeline integrador completo sobre escena, bordes, contornos, plantillas, tablero, puntos y rostros | Evidencias `A_procesamiento.jpg` a `E_tablero.jpg` |

---

## Ejecución Local

```bash
python -m venv .venv
.venv\Scripts\activate      # En Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Abre y ejecuta los cuadernos en orden dentro de Jupyter Notebook o VS Code.

---

## Autor

**Dereeck Baruc Laínez Castellanos**  
Estudiante de Ingeniería en Computación — Universidad Tecnológica de Honduras (UTH)  
GitHub: [@Dereeck11](https://github.com/Dereeck11)
