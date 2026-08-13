

Una historia de usuario se considera **completada** cuando cumple **la totalidad** de estos criterios. No hay cierres parciales.

- [ ] El código fue desarrollado, revisado por pares (code review) y mergeado en la rama principal
- [ ] Todos los criterios de aceptación fueron verificados y **aprobados por el Analista Funcional**
- [ ] La cobertura de pruebas unitarias sobre el módulo entregado supera el **70%**
- [ ] El endpoint o funcionalidad está documentado bajo estándar **OpenAPI/Swagger**
- [ ] El incremento fue desplegado en **Staging** sin errores críticos ni altos pendientes
- [ ] Los scripts SQL de migración están versionados y aplicados mediante el pipeline automatizado

## Evidencias que se archivan por sprint

- Scripts SQL de migración aplicados
- Diagramas de arquitectura UML y modelo entidad-relación actualizado
- Código fuente versionado con revisiones por pares firmadas
- Reportes automatizados de cobertura de código
- Capturas del flujo operativo y registros del log de auditoría

## Nota de la retrospectiva del Sprint 1

La documentación Swagger se completó al final del sprint en lugar de en paralelo al desarrollo. **Acción correctiva vigente:** la revisión del Swagger es un criterio de merge dentro del code review, no una tarea de cierre.