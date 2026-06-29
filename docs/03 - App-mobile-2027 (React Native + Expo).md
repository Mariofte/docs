---

## tags: \[frc, proyecto, react-native, expo, nativewind, activo, scouting\] created: 2026-06-24

# App-mobile-2027 (React Native \+ Expo)

\[\!info\] Estado: dirección oficial activa Este es el proyecto en construcción y **prioritario**. Toda funcionalidad nueva de scouting se desarrolla aquí. Elegido tras evaluar 8 tecnologías — ver el razonamiento completo en \[\[Decision\_Tecnica\_Scouting\]\]. Ver también el documento raíz \[\[00 \- Patrones y Estandares del Equipo\]\].

## Stack técnico

| Pieza | Versión / Tecnología |
| :---- | :---- |
| Framework | Expo SDK 56 |
| React Native | 0.85.3 |
| React | 19.2.3 |
| Lenguaje | JavaScript (deliberadamente, **no** TypeScript) |
| Estilos | NativeWind v4 (Tailwind CSS sobre React Native) |
| Librería de componentes | AniUI (patrón "shadcn para RN" — copia código fuente, no instala paquete opaco) |
| Variantes de componentes | `class-variance-authority` (cva) |
| Combinación de clases | `clsx` \+ `tailwind-merge`, vía helper `cn()` |
| Validación de props | `prop-types` |
| Animaciones (dependencia de AniUI) | `react-native-reanimated` 4.3.1, `react-native-worklets` |
| Iconos (dependencia de AniUI) | `react-native-svg` |

## Por qué este stack (decisiones registradas)

### React Native \+ Expo, no Vite/PWA

Resuelve el requisito no negociable de offline-first confiable en iOS y Android con un solo código fuente. Ver \[\[Decision\_Tecnica\_Scouting\]\] secciones 2 y 3 para la comparación completa contra Flutter, .NET MAUI, Kotlin Multiplatform, etc.

### NativeWind en vez de `StyleSheet.create` puro

El equipo (específicamente Mario, lead de software) venía de un fondo fuerte de Bootstrap/utility-classes. NativeWind da una sintaxis de `className` equivalente a Tailwind, evitando escribir objetos `StyleSheet.create` para cada estilo. Importante: **NativeWind no es "Bootstrap convertido automáticamente"** — es un sistema de utilidades distinto (Tailwind), hay que aprender los nombres de clase de Tailwind, no son los mismos que Bootstrap.

### AniUI como fuente de componentes base

A diferencia de una librería de componentes tradicional (que se instala como paquete y permanece opaca), AniUI funciona vía CLI que **copia el código fuente directamente al proyecto** (`src/components/ui/`). Esto da control total del código, igual que el patrón shadcn/ui en el ecosistema web. Trade-off: hay que mantenerlo manualmente, no recibe actualizaciones automáticas vía `npm update`.

## Estructura de carpetas (actual)

App-mobile-2027-main/

├── App.js

├── app.json

├── babel.config.js          ← jsxImportSource: nativewind \+ alias @/ vía module-resolver

├── metro.config.js          ← withNativeWind(config, { input: './global.css' })

├── global.css                ← @tailwind base/components/utilities

├── jsconfig.json             ← alias @/ para autocompletado en el editor

├── tailwind.config.js        ← preset de NativeWind \+ theme "Default (neutral)"

├── .aniui.json                ← config del CLI de AniUI

├── src/

│   ├── components/

│   │   └── ui/

│   │       ├── button.jsx

│   │       ├── card.jsx

│   │       ├── text.jsx

│   │       └── inputs/

│   │           └── InputOfText.jsx

│   └── utils/

│       └── utils.js          ← función cn()

