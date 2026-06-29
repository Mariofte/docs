# App de Scouting del Equipo

### Documento de decisión técnica y estandarización de proceso

Versión 1.0 — Junio 2026

---

## Tabla de contenido

1. Dominio y requerimientos  
2. Evaluación de tecnologías  
3. Opción final: React Native  
4. Llevar seguimiento de la app  
5. Estandarización mediante campos dinámicos  
6. Modelo de datos: JSON sobre PostgreSQL  
7. Resumen de la decisión

---

## 1\. Dominio y requerimientos

### 1.1 Propósito

La recolección de datos para su análisis en competencia, además de que esta app persista como un estándar de procesos de desarrollo dentro del equipo. Esto significa que la app no debe depender de una sola persona ni reescribirse cada temporada, sino convertirse en una herramienta heredable y mantenible a largo plazo.

### 1.2 Usuarios

| Rol | Descripción |
| :---- | :---- |
| Scouter | Recolector de datos durante los matches en competencia. |
| Mentores | Supervisión general del equipo y del proceso de scouting. |
| Drivers | Estrategas del equipo; consumen los datos analizados para tomar decisiones de alianza y estrategia de match. |

### 1.3 Restricciones

- **Internet:** la app debe operar sin conexión durante el evento (offline-first), dado que la conectividad en gradas no está garantizada.  
- **Capacidad de los scouters:** la app debe ser comprensible para scouters sin experiencia técnica ni conocimiento profundo del reto del año.  
- **Organización de scouters sin mentores:** los scouters deben poder coordinarse y operar de forma autónoma, sin depender de supervisión constante de un mentor.

---

## 2\. Evaluación de tecnologías

Se evaluaron ocho enfoques distintos para la construcción de la app, considerando el conocimiento existente en el equipo, la necesidad de funcionamiento offline, el soporte multiplataforma (Android/iOS) y la facilidad de que la app sea heredable por futuros miembros sin experiencia previa.

### 2.1 Opciones consideradas

**1\. Flutter** — *Mike es el único que lo sabe.*

- Ventaja: un solo código para Android e iOS; excelente soporte offline (SQLite, Hive, Drift); rendimiento nativo.  
- Desventaja: riesgo crítico de dependencia de una sola persona; Dart no es conocido por el resto del equipo, lo que dificulta la herencia del proyecto.

**2\. React \+ Vite** — *Mario apenas está aprendiendo.*

- Ventaja: JavaScript/React tiene amplios recursos de aprendizaje y comunidad.  
- Desventaja: es una web app; lograr offline-first real requiere PWA (Service Workers \+ IndexedDB), con limitaciones históricas conocidas en iPhone.

**3\. HTML \+ JS \+ CSS vanilla** — *Sencillo de usar, pero bastante largo de escribir.*

- Ventaja: cero dependencias externas; cualquier miembro con conocimientos básicos puede leerlo y mantenerlo a largo plazo.  
- Desventaja: el manejo de estado, ruteo y sincronización offline se construye manualmente, lo que aumenta el tiempo de desarrollo y el riesgo de errores.

**4\. Streamlit** — *Mario es el único experimentado.*

- Ventaja: prototipado muy rápido, ideal para dashboards de análisis de datos.  
- Desventaja: no está diseñado para apps móviles instalables ni para funcionamiento offline; no cumple la restricción más crítica del proyecto. Se descarta para la captura de datos, aunque puede ser útil para el análisis posterior.

**5\. React Native** — *Buena base desde React; requiere adopción del equipo.*

- Ventaja: un solo código para Android e iOS; ecosistema maduro para offline (SQLite, WatermelonDB, Realm); JavaScript es accesible para nuevos miembros.  
- Desventaja: la compilación para iOS requiere herramientas de Apple (Xcode/macOS), lo cual se resuelve mediante compilación en la nube (ver sección 3).

**6\. NativePHP**

- Ventaja: reutiliza conocimiento de Laravel/PHP si existiera en el equipo.  
- Desventaja: tecnología muy nueva e inmadura, con comunidad y documentación limitadas; alto riesgo para un proyecto que debe persistir como estándar.

**7\. .NET MAUI**

