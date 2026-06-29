---

## tags: \[frc, arquitectura, estandares, cerbotics4400\] created: 2026-06-24

# Patrones y estándares del equipo — Cerbotics 4400

\[\!info\] Propósito de este documento Este es el documento **raíz**. Resume las decisiones y patrones que se repiten entre los tres proyectos de software del equipo, para que cualquier miembro nuevo (o Claude, en una conversación futura) entienda el estilo de trabajo sin tener que leer cada repo desde cero.

## Proyectos del ecosistema

| Proyecto | Stack | Estado | Nota |
| :---- | :---- | :---- | :---- |
| \[\[01 \- App-2026-Frontend (Vanilla JS)\]\] | HTML \+ JS vanilla \+ Bootstrap \+ Supabase | En producción (temporada 2026\) | Scouting web, donde se origina el patrón `Logger` y MVC manual |
| \[\[02 \- App-FRC-2.0 (React \+ Vite)\]\] | React 19 \+ Vite \+ Bootstrap \+ React Router | Prototipo/transición — **descartado para producto final** | Primer intento de migrar a React; sirvió para validar componentes |
| \[\[03 \- App-mobile-2027 (React Native \+ Expo)\]\] | Expo SDK 56 \+ React Native 0.85 \+ NativeWind \+ AniUI | En construcción — dirección oficial actual | Elegido tras \[\[Decision\_Tecnica\_Scouting |

La numeración 01/02/03 sigue el **orden cronológico real** de desarrollo, no el orden de prioridad actual. El proyecto activo y de mayor prioridad es **03 (React Native)**.

---

## 1\. Por qué existen tres proyectos (contexto histórico)

1. **App-2026-Frontend** (vanilla JS) nació como la solución pragmática para la temporada en curso: sin build step, sin frameworks, desplegada directo en Netlify. Estableció patrones que después se replicaron (el `Logger`, la config centralizada, MVC manual).  
2. **App-FRC-2.0** (React \+ Vite) fue un experimento de modernización, migrando la misma lógica de scouting a componentes de React con Bootstrap. Quedó descartado como destino final porque PWA/Vite tiene soporte offline poco confiable en iOS — ver razón completa en el documento de decisión técnica enlazado arriba.  
3. **App-mobile-2027** (Expo/React Native) es la dirección **oficial** elegida tras evaluar 8 tecnologías distintas. Resuelve el requisito no negociable de offline-first real en ambas plataformas móviles.

\[\!warning\] Regla de oro para el desarrollo activo Toda funcionalidad nueva de scouting se construye en **App-mobile-2027**. Los otros dos proyectos se consultan únicamente como referencia de lógica de negocio (qué validaciones, qué flujo de datos, qué estructura de match), nunca como código a copiar literalmente — la sintaxis de UI no es compatible entre web y React Native.

---

## 2\. Patrones transversales (se repiten en los 3 proyectos)

### 2.1 El patrón `Logger`

Idéntico en `App-2026-Frontend` y `App-FRC-2.0` (clase con context fijo en el constructor, métodos `info/warn/error`, silenciado por una flag `DEBUG` salvo `error` que siempre se imprime):

export default class Logger {

  constructor(context) {

    this.context \= context;

  }

  info(msg, data \= null) {

    if (\!DEBUG) return;

    console.info(\`\[INFO\] \[${this.context}\] ${msg}\`, data ?? '');

  }

  warn(msg, data \= null) {

    if (\!DEBUG) return;

    console.warn(\`\[WARN\] \[${this.context}\] ${msg}\`, data ?? '');

  }

  error(msg, data \= null) {

    console.error(\`\[ERROR\] \[${this.context}\] ${msg}\`, data ?? '');

  }

}

**Regla:** cada módulo/componente que lo usa se instancia con un `context` legible (ej. `` `Counter | ${period}` `` o `` `Database:${table} | ${window.location.pathname}` ``), de forma que los logs en consola son rastreables a su origen exacto sin necesidad de stack trace.

**Pendiente de migrar:** este patrón aún no existe en `App-mobile-2027`. Al portarlo, la flag `DEBUG` deja de poder usar `import.meta.env` (es sintaxis de Vite) y debe resolverse vía `__DEV__` (global que expone React Native) o una constante en un archivo de config propio.

### 2.2 Componentes controlados, nunca con estado interno propio

En los tres proyectos, todo input sigue el mismo contrato:

- Recibe `value` desde el padre  
- Notifica cambios hacia arriba (`onChange` en web, `onChangeText` en RN)  
- Nunca mantiene su propio `useState` para el valor mostrado

Esto es deliberado: permite que un formulario padre sea la única fuente de verdad, indispensable para el modelo de "guardar todo el match en un solo objeto" que después se persiste.

### 2.3 Config centralizada, nunca hardcodeada en el componente

`App-2026-Frontend` lo resuelve con un archivo `configs.js` (ver \[\[01 \- App-2026-Frontend (Vanilla JS)\#Config centralizada\]\]). El mismo principio aplica al diseño del futuro `season_2026.json` en RN: separar **qué cambia cada temporada** de **el código que nunca cambia**. Ver la sección 5 del \[\[Decision\_Tecnica\_Scouting|documento de decisión técnica\]\] para el razonamiento completo de esta arquitectura (núcleo fijo \+ schema de temporada \+ app genérica).

### 2.4 `prop-types` en todos los componentes JS (no TypeScript)

Ninguno de los tres proyectos usa TypeScript. La validación de props se hace con la librería `prop-types` de forma consistente:

Component.propTypes \= {

  value: PropTypes.string.isRequired,

  onChange: PropTypes.func.isRequired,

  error: PropTypes.string, // opcional, default ""

};

### 2.5 Patrón de "estado derivado" para variantes visuales

Visto primero en `App-mobile-2027` (`Input`, `Button`) usando `class-variance-authority` (`cva`): en vez de múltiples booleanos sueltos (`isError`, `isDisabled`), se calcula **una sola variable de estado** que decide la variante:

const state \= \!editable ? "disabled" : error ? "error" : "default";

Este patrón debe preferirse sobre condicionales sueltos de clases al construir nuevos componentes.

---

## 3\. Decisiones de arquitectura activas (no tocar sin discutirlo en equipo)

| Decisión | Por qué | Dónde se define |
| :---- | :---- | :---- |
| React Native \+ Expo como destino final | Offline-first real, mismo código Android/iOS | \[\[Decision\_Tecnica\_Scouting\]\] |
| NativeWind (Tailwind) en vez de StyleSheet puro | Sintaxis de utilidades familiar viniendo de Bootstrap, mejor DX que objetos `StyleSheet.create` | \[\[03 \- App-mobile-2027 (React Native \+ Expo)\]\] |
| AniUI como librería de componentes base | Equivalente a "shadcn para RN" — copia código fuente al proyecto en vez de empaquetar una librería opaca | \[\[03 \- App-mobile-2027 (React Native \+ Expo)\]\] |
| Modelo de datos: núcleo fijo \+ columna JSON/JSONB | Evita migrar el esquema de base de datos cada Kickoff | \[\[Decision\_Tecnica\_Scouting\]\] sección 6 |
| Supabase como backend | Ya en uso en `App-2026-Frontend`; Postgres \+ JSONB nativo | \[\[01 \- App-2026-Frontend (Vanilla JS)\]\] |

---

## 4\. Cómo usar este set de documentos en una conversación nueva con Claude

Si vas a pedir ayuda en un chat nuevo sin el historial de estos proyectos, pega (en este orden de prioridad si hay límite de espacio):

1. Este documento (00) — da el contexto general y las reglas no negociables  
2. El documento del proyecto específico en el que estás trabajando (01, 02 o 03\)  
3. Si la pregunta es sobre arquitectura de datos o por qué se eligió algo, el \[\[Decision\_Tecnica\_Scouting|documento de decisión técnica original\]\]

Esto reemplaza tener que re-explicar contexto desde cero cada vez.  
