# Diagnóstico inicial del proyecto y creación del sistema de memoria

- **Fecha**: 2026-12-16
- **Estado**: `Completado`
- **Commits relacionados**: Sin commits nuevos de código app; documentación agregada en `agentes/documents/`.

---

## 1. Contexto / Objetivo
Al iniciar una conversación nueva sin memoria de sesiones anteriores, se necesitaba:
1. Reconstruir el estado actual del proyecto **TuCambio** leyendo el repositorio.
2. Resolver la pérdida de contexto entre conversaciones creando la carpeta `agentes/documents/` para almacenar reportes de trabajo y definir una estructura estándar para los archivos `.md` de memoria.

---

## 2. Qué se hizo
- Se inspeccionó el estado del repositorio (`package.json`, `git status`, `git log`, `AGENTS.md`, `agentes/planificacion.md` y estructura de `src/`).
- Se creó la carpeta `agentes/documents/` con la estructura base de memoria del proyecto:
  - Guía de uso, convenciones de nombrado e índice vivo en [`agentes/documents/README.md`](./README.md).
  - Plantilla estándar para futuros reportes en [`agentes/documents/_TEMPLATE.md`](./_TEMPLATE.md).
  - Primer reporte de sesión (este documento).
- Se actualizó [`AGENTS.md`](../../AGENTS.md) con la sección **Memoria del proyecto y forma de trabajo** para que toda nueva conversación se ponga al día automáticamente con lo último realizado, respete el flujo de trabajo paso a paso del proyecto y documente los avances al terminar.
- Se consultó la documentación oficial de Expo sobre compilación Android local vs nube, se verificó que el equipo no tiene JDK 17 ni Android Studio/SDK instalados, y se registró en [`agentes/planificacion.md`](../planificacion.md) la decisión de **descartar la compilación local** y continuar compilando las APK mediante **EAS Build en la nube**.

---

## 3. Cómo se hizo (Detalles técnicos)

### Diagnóstico observado del repositorio
- **Stack detectado en `package.json`**: Expo `~58.0.26`, Expo Router `~58.0.32`, React `19.3.0`, React Native `0.88.1`, TypeScript `~6.0.3`, gestor `pnpm` (`pnpm-lock.yaml` presente).
- **Avance registrado en `agentes/planificacion.md` y `git log` (Pasos 1 al 6)**:
  - **Paso 1**: Repositorio vinculado a `https://github.com/Drds212/TuCambio` y `README.md` actualizado.
  - **Paso 2**: Limpieza del template inicial de Expo (`a5c619b`).
  - **Paso 3**: Paleta dark en `src/constants/colors.ts` y layout en `src/app/_layout.tsx` (`a6dcff4`).
  - **Paso 4**: Tarjeta principal (*Hero Card*) y selector BCV Oficial / Paralelo debajo en `src/app/index.tsx` (`19c13b3`).
  - **Paso 5**: Arquitectura para DolarApi (`src/types/dolar.ts`, `src/services/dolarApi.ts`, `src/hooks/useDolarRates.ts`) conectada con *pull-to-refresh* (`8e5a57f`).
  - **Paso 6**: Configuración Android (`com.drds212.tucambio`) en `app.json` y perfil `preview` en `eas.json` (`47de7c5`); workflow de GitHub Actions agregado (`ca38f98`) y luego removido (`95d705f`).
- **Cambios locales sin commitear observados con `git diff`**:
  - `app.json`: agregados `extra.router.asyncRoutes.web: true` y `extra.eas.projectId: "4cdc4766-c5e4-45dc-89d8-0dc48a2be42f"`.
  - `agentes/planificacion.md`: actualizado el comando de la Opción A del Paso 7 a `pnpm dlx eas-cli build -p android --profile preview`.

### Archivos creados o modificados en esta sesión
- `AGENTS.md` — Agregada la sección **Memoria del proyecto y forma de trabajo** (lectura inicial obligatoria de planificación e índice/último reporte, reglas de trabajo paso a paso y actualización de reportes al cierre).
- `agentes/planificacion.md` — Marcado el **Paso 7** como resuelto: confirmada la Opción A (EAS Build en la nube) y descartada la Opción B (compilación local).
- `agentes/documents/README.md` — Índice de reportes, reglas de redacción, forma de trabajo y convención de nombres (`YYYY-MM-DD_NN_tema-corto.md`).
- `agentes/documents/_TEMPLATE.md` — Plantilla estándar de 6 secciones para documentar cada sesión.
- `agentes/documents/2026-12-16_01_diagnostico-y-sistema-de-memoria.md` — Resumen de esta conversación.

---

## 4. Decisiones técnicas y por qué
- **Índice centralizado (`README.md`) + reportes individuales fechados**: Evita que un agente en una sesión futura tenga que leer todos los `.md` históricos para orientarse; basta con leer `README.md` y abrir los reportes recientes o relevantes.
- **Formato cronológico `YYYY-MM-DD_NN_tema-corto.md`**: Garantiza orden natural al listar archivos y distingue múltiples sesiones del mismo día.
- **Plantilla enfocada en "qué, cómo, por qué, verificación y pendientes"**: Evita resúmenes vagos y conserva el contexto de decisiones técnicas que no es evidente solo leyendo el código.
- **Mantener EAS Build en la nube y descartar compilación local**: En Windows, `eas build --local` no tiene soporte nativo (solo macOS/Linux) y `npx expo run:android` requiere instalar Android Studio/Android SDK además de JDK 17. Por peso en disco del equipo, se mantiene `pnpm dlx eas-cli build -p android --profile preview` para generar `.apk`.

---

## 5. Verificación
- Inspección realizada mediante lectura directa de archivos y comandos `git status -s`, `git log -n 10 --oneline` y `git diff`.
- No se modificó código fuente de `src/`, por lo que no fue necesario ejecutar `tsc --noEmit` ni `expo lint`.

---

## 6. Pendientes / Siguiente paso
- [ ] Hacer commit de los cambios pendientes en `app.json`, `AGENTS.md`, `agentes/planificacion.md` y `agentes/documents/` cuando el usuario lo indique.
- [ ] **Pendientes del MVP**: Modo offline con caché local (`AsyncStorage`), calculadora/conversor rápido USD/VES y compartir/copiar tasa.
