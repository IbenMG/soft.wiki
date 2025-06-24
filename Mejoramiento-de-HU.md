## Mejoramiento de HU

-Corrijan los errores que SonarQube encontró.
## ✨ Refactor: Reducción de Complejidad Cognitiva en `modificar_fuente`

Durante el análisis con **SonarCloud**, se detectó un problema de alta **complejidad cognitiva** en la función:

📄 `entrega_hito_N4/buscador_fuentes/services/gestor_fuentes.py`

> 🧠 *"Refactor this function to reduce its Cognitive Complexity from 18 to the 15 allowed."*

---

### 📌 ¿Qué es la complejidad cognitiva?

La complejidad cognitiva mide cuán difícil es para una persona entender el flujo de una función.  
El análisis encontró:

- ❌ Demasiados niveles de condicionales (`if`, `for`, etc.)
- ❌ Lógica entrelazada que dificulta el mantenimiento
- ⚠️ Superó el umbral permitido por SonarCloud (15)

---

### ✅ Solución aplicada

La función fue **refactorizada** para:

- Separar responsabilidades
- Reducir condicionales anidados
- Mejorar la legibilidad

#### 🛠 Código refactorizado:

```python
@staticmethod
def modificar_fuente(nombre, nuevo_nombre=None, nuevo_link=None, nuevas_etiquetas=None):
    fuentes_por_etiqueta = GestorFuentes.cargar_etiquetas()
    fuente_original = None
    etiqueta_origen = None

    # Buscar la fuente y su etiqueta original
    for etiqueta, fuentes in fuentes_por_etiqueta.items():
        for fuente in fuentes:
            if fuente["nombre"] == nombre:
                fuente_original = fuente
                etiqueta_origen = etiqueta
                break
        if fuente_original:
            break

    if not fuente_original:
        return  # Fuente no encontrada, no hacer nada

    # Actualizar datos si no se cambiarán las etiquetas
    if not nuevas_etiquetas:
        if nuevo_nombre:
            fuente_original["nombre"] = nuevo_nombre
        if nuevo_link:
            fuente_original["link"] = nuevo_link
        GestorFuentes.guardar_etiquetas(fuentes_por_etiqueta)
    else:
        # Si se cambian las etiquetas, se elimina y se vuelve a agregar
        GestorFuentes.eliminar_fuente(nombre)
        GestorFuentes.agregar_fuente(
            nuevo_nombre or nombre,
            nuevo_link or fuente_original.get("link"),
            nuevas_etiquetas
        )


-Suban la nueva versión del código.

-Re-inspeccionen ese código y guárdenlo también en la carpeta inspections/.