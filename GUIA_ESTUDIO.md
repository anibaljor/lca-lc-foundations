# Guía de Git para Estudio y Actualización Continua 🚀

Esta guía contiene las instrucciones y comandos necesarios para trabajar de manera profesional en tu repositorio local, permitiéndote tomar notas y hacer experimentos sin perder la capacidad de actualizar el curso con las novedades oficiales de LangChain.

---

## 🗺️ El Mapa de Trabajo (Cómo fluye la información)

```text
       [1. Repositorio Oficial de LangChain] (Apodo local: "upstream")
                         |
                         | (Aquí solo lees para descargar actualizaciones)
                         v
                  [2. Tu PC Local]
                         |
                         | (Aquí subes tus apuntes, notas y experimentos)
                         v
         [3. Tu Fork Personal en GitHub] (Apodo local: "origin")
```

* **`origin`**: Tu copia personal (Fork) en GitHub (`anibaljor/lca-lc-foundations`). Tienes permisos de escritura para guardar tus avances.
* **`upstream`**: El repositorio original de LangChain (`langchain-ai/lca-lc-foundations`). Solo lo usas para leer novedades.

---

## 🛠️ Flujo de Trabajo Diario

### 1. Trabajar y Estudiar en tu rama propia
Nunca trabajes directamente en `main`. Usa tu rama `estudio`:

```bash
# Cambiar a tu rama de estudio
git checkout estudio
```

*(Nota: No importa que hayas creado esta rama antes de configurar tu Fork. En Git, las ramas son locales y dinámicas; al hacer push se subirán automáticamente a tu Fork personal sin ningún problema).*

---

### 2. Guardar tus avances en GitHub (en tu Fork)
Cuando quieras respaldar tus notas, códigos ejecutados y cambios en la nube:

```bash
# 1. Preparar todos tus archivos modificados
git add .

# 2. Guardar los cambios localmente con un mensaje descriptivo
git commit -m "Mis notas y experimentos del dia"

# 3. Subir los cambios a tu repositorio personal en la nube
git push origin estudio
```

---

### 3. Mantenerte al día con las novedades de LangChain 🔄
Si quieres ver si el repositorio original de LangChain tiene actualizaciones y traerlas a tu área de estudio:

```bash
# 1. Cambiar a la rama main (que siempre debe mantenerse limpia)
git checkout main

# 2. Descargar las novedades del repositorio oficial
git pull upstream main

# 3. Volver a tu rama de estudio
git checkout estudio

# 4. Fusionar las novedades en tu rama de trabajo
git merge main
```

---

## 🔍 Comandos de Emergencia / Utilidades

* **Ver el estado actual de tus archivos modificados:**
  ```bash
  git status
  ```
* **Ver qué repositorios remotos tienes configurados:**
  ```bash
  git remote -v
  ```
* **Limpiar todos los cambios locales y volver a empezar desde cero:**
  ```bash
  git restore .
  ```
