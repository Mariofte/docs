---

## tags: \[frc, proyecto, react, vite, descartado, scouting\] created: 2026-06-24

# App-FRC-2.0 (React \+ Vite)

\[\!warning\] Estado: prototipo descartado para el producto final Este proyecto migró la lógica de \[\[01 \- App-2026-Frontend (Vanilla JS)\]\] a componentes de React, pero **no es la dirección final del equipo**. Se descartó porque el offline-first real en iOS mediante PWA es poco confiable — ver \[\[Decision\_Tecnica\_Scouting\]\] sección 2.1, opción 2\. Se conserva como referencia de lógica de componentes, ya migrada a \[\[03 \- App-mobile-2027 (React Native \+ Expo)\]\].

## Stack técnico

| Pieza | Tecnología |
| :---- | :---- |
| Framework | React 19 |
| Build tool | Vite 8 |
| Ruteo | `react-router-dom` v7 |
| Estilos | Bootstrap 5 (clases utilitarias, igual que el proyecto vanilla) |
| Validación de props | `prop-types` |
| Persistencia local | `localStorage` (vía hook propio) |

## Estructura de carpetas

App-FRC-version-2.0-main/

├── src/

│   ├── App.jsx

│   ├── main.jsx

│   ├── components/

│   │   ├── layout/          ← navbar, header, main, card de layout

│   │   ├── ui/

│   │   │   ├── Input/        ← input, textInput, selectInput, checkboxGroup, counter, ImagePreview

│   │   │   ├── form/         ← form.jsx, stepForm.jsx

│   │   │   └── FieldMap.jsx

│   ├── hooks/

│   │   ├── useLocalStorage.jsx

│   │   ├── useUserProfile.jsx

│   │   └── map/ (useMapDots, useMapDraw)

│   ├── pages/

│   │   ├── home.jsx

│   │   ├── match.jsx

│   │   └── pits.jsx

│   ├── styles/

│   └── utils/

│       └── logger.jsx

## Componentes de input (`src/components/ui/Input/`)

