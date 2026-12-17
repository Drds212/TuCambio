# Memoria del Proyecto (`agentes/documents`)

Esta carpeta funciona como memoria persistente entre conversaciones para cualquier agente (y para el equipo humano). Aquí se documentan reportes de sesión sobre **qué se hizo**, **cómo se hizo**, **por qué se tomaron ciertas decisiones** y **qué quedó pendiente**.

---

## Cómo usar esta memoria

1. **Al iniciar una sesión nueva**:
   - Leer primero este índice (`README.md`) y [`agentes/planificacion.md`](../planificacion.md) para ubicarse sin tener que leer todos los reportes antiguos.
   - Abrir el reporte más reciente (y los relacionados con el área a modificar) para retomar exactamente desde donde quedamos.
   - Verificar `git status -s` si hay trabajo local pendiente de commit.
2. **Forma en que trabajamos este proyecto**:
   - Avance **paso a paso**, siguiendo el orden y prioridades que define el usuario en [`agentes/planificacion.md`](../planificacion.md).
   - Código modular en `src/` (`app/` solo para pantallas/rutas; lógica y estado en `services/`, `hooks/`, `storage/`, `types/`, `constants/`, `components/`).
   - Validación con `npx tsc --noEmit` y `npx expo lint` después de modificar código.
3. **Al finalizar una tarea relevante**:
   - Crear un nuevo reporte usando la plantilla [`_TEMPLATE.md`](./_TEMPLATE.md).
   - Agregar una fila nueva en la sección **Índice de Reportes** de este archivo (ordenado del más reciente arriba al más antiguo abajo).
   - Actualizar [`agentes/planificacion.md`](../planificacion.md) si cambió el estado de algún paso.

---

## Convención de nombres

```text
YYYY-MM-DD_NN_tema-corto.md
```

- `YYYY-MM-DD`: fecha de la sesión.
- `NN`: correlativo de dos dígitos del día (`01`, `02`, ...), para ordenar múltiples sesiones en la misma fecha.
- `tema-corto`: slug en minúsculas separado por guiones (`kebab-case`) que describa el foco principal.
- Ejemplos:
  - `2026-12-16_01_diagnostico-y-sistema-de-memoria.md`
  - `2026-12-17_01_cache-offline-async-storage.md`

---

## Reglas de redacción para los reportes

- **Conciso y factual**: registrar solo rutas reales, símbolos verificados, comandos ejecutados y resultados observados.
- **Priorizar el "cómo" y el "por qué"**: el código muestra el estado final; el reporte debe explicar el razonamiento, restricciones y alternativas descartadas.
- **Separar hecho de pendiente**: dejar explícito qué quedó sin commitear, qué checks pasaron y cuál es el siguiente paso inmediato.
- **No duplicar código completo**: referenciar archivos y explicar la arquitectura o flujo en pocas líneas.

---

## Índice de Reportes

| Fecha | Reporte | Resumen breve | Estado |
| :--- | :--- | :--- | :--- |
| 2026-12-16 | [2026-12-16_01_diagnostico-y-sistema-de-memoria.md](./2026-12-16_01_diagnostico-y-sistema-de-memoria.md) | Revisión del repo, creación de memoria en `agentes/documents/`, reglas en `AGENTS.md` y decisión de compilar APK solo con EAS en la nube. | Completado |
