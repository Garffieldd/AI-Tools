# 🔍 Plantilla Maestra de Protocolo de Review — Código Generado por IA

> **Instrucciones de uso:** Copia este archivo, renómbralo con el nombre del proyecto (ej. `protocol-review-scraper-leads.md`) y completa las secciones marcadas con `[...]`. Ejecuta este checklist **antes de cada commit** o correcciones que incluya código generado o modificado por IA.

---

## 📌 Identificación del Review

**Proyecto / módulo:**
`[Ej: Pipeline de ingesta de leads]`

**Archivo(s) revisado(s):**
```
[Ej:
- src/services/leads.service.ts
- src/utils/transform.ts
]
```

**Fecha:** `[YYYY-MM-DD]`
**Revisor:** `[nombre o alias]`
**Brief de origen:** `[ruta al brief, ej. briefs/brief-scraper-leads.md]`

---

## ✅ Checklist de los 5 Puntos Críticos

> Marca cada ítem al completarlo. Un ❌ sin resolver **bloquea el commit**.

---

### ☑️ Punto 1 — Alucinaciones de librerías

> *La IA puede inventar paquetes, funciones o versiones que no existen.*

**Pregunta clave:** ¿Cada `import` / `require` / `from` apunta a algo que realmente existe?

| Librería / módulo importado | ¿Existe? | ¿Documentación verificada? | ¿Mantenida activamente? | ¿Compatible con el entorno? |
|-----------------------------|----------|----------------------------|-------------------------|-----------------------------|
| `[nombre]`                  | Sí / No  | Sí / No                    | Sí / No                 | Sí / No                     |
| `[nombre]`                  | Sí / No  | Sí / No                    | Sí / No                 | Sí / No                     |

**Qué revisar:**
- [ ] Documentación oficial del paquete
- [ ] Repositorio del paquete (GitHub / PyPI / npm) — último commit, issues abiertos
- [ ] Versión instalada vs. versión usada en el código
- [ ] Que la función o método específico exista en esa versión

**Notas:**
```
[Observaciones sobre librerías revisadas o banderas rojas encontradas]
```

---

### ☑️ Punto 2 — Lógica de negocio

> *La IA falla frecuentemente en matemáticas financieras, reglas condicionales complejas y casos edge.*

**Pregunta clave:** ¿Las fórmulas, condiciones y flujos reflejan exactamente las reglas del negocio?

**Qué revisar:**
- [ ] Fórmulas críticas (totales, porcentajes, descuentos, impuestos)
- [ ] Uso correcto de tipos de datos para dinero → nunca `float`, usar `Decimal` / enteros en centavos
- [ ] Redondeos: ¿dónde ocurren? ¿el resultado es el esperado?
- [ ] Cálculos acumulativos (loops, agregaciones) — verificar con datos manuales
- [ ] Condiciones límite (`>` vs `>=`, rangos de fechas, valores nulos)
- [ ] Casos edge: input vacío, valor cero, valor negativo, lista de un solo elemento

**Casos edge probados:**

| Escenario                  | Resultado esperado | Resultado obtenido | ¿OK? |
|----------------------------|--------------------|---------------------|------|
| `[Ej: monto = 0]`          | `[Ej: retorna 0]`  |                     |      |
| `[Ej: lista vacía]`        | `[Ej: retorna []]` |                     |      |
| `[Ej: valor negativo]`     |                    |                     |      |

**Notas:**
```
[Detallar cualquier discrepancia encontrada en la lógica]
```

---

### ☑️ Punto 3 — Seguridad

> *El código puede ser funcional y aun así tener vulnerabilidades críticas. La IA no prioriza seguridad por defecto.*

**Pregunta clave:** ¿Hay algún vector de ataque o exposición de datos en este código?

**Qué revisar:**
- [ ] **Inyección SQL** — ¿se usan queries parametrizados o un ORM? ¿hay concatenación de strings con inputs del usuario?
- [ ] **Inputs sin validar** — ¿todo dato externo pasa por un schema (zod, pydantic, joi)?
- [ ] **Credenciales expuestas** — ¿hay API keys, tokens o contraseñas hardcodeadas o en logs?
- [ ] **Autenticación y autorización** — ¿se verifica la identidad y el permiso antes de ejecutar lógica sensible?
- [ ] **Datos sensibles en logs** — ¿se registra email, token, contraseña u otro PII?
- [ ] **CORS y headers** — ¿los endpoints públicos tienen restricciones correctas?
- [ ] **Dependencias con vulnerabilidades conocidas** — correr `npm audit` / `pip-audit` / `snyk`