Todos siguen el contrato de componente controlado descrito en \[\[00 \- Patrones y Estandares del Equipo\#2.2 Componentes controlados, nunca con estado interno propio\]\]: reciben `value`, notifican con `onChange`, aceptan `error` opcional.

### `Input` genérico (`input.jsx`)

function Input({ id, label, placeholder, value, onChange, error \= "", type \= "" }) { /\* ... \*/ }

Usa un prop `type` libre (string) que se pasa directo al `<input type={type}>` de HTML — patrón típico de web, **no portable a React Native** tal cual, porque RN no tiene un atributo `type` unificado (se resuelve con `keyboardType` \+ `secureTextEntry` por separado, ver \[\[03 \- App-mobile-2027 (React Native \+ Expo)\#Input\]\]).

### `CheckboxGroup` (`checkboxGroup.jsx`)

Maneja selección múltiple. El `value` es un **array de strings**, no un solo valor:

function CheckboxGroup({ label, options \= \[\], value \= \[\], onChange }) {

  const handleCheck \= (optionValue) \=\> {

    const yaSeleccionado \= value.includes(optionValue);

    const nuevosValores \= yaSeleccionado

      ? value.filter((v) \=\> v \!== optionValue)

      : \[...value, optionValue\];

    onChange(nuevosValores);

  };

  // ...

}

`options` espera la forma `{ value: string, label: string }[]` — este contrato de shape se reutiliza también en `selectInput.jsx` y debe mantenerse igual al portar a React Native, para no romper la forma en que el `season_2026.json` describirá las opciones de cada campo dinámico.

### `Counter` (`counter.jsx`)

Mismo concepto que la versión vanilla de \[\[01 \- App-2026-Frontend (Vanilla JS)\#components/counter.js — el contador de ciclos\]\], pero como componente controlado de React:

function Counter({ title \= "", count, onIncrement, onDecrement, onReset }) { /\* ... \*/ }

Contrato de props (`title`, `count`, `onIncrement`, `onDecrement`, `onReset`) — este es el contrato que se preservó exactamente al migrar a React Native.

### `ImagePreview` (`ImagePreview.jsx`)

⚠️ **No portable directamente.** Usa APIs exclusivas de navegador: `FileReader`, `<canvas>`, `<input type="file">`. Internamente: valida tipo/tamaño de archivo, redimensiona la imagen a un máximo de 800×800px vía canvas, comprime a calidad 0.7, y expone el resultado en base64 vía `onLoad`.

Al portar esta función a React Native, debe reescribirse usando `expo-image-picker` (selección) \+ `expo-image-manipulator` (resize/compresión) — la lógica de validación (tipo permitido, tamaño máximo) se puede conservar conceptualmente, pero la implementación cambia por completo.

## `Form` y `StepForm` (`src/components/ui/form/`)

### `Form` — envoltorio de envío \+ sincronización

function Form({ id, handleSubmit, handleSync, pendientes \= 0, children }) {

  return (

    \<form id={id} onSubmit={handleSubmit}\>

      {children}

      \<button type="submit"\>Guardar\</button\>

      \<button type="button" onClick={handleSync}\>

        Sincronizar \<span className="badge"\>{pendientes}\</span\>

      \</button\>

    \</form\>

  );

}

Mismo concepto de badge de pendientes visto en el proyecto vanilla, ahora como prop (`pendientes`) en vez de leer `localStorage` directamente dentro del componente — mejora notable: el componente de UI queda desacoplado de dónde vienen los datos.

### `StepForm` — wizard de pasos

function StepForm({ children }) {

  const \[currentStep, setCurrentStep\] \= useState(0);

  const total \= children.length;

  // children\[currentStep\] — solo renderiza el paso actual

}

A diferencia de la versión vanilla (que oculta pasos con CSS pero los mantiene todos en el DOM), aquí **solo se monta el paso actual** (`children[currentStep]`) — los demás ni siquiera existen en el árbol de React mientras no son visibles. Diferencia importante a tener en cuenta: si algún paso depende de mantener su estado interno aunque no esté visible, este patrón lo perdería al desmontar; en este proyecto no es problema porque todo el estado vive en el padre (formulario controlado), no en cada paso.

## Hooks (`src/hooks/`)

### `useLocalStorage`

function useLocalStorage(key, initialValue) {

  const \[value, setValue\] \= useState(() \=\> {

    const saved \= localStorage.getItem(key);

    return saved \!== null ? JSON.parse(saved) : initialValue;

  });

  const setStoredValue \= (newValue) \=\> {

    setValue(newValue);

    localStorage.setItem(key, JSON.stringify(newValue));

  };

  const removeValue \= () \=\> {

    setValue(initialValue);

    localStorage.removeItem(key);

  };

  return \[value, setStoredValue, removeValue\];

}

Patrón estándar de "estado sincronizado con almacenamiento persistente", con la misma forma de API que `useState` (retorna `[value, setValue]`) más una tercera función para limpiar. Este hook es exclusivo de web (`localStorage` del navegador); su equivalente conceptual en React Native sería un hook sobre `expo-sqlite` o `AsyncStorage`, pero **no** una traducción 1:1 — ver la discusión de modelo de datos en \[\[Decision\_Tecnica\_Scouting\]\] sección 6\.

### `useUserProfile`

Hook compuesto sobre `useLocalStorage`, para guardar nombre y posición (`"Red 1"`, `"Blue 2"`) del scouter actual:

function useUserProfile() {

  const \[profile, setProfile, removeProfile\] \= useLocalStorage("user-profile", initialProfile);

  const updateProfile \= (field, value) \=\> setProfile({ ...profile, \[field\]: value });

  return { profile, updateProfile, removeProfile };

}

Buen ejemplo del patrón "hook que envuelve otro hook" para exponer una API más específica del dominio (`updateProfile(field, value)`) en vez de forzar al consumidor a reconstruir el objeto completo cada vez.

## `Logger` (`src/utils/logger.jsx`)

Idéntico al de \[\[01 \- App-2026-Frontend (Vanilla JS)\#utils/logger.js\]\], salvo que la flag `DEBUG` se lee de Vite en vez de un objeto config propio:

const DEBUG \= import.meta.env.VITE\_DEBUG \=== 'true';

Esto confirma que `Logger` es un estándar transversal del equipo — ver \[\[00 \- Patrones y Estandares del Equipo\#2.1 El patrón Logger\]\].  
