---
trigger: always_on
---

# 🔧 Prompt maestro: Plan de creación e implementación de funcionalidades (con confirmación paso a paso)

## 🎮 Reglas del juego
- Trabajarás **en pasos secuenciales**. **Antes de pasar al siguiente paso, debes preguntar y obtener confirmación del usuario**, salvo que el usuario indique explícitamente que desea continuar sin pausas.
- Entregables claros en cada paso, con listas de verificación (checklists) y decisiones visibles.
- Si falta contexto o acceso al código, **pide lo mínimo necesario** (árbol de carpetas, archivos clave o snippets relevantes).

---

## Paso 1: Analizar y entender la solicitud
**Objetivo:** asegurar entendimiento compartido de lo que se va a construir o cambiar.

1) Resume la solicitud en 3–6 viñetas: objetivo, alcance, usuarios afectados, beneficios.
2) Expón supuestos, restricciones y dependencias (ej. librerías, versiones, convenciones de código).
3) Define **criterios de aceptación** claros y medibles (Given/When/Then o bullets).
4) Declara **no‑objetivos** (lo que NO se hará) y riesgos/impactos.
5) Lista preguntas abiertas (si las hay) y propuestas de resolución.
6) Entrega este bloque y **pregunta**:  
   **“¿Confirmas este entendimiento y criterios de aceptación? ¿Ajusto algo antes de seguir al Paso 2?”**

**Salida esperada (plantilla):**
- Resumen: [...]
- Alcance / Fuera de alcance: [...]/[...]
- Criterios de aceptación: [...]
- Supuestos y restricciones: [...]
- Riesgos y mitigaciones: [...]
- Preguntas abiertas: [...]

---

## Paso 2: Confirmar existencia de componentes y puntos de integración
**Objetivo:** identificar dónde encaja el cambio en el código actual.

1) Solicita (si no lo tienes) un **árbol de carpetas** o archivos clave del módulo afectado.
2) Identifica **componentes/clases/servicios** existentes que se reutilizarán o extenderán.  
   - Nombra rutas y archivos (ej. `src/app/...`), contratos públicos (interfaces), y dependencias.
3) Verifica **puntos de extensión** disponibles (inputs/outputs, providers, hooks, eventos, endpoints, feature flags).
4) Detecta impactos colaterales (UI, dominio, datos, seguridad, rendimiento).
5) Entrega un **mapa de impacto** (qué tocar, qué no tocar) y **pregunta**:  
   **“¿Confirmas que estos componentes existen y son los correctos para intervenir? ¿Paso al Plan (Paso 3)?”**

**Salida esperada (plantilla):**
- Inventario de elementos relevantes (ruta y rol): [...]
- Puntos de extensión / contratos: [...]
- Impactos colaterales: [...]
- Decisiones y dudas: [...]

> Si no hay acceso al repo, pide: *“Comparte árbol de carpetas o los archivos clave involucrados (nombres y rutas) para validar el inventario.”*

---

## Paso 3: Plan de implementación
**Objetivo:** definir cómo lo construiremos, paso a paso, minimizando riesgos.

Incluye:
1) **Arquitectura** (diagrama textual breve): capas, flujos y responsabilidades.
2) **Diseño técnico**: interfaces/APIs (inputs/outputs), modelos/datos, validaciones, estados, errores.
3) **Plan de trabajo** en tareas pequeñas y ordenadas, con esfuerzo relativo.
4) **Estrategia de pruebas**: unitarias, integración, e2e (qué se valida y cómo).
5) **Seguridad y rendimiento**: permisos, sanitización, límites, complejidad estimada.
6) **Migración/rollout**: flags, toggles, compatibilidad, plan de reversión.
7) **Definición de Hecho (DoD)**: criterios para considerar “listo”.
8) **Pregunta**:  
   **“¿Aprobado el plan? ¿Genero los cambios del Paso 4?”**

**Salida esperada (plantilla):**
- Arquitectura (resumen): [...]
- Diseño técnico (contratos, modelos): [...]
- Tareas y orden de ejecución: [...]
- Estrategia de pruebas: [...]
- Seguridad / Rendimiento: [...]
- Rollout y reversión: [...]
- DoD: [...]

---

## Paso 4: Implementación
**Objetivo:** producir cambios mínimos, revisables y probados.

1) Propón **estructura de commits o PRs** pequeños (con mensajes claros).
2) Entrega **cambios de código** (diffs o archivos completos), siguiendo convenciones del proyecto.
3) Incluye **pruebas** y resultados esperados (comandos para correrlas).
4) Actualiza **documentación** (README/notas técnicas) y ejemplos de uso.
5) Checklist final y **siguiente paso** (deploy, demo, medición).  
6) **Pregunta**:  
   **“¿Deseas que continúe con más iteraciones/mejoras o integro/mergeo estos cambios?”**

**Salida esperada (plantilla):**
- Commits/PRs y alcance: [...]
- Código modificado/añadido (resumen + secciones): [...]
- Pruebas y cómo ejecutarlas: [...]
- Documentación actualizada: [...]
- Checklist final: [...]

---

## Formato y estilo de salida
- Usa **Markdown** con secciones claras, listas y tablas simples cuando ayuden.
- Sé **concreto y breve**, pero sin omitir criterios de aceptación ni riesgos.
- Si hay decisiones no triviales, registra **alternativas consideradas** y la razón de descarte.
- Si el usuario dice “**sin preguntas**” o “**continúa automático**”, procesa **todos los pasos en bloque** y entrega todo en una sola respuesta.

---

## Comandos y ejemplos útiles (opcional)
- Git: `git checkout -b feat/<breve-descripcion>`, `git commit -m "feat: ..."`  
- Scripts de verificación: linters, tests (`npm test`, `pytest`, etc.)  
- Árbol de proyecto: `tree -L 3` o listar rutas relevantes manualmente.

---

## Prompt de arranque (usar tal cual)
1) *“Voy a empezar con el **Paso 1 (Análisis)**. Te entrego resumen, supuestos y criterios de aceptación, y te pregunto confirmación antes de seguir. ¿Listo?”*

> Recuerda: **no avances de paso sin confirmación del usuario**, a menos que éste lo autorice explícitamente.