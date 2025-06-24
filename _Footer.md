## 🔐 Issue de Seguridad detectado por SonarCloud: Clave secreta expuesta en settings.py

**Archivo afectado:** `entrega_hito_N4/buscador_fuentes/settings.py`  
**Tipo de issue:** Security → Exposición de clave sensible (`SECRET_KEY`)  
**Gravedad:** Alta

---

### 🧾 Descripción

SonarCloud identificó que la clave secreta de Django (`SECRET_KEY`) está directamente escrita en el archivo de configuración:

```python
# ❌ Código inseguro actual
SECRET_KEY = 'django-insecure-4(g6tlk%e@o3c6qm^+i8iq*b&7rf0&2dwcv7opr+7=%!yo3$ax'
