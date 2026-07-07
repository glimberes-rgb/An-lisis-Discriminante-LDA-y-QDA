# Análisis Discriminante (LDA y QDA) para la Predicción de Deserción Estudiantil

Este proyecto implementa y compara los modelos de **Análisis Discriminante Lineal (LDA)** y **Análisis Discriminante Cuadrático (QDA)** para clasificar el estado académico de los estudiantes (*Graduate*, *Dropout*, *Enrolled*) utilizando métricas de rendimiento del primer y segundo semestre.

##  Cómo Ejecutar el Proyecto en Google Colab

Para replicar este análisis de forma rápida y sin configurar entornos locales, sigue estos pasos:

1. **Abrir el Notebook:**
   * Sube el archivo `Análisis_Discriminante_Guadamud Yepez Limber.ipynb` a tu Google Drive.
   * Haz doble clic sobre él y selecciona **Abrir con Google Colab**.

2. **Cargar los Datos:**
   * Asegúrate de tener el dataset cargado en tu entorno de ejecución de Colab (directorio `/content/` o `/content/sample_data/`).

3. **Ejecutar las Celdas:**
   * Ve al menú superior y selecciona **Entorno de ejecución** > **Ejecutar todas**.
   * Alternativamente, puedes usar el atajo de teclado `Ctrl + F9`.

4. **Subir cambios a GitHub de forma segura (Opcional):**
   * El cuaderno incluye una celda segura basada en `getpass` para subir los cambios a tu repositorio sin exponer tus tokens de acceso personal en texto plano.

---

##  Resumen de los Principales Hallazgos

### 1. Exploración y Desbalance de los Datos (EDA)
* El conjunto de datos real consta de **4,424 registros** y se encuentra completamente limpio de valores nulos.
* Se detectó un fuerte **desbalance de clases**: el ~50% corresponde a alumnos graduados (`Graduate`), el ~32% a deserción (`Dropout`) y apenas el ~18% a alumnos que continúan matriculados (`Enrolled`).

### 2. Comportamiento Predictivo Global
* **LDA (Líneas):** Alcanzó una exactitud (*Accuracy*) global del **68.63%**, logrando clasificar correctamente a casi 7 de cada 10 estudiantes. Actuó como un excelente regularizador ante el ruido.
* **QDA (Curvas):** Registró un *Accuracy* global del **66.82%** (2 de cada 3 estudiantes clasificados correctamente). Aunque es más flexible, asimiló cierto ruido en las zonas difusas.

### 3. Dinámica por Clases y Fronteras de Decisión
* **La Clase Mayoritaria (`Graduate`):** Ambos modelos destacaron aquí, pero LDA logró un *Recall* extraordinario del **96%**. Sin embargo, la rigidez de sus fronteras lineales absorbió demasiados falsos positivos (134 registros) de la clase intermedia.
* **El Rescate del Grupo Minoritario (`Enrolled`):** LDA colapsó en este segmento con un *Recall* de apenas el **12%**. Por el contrario, las fronteras parabólicas y dinámicas de **QDA duplicaron la sensibilidad (20%)** y mejoraron el *F1-Score Macro* general (**55.65% vs 54.59%**), demostrando una mejor adaptación matemática en las regiones de transición académica.
* **Identificación de Deserción (`Dropout`):** QDA demostró la mayor fiabilidad al emitir alertas de abandono, alcanzando una precisión máxima del **81%** (frente al 78% de LDA).
