This is an Expo/React Native mobile application. Prioritize mobile-first patterns, performance, and cross-platform compatibility.

## Expo has changed — do not trust your training data

Expo ships breaking changes every SDK release. APIs you remember are likely renamed, moved, or removed. Before writing any code that touches an Expo, EAS, or React Native API:

1. Read the major version of the `expo` package in `package.json`.
2. Fetch the matching versioned docs: `https://docs.expo.dev/versions/v<major>.0.0/`
3. For anything else, fetch https://docs.expo.dev/llms.txt — an index of all Expo docs with corrections to common LLM misconceptions. Follow its links to the specific page you need; never answer from memory.

## Commands

Use `bunx` instead of `npx` if the project uses bun (`bun.lock` present).

```bash
npx expo install <package>  # ALWAYS use instead of npm/yarn/pnpm/bun add — resolves SDK-compatible versions
npx expo start              # start the dev server
npx expo lint               # lint
npx tsc --noEmit            # typecheck
npx expo-doctor             # diagnose dependency and config issues
npx expo install --fix      # fix incompatible package versions
```

Run lint and typecheck before declaring any task done.

## Navigation & Routing

- Use **Expo Router** for all navigation. Routes live in `src/app/` — every file there is a screen, `_layout.tsx` files define navigators. Keep non-route code (components, hooks, utils) outside `src/app/`.
- Import `Link`, `router`, and `useLocalSearchParams` from `expo-router`.
- Docs: https://docs.expo.dev/router/introduction.md

## Building with EAS

Use EAS to build, sign, and submit the app in the cloud (`eas build`, `eas submit`) and to ship over-the-air updates (`eas update`) — no local Xcode or Android Studio required. Run EAS CLI as `bunx eas-cli <command>` in Bun projects, or `npx eas-cli@latest <command>` otherwise; substitute that for bare `eas` in docs examples.
Docs: https://docs.expo.dev/eas/index.md

## Rules

- If `ios/` and `android/` directories do not exist, they are generated (Continuous Native Generation). Never create or edit them by hand — configure native behavior in `app.json` and config plugins.
- Expo Go only includes its bundled native modules. After adding a library with native code, the app needs a development build: `npx expo run:ios|android` locally, or `eas build --profile development`.
- Prefer recommended Expo modules over third-party libraries, and check your available skills before adding dependencies. Docs: https://docs.expo.dev/versions/latest/index.md

## Memoria del proyecto y forma de trabajo

Para mantener continuidad entre conversaciones y respetar la forma en que trabajamos en **TuCambio**:

1. **Al iniciar una nueva conversación** (antes de proponer cambios o responder sobre el estado del proyecto):
   - Lee `agentes/planificacion.md` y `agentes/documents/README.md` para conocer la hoja de ruta y el índice de sesiones.
   - Lee al menos el reporte más reciente en `agentes/documents/` para saber exactamente qué se hizo, cómo se implementó y dónde nos quedamos.
   - Si vas a intervenir código o retomar tareas pendientes, verifica también `git status -s` para detectar cambios locales sin commitear.
2. **Forma de trabajo**:
   - El desarrollo avanza **paso a paso** según las prioridades y el orden que define el usuario en `agentes/planificacion.md`. No ejecutes pasos futuros ni hagas refactors grandes fuera del alcance pedido sin acordarlo antes.
   - Este proyecto usa `pnpm` (`pnpm-lock.yaml` presente). Para instalar dependencias compatibles con el SDK usa `npx expo install <package>`.
   - Mantén la separación de responsabilidades en `src/` (`app/` solo rutas, `components/`, `hooks/`, `services/`, `types/`, `constants/`, `storage/`).
3. **Al cerrar una tarea o sesión relevante**:
   - Crea un reporte en `agentes/documents/` siguiendo `agentes/documents/_TEMPLATE.md` (`YYYY-MM-DD_NN_tema-corto.md`) con qué se hizo, cómo, decisiones, verificación real y pendientes.
   - Agrega la fila correspondiente al inicio de la tabla en `agentes/documents/README.md` y actualiza `agentes/planificacion.md` si se completó o ajustó un paso.