- Ventaja: un solo código para Android/iOS/Windows; soporte offline sólido vía SQLite y Entity Framework Core.  
- Desventaja: nadie en el equipo lo conoce; ecosistema de paquetes más reducido para necesidades específicas de scouting.

**8\. Kotlin Multiplatform**

- Ventaja: lógica de negocio compartida entre plataformas; UI nativa real con Compose Multiplatform.  
- Desventaja: curva de aprendizaje alta, en especial la parte de iOS; comunidad y documentación más reducidas que Flutter o React Native; sin precedente en el equipo.

### 2.2 Resumen comparativo frente a las restricciones clave

| Opción | Offline real | Android \+ iOS | Mantenible por novatos |
| :---- | :---- | :---- | :---- |
| Flutter | Muy bueno | Sí | Solo si alguien aprende Dart |
| React \+ Vite (PWA) | Limitado en iOS | Limitado en iOS | JS es accesible |
| HTML/JS/CSS vanilla | Manual y tedioso | Limitado (PWA) | Sin dependencias raras |
| Streamlit | No aplica | No | — |
| React Native | Bueno | Sí | JS es accesible |
| NativePHP | Inmaduro | Inmaduro | Poca comunidad |
| .NET MAUI | Bueno | Sí | Nadie lo conoce aún |
| Kotlin Multiplatform | Bueno | Sí | Curva alta, sin precedente |

---

## 3\. Opción final: React Native

Se selecciona **React Native** como tecnología base para el desarrollo de la app, por ofrecer el mejor balance entre las restricciones del proyecto: funcionamiento offline-first, soporte simultáneo para Android e iPhone, y una curva de aprendizaje accesible para que el proyecto sea heredable por futuros miembros del equipo sin experiencia previa.

### 3.1 Resolución del requisito de compilación para iOS

Una de las objeciones iniciales a React Native era la necesidad de una computadora Mac para compilar y firmar la app de iOS, ya que Xcode solo corre en macOS. Esta restricción se resuelve usando **Expo** junto con **EAS Build**, un servicio de compilación en la nube.

- El flujo de trabajo se realiza desde cualquier computadora (Windows/Linux/Mac) escribiendo código en JavaScript/TypeScript.  
- El comando de build se ejecuta localmente, pero la compilación real ocurre en los servidores de Expo, que sí cuentan con macOS.  
- El resultado (archivo instalable) se distribuye directamente a los scouters mediante un enlace, sin necesidad de pasar por revisión de App Store, ya que el uso es interno y cerrado al equipo.  
- El plan gratuito de Expo incluye 30 builds mensuales (hasta 15 de iOS), suficiente para la cadencia de actualización de un equipo escolar. Si el proyecto crece en complejidad de dependencias nativas y se excede el límite de tiempo de compilación del plan gratuito (45 minutos), existe la opción de actualizar al plan Starter (19 USD/mes) para builds de hasta 2 horas.

### 3.2 Alcance real de Swift/Kotlin en el proyecto

Usando Expo, el equipo no necesita escribir código nativo en Swift o Kotlin para el desarrollo diario. El contacto con configuraciones específicas de plataforma se limita a archivos de configuración (nombre de paquete, permisos, ícono, splash screen), no a programación nativa. Solo se requeriría código nativo si en el futuro se necesitara una librería muy específica sin soporte en Expo, escenario poco probable para una app de formularios y base de datos local.

---

## 4\. Llevar seguimiento de la app

Para que la app cumpla su propósito de persistir como estándar de proceso, el desarrollo y mantenimiento del proyecto debe documentarse y seguirse de forma consistente, evitando que el conocimiento dependa de una sola persona. Esto incluye control de versiones del código, documentación del esquema de datos de cada temporada, y un proceso claro de traspaso de conocimiento entre generaciones de estudiantes del equipo.

---

## 5\. Estandarización mediante campos dinámicos

El reto principal identificado para que la app persista como estándar es que el reto de competencia (game) cambia cada temporada, lo cual tradicionalmente obligaría a rediseñar la base de datos y el formulario de captura cada año. La solución adoptada separa lo que nunca cambia de lo que cambia cada temporada, de modo que el código de la app permanece estable y solo se actualiza un archivo de configuración.

