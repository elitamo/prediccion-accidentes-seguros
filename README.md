# Predicción de accidentes en seguros de autos

**¿A qué clientes conviene revisarles la prima?** Este proyecto estima la probabilidad de que un cliente tenga un accidente y elige la decisión de menor costo para la aseguradora, no la que acierta más veces.

## Resultado

Con un umbral de decisión de 0.15, el modelo detecta **197 de 231 accidentes (85.3%)** en los datos de prueba.

| Opción | Costo de los errores |
|---|---|
| No revisar a nadie | €924,000 |
| Modelo con umbral 0.50 | €783,800 |
| Revisar a todos | €462,000 |
| **Modelo con umbral 0.15** | **€410,800** |

El costo baja 48% frente al umbral habitual y 11% frente a revisar a todos los clientes.

## El problema

El modelo puede equivocarse de dos formas, y no cuestan lo mismo:

- **Falsa alarma:** €600
- **Accidente no detectado:** €4,000

Ambos costos son supuestos del caso. Como un error cuesta casi 7 veces más que el otro, la exactitud no sirve para decidir: responder que nadie tendrá un accidente ya acierta el 77%.

## Cómo está organizado

| Notebook | Contenido |
|---|---|
| [1_Data_Understanding](1_Data_Understanding.ipynb) | Exploración: calidad de los datos y variables relacionadas con los accidentes |
| [2_Data_Preparation](2_Data_Preparation.ipynb) | Limpieza, imputación, variables nuevas, codificación y escalado |
| [3_Modelado](3_Modelado.ipynb) | Comparación de modelos, elección del umbral por costo e intervalo de confianza |

## Decisiones principales

- **Datos faltantes:** los años de licencia se completaron con la mediana de los clientes de la misma edad, porque faltaban sobre todo en los más jóvenes.
- **Fuga de información:** se excluyó el importe reclamado, que solo se conoce después del accidente.
- **Modelo:** la regresión logística (AUC 0.725) superó al árbol de decisión. Sin límites, el árbol pasó de 100% de aciertos en entrenamiento a 67% en validación cruzada.
- **Umbral:** se eligió con los datos de entrenamiento y se midió con los de prueba.

## Límites y próximos pasos

- Calcular medianas y recortes solo con entrenamiento, dentro de un `Pipeline`.
- Reducir las falsas alarmas: 7 de cada 10 clientes marcados no tuvieron un accidente.
- Probar Random Forest y gradient boosting, y calibrar las probabilidades.
- Medir cuánto cambia la decisión si cambian los costos.

## Cómo ejecutarlo

```bash
pip install pandas scikit-learn seaborn jupyter
jupyter notebook
```

Ejecuta los notebooks en orden. El segundo crea la carpeta `data/procesado`, que usa el tercero.

## Sobre los datos y el caso

Proyecto basado en el caso AutoSeguro del curso de Data Science de Datogami. La base (`data/historico_polizas_sucio.csv`) tiene 5,050 registros y es material de ese curso.

## Autor

**Elias Taboada Morveli**, estudiante de Ingeniería Empresarial en la Universidad del Pacífico (Lima, Perú).
