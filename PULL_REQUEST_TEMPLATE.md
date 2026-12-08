## Descripción

<!-- Explica qué cambia y por qué. Sé concreto. -->

Closes #<!-- número del issue -->

---

## Tipo de cambio

- [ ] `feat` — nueva funcionalidad
- [ ] `fix` — corrección de bug
- [ ] `chore` — mantenimiento, dependencias, configuración
- [ ] `docs` — documentación
- [ ] `refactor` — sin cambio de comportamiento externo

---

## Validación

<!-- Obligatorio. Documenta qué checks has ejecutado y su resultado. -->

| Check | Comando | Resultado |
|-------|---------|----------|
| Lint | `...` | PASS |
| Typecheck | `...` | PASS / N/A |
| Tests | `...` | PASS / N/A |
| Coverage (≥ 85%) | `...` | PASS (<X>%) / N/A |
| Build | `...` | PASS |

**Validaciones no ejecutadas** (si aplica):
<!-- Justifica la razón y el riesgo asociado. Si no hay ninguna, borra esta línea. -->

---

## Checklist

- [ ] La rama **no es `main`** — trabajé en `feat/`, `fix/`, `chore/` o `docs/`
- [ ] He implementado el set completo de tests mínimos para cerrar la PR con tranquilidad (cobertura ≥ 85% en código ejecutable, o N/A justificado)
- [ ] Todos los checks de la tabla anterior están en PASS
- [ ] No he modificado archivos fuera del alcance del issue
- [ ] No he incluidos secretos, credenciales, tokens, claves, datos personales, endpoints internos ni detalles de infraestructura; los ejemplos están redactados
- [ ] La PR incluye `Closes #<número>` vinculado al issue
- [ ] He revisado el diff completo antes de marcar como Ready for review
- [ ] Dos auditores independientes del autor y entre sí han aprobado el último commit. Indico el SHA y, para cada auditor, su nombre, el modelo si usa IA y el enlace o referencia a su revisión.
- [ ] He verificado cada criterio de aceptación de la especificación e indicado qué prueba o comprobación lo demuestra.
- [ ] He actualizado la documentación afectada en este repositorio y en los relacionados. Enlazo los cambios externos o explico por qué la documentación sigue vigente.
- [ ] Si cambia la funcionalidad que utiliza el usuario, he actualizado los manuales de usuario funcionales afectados y enlazado las secciones modificadas.
- [ ] El análisis de **SonarQube** del último commit muestra cero incidencias nuevas en el código de la PR. Enlazo el resultado o justifico N/A si el cambio queda fuera del análisis.