### 5.1 Capas del modelo

| Capa                | Contenido                                                       | Frecuencia de cambio |
| :------------------ | :-------------------------------------------------------------- | :------------------- |
| Núcleo fijo         | Match, equipo, alianza, scouter, evento, timestamp              | Nunca cambia         |
| Schema de temporada | Lista de campos del juego del año: tipo, etiqueta, opciones     | Cambia cada Kickoff  |
| App genérica        | Lee el schema y genera el formulario de captura automáticamente | Nunca cambia         |
|                     |                                                                 |                      |

### 5.2 Cómo opera en la práctica

- El archivo de configuración de la temporada (por ejemplo, `season_2027.json`) define los campos del juego del año en formato de lista: identificador, etiqueta visible, tipo de dato y opciones si aplica.  
- La app lee este archivo y genera el formulario de captura dinámicamente, sin necesidad de tocar el código fuente de la aplicación.  
- Cuando el reto cambia de temporada, el equipo solo edita este archivo de configuración, tarea que no requiere conocimientos de programación avanzados y puede completarse en horas, no semanas.  
- Si se usa Expo, incluso es posible distribuir el archivo de configuración actualizado a los dispositivos de los scouters sin generar una nueva compilación de la app.

---

## 6\. Modelo de datos: JSON sobre PostgreSQL

Para almacenar los datos cambiantes de cada temporada sin necesidad de migrar el esquema de la base de datos año con año, se utiliza una columna de tipo JSON/JSONB junto a las columnas fijas del núcleo. Esta decisión evita dos alternativas menos prácticas para este caso de uso: el modelo Entity-Attribute-Value (EAV), que complica las consultas de exportación y análisis al requerir pivoteo de filas a columnas, y las migraciones de esquema tradicionales (`ALTER TABLE` cada temporada), que obligarían a modificar la base de datos cada Kickoff.

### 6.1 Definición de la tabla

CREATE TABLE matches (

  id INTEGER PRIMARY KEY,

  team TEXT,

  alliance TEXT,

  event TEXT,

  scouter\_id TEXT,

  timestamp TIMESTAMP,

  game\_data JSONB    \-- aquí vive todo lo que cambia cada año

);

### 6.2 Por qué esta estructura

- Una fila representa un match completo, lo cual es natural para exportar y analizar datos en herramientas como hojas de cálculo.  
- La columna `game_data` almacena únicamente los campos definidos por el schema de temporada vigente (sección 5), por lo que su contenido cambia de año a año sin alterar la estructura de la tabla.  
- PostgreSQL permite consultar directamente dentro del campo JSONB (por ejemplo, extrayendo un campo específico del juego) sin necesidad de extraerlo primero a columnas separadas.  
- SQLite, usado en el dispositivo del scouter para el almacenamiento local offline, soporta JSON de forma nativa, por lo que el mismo modelo de datos aplica tanto en local como en la base de datos central.

### 6.3 Flujo general de los datos

- **Captura local:** el scouter llena el formulario generado dinámicamente; las respuestas se guardan en SQLite local en el campo JSON, incluso sin conexión a internet.  
- **Sincronización:** cuando el dispositivo recupera conexión, los registros pendientes se envían y se almacenan en la base de datos central en PostgreSQL, manteniendo la misma estructura de columnas fijas más JSONB.  
- **Análisis:** los Drivers y mentores consultan la base de datos central para obtener métricas por equipo, evento o campo específico del juego, sirviendo como base para la estrategia de alianzas y de match.

---

## 7\. Resumen de la decisión

| Aspecto | Decisión |
| :---- | :---- |
| Framework | React Native con Expo |
| Compilación iOS | EAS Build en la nube (sin necesidad de Mac propia) |
| Distribución | Interna, vía enlace directo a los scouters (sin App Store) |
| Modelo de datos | Núcleo fijo \+ columna JSON/JSONB para datos variables por temporada |
| Base de datos local | SQLite con soporte JSON nativo (modo offline) |
| Base de datos central | PostgreSQL con columna JSONB |
| Estandarización del reto anual | Archivo de configuración de schema editable, sin tocar código |