**Hallazgos de seguridad:**

| Tipo de vulnerabilidad | Línea / función afectada | Severidad (Alta/Media/Baja) | Estado |
|------------------------|--------------------------|------------------------------|--------|
| `[Ej: Input sin validar]` | `[Ej: POST /leads L.42]` | Alta                        | ⬜ Pendiente / ✅ Resuelto |

**Notas:**
```
[Descripción de riesgos encontrados y cómo se resolvieron]
```

---

### ☑️ Punto 4 — Pérdida de contexto del brief

> *En conversaciones largas, la IA olvida constraints, convenciones y decisiones ya tomadas.*

**Pregunta clave:** ¿La solución generada respeta todo lo especificado en el brief de origen?

**Qué revisar:**
- [ ] **Constraints de código** — type hints, TypeScript estricto, separación de concerns
- [ ] **Stack permitido** — ¿se usaron solo las tecnologías definidas en §3 del brief?
- [ ] **Librerías autorizadas** — ¿no se agregaron dependencias nuevas sin justificación?
- [ ] **Estructura de carpetas / arquitectura** — ¿respeta la capa correcta (servicio, repo, ruta)?
- [ ] **Decisiones de arquitectura ya tomadas** (§3.10.4 del brief) — ¿ninguna fue ignorada?
- [ ] **Input / Output esperado** — ¿el contrato de la función coincide con §3.9 del brief?
- [ ] **Reglas de negocio del contexto** — ¿no se asumieron comportamientos no especificados?

**Discrepancias detectadas con el brief:**

| Sección del brief | Lo que dice el brief | Lo que generó la IA | Acción tomada |
|-------------------|----------------------|----------------------|---------------|
| `[Ej: §3.0]`      | `[Backend puro]`     | `[Agregó un componente React]` | `[Eliminado]` |

**Notas:**
```
[Detallar qué partes del brief se ignoraron y cómo se corrigió]
```

---

### ☑️ Punto 5 — Verificación específica del stack *(personalizar por proyecto)*

> *Este punto se adapta a tu entorno técnico real. Define aquí las reglas propias de tu stack que no están cubiertas en los puntos anteriores.*

**Pregunta clave:** ¿El código cumple con los estándares específicos de este proyecto?

```
INSTRUCCIÓN: Reemplaza los ítems de ejemplo con los que apliquen a tu stack.
Elimina los que no correspondan y agrega los que falten.
```

**Ejemplos de ítems (reemplazar / adaptar):**
- [ ] `[Tests]` Los tests nuevos se ejecutan correctamente y no rompen los existentes (`npm test` / `pytest` pasan en verde)
- [ ] `[Logs]` No se registran datos sensibles en ningún nivel de log (`debug`, `info`, `error`)
- [ ] `[Arquitectura]` El código respeta la separación en capas del proyecto (no hay lógica de BD en el controlador, etc.)
- [ ] `[Migraciones]` Si hay cambios de esquema, la migración fue generada y probada correctamente
- [ ] `[Performance]` Consultas a BD tienen índices adecuados; no hay N+1 queries
- [ ] `[Feature flags]` Funcionalidad nueva está detrás de un feature flag si corresponde
- [ ] `[i18n / l10n]` Los textos nuevos están en los archivos de traducción, no hardcodeados
- [ ] `[Ej propio]` `[Descripción de tu regla específica]`

**Notas:**
```
[Observaciones del stack específico del proyecto]
```

---

## 📊 Resultado Final del Review

| Punto | Descripción              | Estado                              |
|-------|--------------------------|-------------------------------------|
| 1     | Alucinaciones de librerías | ⬜ Pendiente / ✅ OK / ❌ Bloqueante |
| 2     | Lógica de negocio         | ⬜ Pendiente / ✅ OK / ❌ Bloqueante |
| 3     | Seguridad                 | ⬜ Pendiente / ✅ OK / ❌ Bloqueante |
| 4     | Pérdida de contexto       | ⬜ Pendiente / ✅ OK / ❌ Bloqueante |
| 5     | Stack específico          | ⬜ Pendiente / ✅ OK / ❌ Bloqueante |

**¿Listo para commit?**
- [ ] ✅ Todos los puntos en OK — se puede hacer merge
- [ ] ❌ Hay ítems bloqueantes — no hacer commit hasta resolver

**Observaciones finales:**
```
[Resumen de lo encontrado, decisiones tomadas y cualquier deuda técnica registrada]
```

---

*Plantilla versión 1.0 — Actualiza este número cuando hagas cambios estructurales al formato.*