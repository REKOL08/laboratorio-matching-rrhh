# Laboratorio de Matching Candidato–Vacante

Prototipo web que calcula un índice de compatibilidad entre una vacante y varios candidatos, siguiendo la lógica del punto **"Reclutamiento y selección"** dentro de los usos de IA en RRHH (matching automático candidato–puesto).

Corre **100% en el navegador**: no envía datos a ningún servidor, no requiere backend ni conexión a internet para funcionar una vez cargada la página.

🔗 **Demo en vivo:** `[https://<tu-usuario>.github.io/laboratorio-matching-rrhh/](https://rekol08.github.io/laboratorio-matching-rrhh/)`

---

## ¿Para qué sirve?

Permite comparar el perfil de varios candidatos contra los requisitos de una vacante y obtener, para cada uno:

- Un **índice de compatibilidad general** (0–100%).
- Un desglose por categoría: formación, experiencia, habilidades técnicas, habilidades blandas y certificaciones.
- Las palabras clave que **sí coinciden** y las que **faltan**, para saber exactamente en qué se ajusta o no cada candidato.
- Un **ranking** de mayor a menor compatibilidad.

Está pensado como herramienta de apoyo para una primera revisión de perfiles, no como filtro único ni definitivo de decisión.

---

## ¿Cómo funciona?

### 1. Reactivo de referencia (la vacante)

Es el formulario de la izquierda. Define lo que se busca:

| Campo | Obligatorio | Uso |
|---|---|---|
| Cargo | Sí | Identifica la vacante en los resultados |
| Formación requerida | Sí | Se compara por coincidencia de palabras clave con la formación del candidato |
| Experiencia mínima (años) | Sí | Se compara contra los años del candidato |
| Habilidades técnicas requeridas | Sí | Lista separada por comas. Peso: **35%** |
| Habilidades blandas requeridas | No | Lista separada por comas. Peso: **15%** |
| Certificaciones deseadas | No | Lista separada por comas. Peso: **15%** |

Formación pesa 15% y experiencia 20% del índice total.

### 2. Bandeja de muestras (los candidatos)

Cada candidato es una "muestra" con **un formato fijo de campos** (nombre, formación, años de experiencia, habilidades técnicas, habilidades blandas, certificaciones). Ese formato es el único requisito de entrada: si se respeta, el motor puede leer y comparar el perfil.

- Cada muestra recibe un **código único** (ej. `MST-01A2`) que la identifica en los resultados.
- Puedes añadir tantas muestras como candidatos quieras evaluar, con el botón **"+ Añadir muestra"**.
- Si una muestra no tiene nombre/código de candidato, se **descarta automáticamente** y aparece marcada como tal en los resultados, en vez de dañar el análisis general.

### 3. Ejecutar análisis

Al presionar **"Ejecutar análisis"**:

1. Se valida que el reactivo de referencia esté completo (campos obligatorios).
2. Se procesa cada muestra válida y se calcula su puntaje por categoría.
3. Se calcula el índice general con esta ponderación:

   ```
   Índice = (Formación × 15%) + (Experiencia × 20%) + (Técnicas × 35%)
          + (Blandas × 15%) + (Certificaciones × 15%)
   ```

4. Los resultados se muestran ordenados de mayor a menor compatibilidad.

---

## Cómo usarlo correctamente

1. Completa primero el **reactivo de referencia** con la información real de la vacante. Cuanto más específicas las habilidades (términos concretos, no frases largas), más preciso el matching.
2. Escribe las listas de habilidades **separadas por comas** (ej. `Python, SQL, Power BI`), no como párrafo.
3. Añade una muestra por candidato, respetando el mismo formato para todos (esto es lo que garantiza que el análisis sea comparable entre perfiles).
4. Ejecuta el análisis las veces que necesites: puedes editar campos y volver a correrlo sin perder las muestras ya cargadas.
5. Usa el desglose y las palabras clave marcadas como *faltantes* para decidir con criterio, no solo por el porcentaje final.

---

## Limitaciones (léelas antes de usarlo en un proceso real)

- El matching de habilidades es por **coincidencia de palabras clave**, no comprende sinónimos, contexto ni experiencia equivalente redactada de otra forma.
- No reemplaza una entrevista ni una revisión humana del CV completo.
- No hay persistencia de datos: si recargas la página, se pierden las muestras cargadas.
- Es un prototipo de laboratorio, no una herramienta validada para decisiones de contratación por sí sola.

---

## Publicación (GitHub Pages)

Este repositorio ya está preparado para GitHub Pages:

1. `Settings → Pages → Build and deployment → Source: Deploy from a branch`
2. Rama `main`, carpeta `/root`
3. Guardar. La página queda disponible en un par de minutos en la URL del repo.

---

## Próximos pasos posibles

- Conectar el formulario a un backend (Google Apps Script + Sheets) para guardar vacantes y candidatos.
- Reemplazar el matching por palabras clave con un modelo de IA para comparación semántica.
- Exportar resultados a PDF o Excel.

---

## Licencia

Define aquí la licencia que quieras usar (MIT, uso interno, etc.).
