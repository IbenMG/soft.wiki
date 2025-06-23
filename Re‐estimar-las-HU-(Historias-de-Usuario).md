
# Reestimación de Historias de Usuario (HU)

## Contexto
En el **Hito 2**, se estimaron 5 Historias de Usuario (HU), de las cuales 3 no se implementaron. Se solicita volver a estimar las 5 HU, usando el método **Planning Poker**, estableciendo una nueva escala de Story Points basada en la experiencia acumulada.

---

## Nueva Escala de Story Points
Se definió una escala revisada del 1 al 11 para reflejar mejor la variabilidad del esfuerzo observado en los hitos:

- **1**: Muy trivial
- **3**: Simple
- **5**: Moderado, alguna complejidad
- **7**: Complejidad notable
- **9**: Alto esfuerzo, varios criterios
- **11**: Muy alto, desarrollo + pruebas + UX + infraestructura

---

## Estimaciones Actuales

| Historia de Usuario | Estimación Original | Estimación Revisada | Justificación |
|---------------------|---------------------|----------------------|----------------|
| **HU01 - Integración con fuentes científicas** | 5 | **9** | Requirió integración con APIs externas, manejo de errores, validación de datos y sistema de notificación. Se subestimaron los problemas con autenticación y formatos de datos. |
| **HU02 - Clasificación automática de información** | 6 | **11** | Alta complejidad técnica: desarrollo del modelo de clasificación, entrenamiento, pruebas y adaptación a categorías dinámicas. |
| **HU03 - Editor visual para informes** | 5 | **9** | El desarrollo del editor resultó más complejo: compatibilidad de formatos, vista en tiempo real, formatos enriquecidos, UX. |

---

## Análisis Comparativo respecto a Hito 2

### Justificación de Cambios

- **HU01 y HU03**: La estimación inicial fue conservadora. Al enfrentarse a la implementación, se revelaron más dependencias técnicas, especialmente en temas de UI/UX y manejo de contenido dinámico.
- **HU02**: Se subestimó significativamente. No se contempló la complejidad de clasificación inteligente, ni la necesidad de adaptar el sistema a nuevas categorías.

### Análisis de Precisión

- Se observó una desviación promedio del **+60%** en tiempo y esfuerzo respecto a lo estimado en Hito 2.
- Las causas fueron: falta de definición técnica profunda, subestimación de tareas secundarias, y ajustes durante el desarrollo.

---

Finalmente podemos decir que las estimaciones del Hito 2 fueron optimistas y que el uso de Planning Poker sigue siendo adecuado, pero requiere mejor preparación técnica previa.