\[\!note\] Carpetas pendientes de crear Según el plan de trabajo, faltan: `src/components/ui/inputs/Counter.js`, `CheckboxGroup.js`, `SelectInput.js`, `RadioGroup.js`; `src/hooks/` (vacía); `src/screens/`; `src/service/` (vacía); `src/styles/` (vacía, en transición desde `colors.js`/`styles.js` hacia el theme de Tailwind); `src/utils/` además de `utils.js` debería incorporar un `Logger` portado (ver \[\[00 \- Patrones y Estandares del Equipo\#2.1 El patrón Logger\]\], pendiente de migrar).

## Configuración de NativeWind — los 4 archivos que deben estar sincronizados

1. **`babel.config.js`** — necesita `jsxImportSource: "nativewind"` en el preset de Expo, más el plugin `nativewind/babel`:  
     
   module.exports \= function (api) {  
     
     api.cache(true);  
     
     return {  
     
       presets: \[  
     
         \["babel-preset-expo", { jsxImportSource: "nativewind" }\],  
     
         "nativewind/babel",  
     
       \],  
     
       plugins: \[  
     
         \["module-resolver", { root: \["./"\], alias: { "@": "./" } }\],  
     
       \],  
     
     };  
     
   };  
     
2. **`metro.config.js`** — debe envolver la config default con `withNativeWind`:  
     
   const { getDefaultConfig } \= require("expo/metro-config");  
     
   const { withNativeWind } \= require('nativewind/metro');  
     
   const config \= getDefaultConfig(\_\_dirname);  
     
   module.exports \= withNativeWind(config, { input: './global.css' });  
     
3. **`global.css`** — el archivo fuente de Tailwind, importado como **primera línea** de `App.js`:  
     
   @tailwind base;  
     
   @tailwind components;  
     
   @tailwind utilities;  
     
4. **`app.json`** — debe **no** tener `experiments.reactCompiler: true` (incompatibilidad conocida con NativeWind en este punto del setup).

\[\!warning\] Error típico al romper esta sincronización Si falta `babel-preset-expo` como dependencia explícita (a veces npm no lo deja en el nivel correcto del árbol de `node_modules`), Metro falla con `Cannot find module 'babel-preset-expo'`. Solución: `npm install --save-dev babel-preset-expo` explícito, luego `npx expo start -c` para limpiar caché.

## El alias `@/`

Configurado vía `babel-plugin-module-resolver` (Babel) \+ `jsconfig.json` (autocompletado en VS Code, ya que el proyecto es JS puro, no usa `tsconfig.json`). Permite importar así, sin rutas relativas largas:

import { Button } from "@/src/components/ui/button";

import { Input } from "@/src/components/ui/inputs/Input";

## Componentes ya instalados vía AniUI

### `Button` (`button.jsx`)

const buttonVariants \= cva(

  "flex-row items-center justify-center rounded-md min-h-12 min-w-12",

  {

    variants: {

      variant: { default: "bg-primary", secondary: "bg-secondary", outline: "...", ghost: "...", destructive: "...", link: "..." },

      size: { sm: "...", md: "...", lg: "...", icon: "..." },

    },

    defaultVariants: { variant: "default", size: "md" },

  }

);

Soporta `loading` (muestra `ActivityIndicator`), `icon`/`iconAfter`, y deshabilita automáticamente si `loading` es `true`.

### `Card`, `CardHeader`, `CardTitle`, `CardDescription`, `CardContent`, `CardFooter` (`card.jsx`)

Composición de sub-componentes, todos aceptando `className` para extender/sobreescribir estilos vía `cn()`.

### `Text` (`text.jsx`)

⚠️ Punto de fricción ya resuelto: el archivo importa `Text` de `react-native` pero **exporta su propio componente también llamado `Text`** — requiere el alias `import { Text as RNText } from "react-native"` para evitar una llamada recursiva infinita. Si se vuelve a generar este archivo vía `npx aniui add text`, verificar que el alias esté presente.

const textVariants \= cva("text-foreground", {

  variants: {

    variant: { h1: "...", h2: "...", h3: "...", h4: "...", p: "...", lead: "...", large: "...", small: "...", muted: "..." },

  },

  defaultVariants: { variant: "p" },

});

## Componente propio: `Input` (`src/components/ui/inputs/InputOfText.jsx`)

Construido a mano siguiendo el mismo patrón `cva` que `Button`/`Text`, para mantener consistencia visual con los componentes de AniUI:

const inputVariants \= cva(

  "w-full rounded-md border bg-background px-3 py-2.5 text-base text-foreground",

  {

    variants: {

      state: {

        default: "border-input",

        error: "border-destructive",

        disabled: "border-input opacity-50",

      },

    },

    defaultVariants: { state: "default" },

  }

);

export function Input({ label, placeholder, value, onChangeText, error \= "", keyboardType \= "default", secureTextEntry \= false, editable \= true, className, ...props }) {

  const state \= \!editable ? "disabled" : error ? "error" : "default";

  // ...

}

Mismo contrato conceptual que el `Input` de \[\[02 \- App-FRC-2.0 (React \+ Vite)\#Input genérico (input.jsx)\]\] (label, placeholder, value, error), pero:

- `onChange` → `onChangeText` (nombre de prop nativo de RN, recibe el string directo, no un evento)  
- `type` (string libre de HTML) → `keyboardType` \+ `secureTextEntry` (RN no tiene un solo atributo "type" unificado)  
- Usa el patrón de "estado derivado" (`state`) en vez de className condicional repetido — ver \[\[00 \- Patrones y Estandares del Equipo\#2.5 Patrón de "estado derivado" para variantes visuales\]\]

## Pendientes según el plan de trabajo activo

1. **Componentes de input restantes** (siguiendo el mismo patrón `cva`): `Counter`, `CheckboxGroup`, `SelectInput`/`RadioGroup`, `ToggleSwitch`.  
   - `Counter`: contrato de props idéntico al de \[\[02 \- App-FRC-2.0 (React \+ Vite)\#Counter (counter.jsx)\]\] (`title`, `count`, `onIncrement`, `onDecrement`, `onReset`) — ya hay una primera versión visual aprobada (botones de 44px de alto para facilitar el tap rápido durante un match).  
   - `CheckboxGroup`/`SelectInput`: deben preservar el contrato de `options: {value, label}[]` visto en \[\[02 \- App-FRC-2.0 (React \+ Vite)\#CheckboxGroup (checkboxGroup.jsx)\]\], porque el futuro `season_2026.json` describirá las opciones de cada campo con esa misma forma.  
2. **Formulario dinámico** — el componente central de la arquitectura, que lee `season_2026.json` y renderiza los inputs correctos automáticamente, sin tocar código cada temporada. Ver \[\[Decision\_Tecnica\_Scouting\]\] sección 5\.  
3. **Persistencia con `expo-sqlite`** (no `AsyncStorage`/localStorage) — tabla `matches` con columnas fijas \+ columna `game_data` en JSON, replicando el modelo de \[\[Decision\_Tecnica\_Scouting\]\] sección 6.1.  
4. **Sincronización con Supabase** cuando haya conexión — reusando el patrón de wrapper visto en \[\[01 \- App-2026-Frontend (Vanilla JS)\#service/database.js — wrapper de Supabase\]\], adaptado para leer desde SQLite local en vez de enviar directo.  
5. **Portar el `Logger`** — adaptando la flag `DEBUG` de `import.meta.env` (Vite) a `__DEV__` (global de React Native) o una constante de config propia.

## Errores ya resueltos durante el setup (para no repetirlos)

- `ReferenceError: Property 'X' doesn't exist` → variable usada sin importar/declarar (pasó con `colors`, `styles`, `View`). Siempre revisar que el import exista antes de depurar más a fondo.  
- `Cannot find module 'babel-preset-expo'` → faltaba como devDependency explícita pese a venir transitivamente de `expo`.  
- Import con alias `@/...` sugerido por AniUI sin que `babel-plugin-module-resolver` estuviera configurado → resuelto agregando el plugin a `babel.config.js` \+ `jsconfig.json`.  
- Componentes generados en `.tsx` por AniUI aunque se eligió "No" a TypeScript en el setup → no rompe el build (Expo compila TSX nativamente sin config extra), pero por convención del proyecto se prefieren archivos `.jsx`/`.js`.

