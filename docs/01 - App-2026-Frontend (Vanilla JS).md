---

## tags: \[frc, proyecto, vanilla-js, scouting, produccion\] created: 2026-06-24

# App-2026-Frontend (Vanilla JS)

\[\!info\] Resumen App de scouting para la temporada 2026 (REBUILT), construida en HTML \+ JavaScript vanilla (sin framework, sin build step), con Bootstrap para estilos y Supabase como backend. Es el proyecto **en producción** actualmente. Ver el documento raíz: \[\[00 \- Patrones y Estandares del Equipo\]\].

## Stack técnico

| Pieza | Tecnología |
| :---- | :---- |
| Markup | HTML estático (`match.html`, `pits.html`) |
| Lógica | JavaScript vanilla, ES modules (`import`/`export`), sin bundler |
| Estilos | CSS plano \+ Bootstrap (clases utilitarias) |
| Backend | Supabase (Postgres), vía `@supabase/supabase-js` cargado desde CDN (`esm.sh`/`jsdelivr`) |
| API externa | The Blue Alliance (TBA) — datos de eventos/equipos |
| Persistencia local | `localStorage` del navegador |
| Deploy | Netlify |

No hay `package.json` con dependencias instaladas vía npm — todo se importa directo desde CDN dentro de los `.js`. Esto es deliberado: cero paso de build, cualquier miembro puede abrir el HTML y entender el flujo sin instalar nada.

## Estructura de carpetas

App-2026-Frontend-main/

├── index.html

├── match.html

├── pits.html

├── assets/

├── css/

│   ├── matchStyles.css

│   └── pitsStyles.css

