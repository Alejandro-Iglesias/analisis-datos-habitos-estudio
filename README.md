# Análisis de hábitos de estudio

Tarea de análisis de datos donde se predice la nota media de estudiantes
a partir de sus hábitos (horas de estudio, sueño, actividad física,
tiempo libre y nivel de concentración).

## Contenido
- **Regresión lineal simple**: relación entre horas libres y nota media.
- **Clasificación (árbol de decisión)**: predecir aprobado/suspenso usando
  todas las variables, con matriz de confusión.
- **Regresión polinómica (grado 2)** y versión con `Pipeline`.

## Tecnologías
Python, pandas, scikit-learn, seaborn, matplotlib.

## Instalación
pip install -r requirements.txt

## Uso
Los datos van en la carpeta `datos/` (`Habitos_estudio.csv` para entrenar
y `Habitos_estudio2.csv` para comprobar). Abrir `tarea.ipynb` y ejecutar
las celdas en orden.