└── js/

    ├── configs.js              ← config centralizada (ver abajo)

    ├── managerMatch.js          ← controlador de la pantalla de match

    ├── managerPits.js           ← controlador de la pantalla de pits

    ├── components/

    │   ├── counter.js           ← contador con botones \+/-

    │   ├── fieldmap.js          ← mapa de trayectoria del robot en campo

    │   └── tba.js                ← cliente de la API de The Blue Alliance

    ├── service/

    │   └── database.js          ← wrapper de Supabase (CRUD)

    └── utils/

        ├── ImagePreview.js

        └── logger.js             ← ver \[\[00 \- Patrones y Estandares del Equipo\#2.1 El patrón Logger\]\]

## Patrón arquitectónico: MVC manual

Este proyecto separa responsabilidades sin un framework, usando un patrón MVC manual:

- **Model:** `service/database.js` — toda la comunicación con Supabase  
- **View:** los archivos `.html` \+ `.css`  
- **Controller:** `managerMatch.js` / `managerPits.js` — escuchan eventos del DOM, orquestan `components/` y `service/`

## Config centralizada

`js/configs.js` reúne todo lo que cambiaría entre entornos o temporadas, evitando que esos valores queden hardcodeados dentro de cada componente:

export const CONFIG \= {

    debug: false,

    supabase: {

        url: 'https://ljkakktrcmeojstdvllj.supabase.co',

        key: 'sb\_publishable\_...'

    },

    tba: {

        baseUrl: 'https://www.thebluealliance.com/api/v3',

        headers: { "X-TBA-Auth-Key": "...", 'Accept': 'application/json' }

    },

    event: {

        key\_test: '2025arc',

        key\_prod: '2026new'

    }

};

\[\!tip\] Por qué importa Cambiar de evento de prueba a evento real de competencia es editar **una línea** en este archivo, no buscar el string repetido en 5 archivos distintos. Mismo principio que después se formaliza como "núcleo fijo \+ schema de temporada" en el proyecto de React Native — ver \[\[Decision\_Tecnica\_Scouting\]\] sección 5\.

## `service/database.js` — wrapper de Supabase

Clase que envuelve las operaciones CRUD más comunes de Supabase, registrando cada operación con el `Logger`:

export default class Database {

    constructor(table) {

        this.table \= table;

        this.supabase \= createClient(CONFIG.supabase.url, CONFIG.supabase.key);

        this.logger \= new Logger(\`Database:${table} | ${window.location.pathname}\`);

    }

    async insert(values) { /\* ... \*/ }

    async update(values, column, value) { /\* ... \*/ }

    async upsert(values) { /\* ... \*/ }

    async delete(column, value) { /\* ... \*/ }

}

Cada método retorna siempre `{ data, error }` (el mismo contrato que expone Supabase directamente), y registra éxito/fallo vía `Logger` antes de retornar — así cualquier fallo de red queda en consola sin necesidad de try/catch repetido en cada llamada.

**Uso típico** (visto en `managerMatch.js`):

const db \= new Database('match\_mundial');

## `components/counter.js` — el contador de ciclos

Clase que renderiza un contador \+/- directamente en un elemento del DOM existente (no usa ningún framework de UI):

const teleOpCounter \= new Counter('contador\_teleop', 'Ciclos Teleop');

const autoCounter \= new Counter('contador\_autonomo', 'Ciclos Autonomo');

Internamente: el constructor busca el elemento por `id`, inyecta el HTML del contador dentro (`innerHTML`), y conecta los listeners de los botones a `this.increment()` / `this.decrement()`. Expone `getCount()` para leer el valor en el momento de guardar el match.

\[\!note\] Relación con otros proyectos Esta misma idea (contador con `title`, incremento/decremento/reset) se rediseñó como componente controlado de React en \[\[02 \- App-FRC-2.0 (React \+ Vite)\#Counter\]\], y después se portó a React Native con `cva`/NativeWind en \[\[03 \- App-mobile-2027 (React Native \+ Expo)\#Counter\]\]. Comparar las tres versiones es un buen ejercicio para entender cómo el mismo concepto se adapta a paradigmas distintos (DOM manual → componente controlado web → componente controlado nativo).

## Flujo de formulario tipo wizard (`managerMatch.js`)

El formulario de un match se divide en pasos (`.paso` en el HTML), navegados con botones Siguiente/Anterior, mostrando una barra de progreso:

function irA(nuevo) {

    pasos\[actual\].classList.remove('activo');

    actual \= nuevo;

    pasos\[actual\].classList.add('activo');

    indicador.textContent \= \`${actual \+ 1} / ${TOTAL}\`;

    barra.style.width \= \`${((actual \+ 1\) / TOTAL) \* 100}%\`;

    btnAnt.disabled \= (actual \=== 0);

    btnSig.style.display \= (actual \=== TOTAL \- 1\) ? 'none' : 'inline-block';

}

Importante: los pasos no se quitan del DOM, solo se les agrega/quita la clase `activo` (probablemente controlada vía `display: none` en CSS) — esto preserva el estado de los inputs de pasos anteriores sin necesidad de un store de estado externo, porque siguen siendo accesibles por su `id` aunque estén ocultos.

## Sincronización offline → online

El badge de "pendientes por sincronizar" lee directamente de `localStorage`:

function actualizarBadge() {

    const registros \= JSON.parse(localStorage.getItem('matchData4400')) || \[\];

    badge.textContent \= registros.length;

    badge.classList.toggle('bg-danger', registros.length \> 0);

}

Esto es la versión más simple del patrón de "guardar local primero, sincronizar después" — sin SQLite, sin cola de reintentos automática. Es la limitación principal que llevó a elegir SQLite en el proyecto de React Native (ver \[\[Decision\_Tecnica\_Scouting\]\] sección 6.3).

## Limitaciones conocidas de este proyecto

- `localStorage` no es una base de datos relacional: no hay queries, solo lectura/escritura de un blob JSON completo.  
- Sin build step, no hay tree-shaking, minificación, ni type-checking — el código se ejecuta tal cual se escribe.  
- El soporte offline depende enteramente de que el navegador no limpie `localStorage` (puede pasar en iOS Safari bajo presión de memoria).

