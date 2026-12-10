<h1 align="center">Cocina Capital</h1>
<p align="center"><b>Descuentos en horario valle para la gastronomía del Gran Valparaíso</b></p>
<p align="center"><i>Aplicación Android nativa hecha en Kotlin</i></p>

---

## 1. Título del caso

**Cocina Capital es una aplicación móvil que conecta a comensales con restaurantes y cafés de la Región de Valparaíso mediante cupones de descuento en horarios de baja demanda (horario valle).**

- **Asignatura:** Desarollo en Aplicaciones Moviles
- **Institución:** Duoc UC Viña del Mar
- **Docente:** Nancy Bernal Sanchez
- **Fecha:** 2026-12-10

---

## 2. Integrantes del equipo

- Julián Oliva Bastidas
- Tomás Ossandón Geve
- Sebastian Santis Abarca

---

## 3. Explicación del caso planteado

### 3.1 Contexto
Los restaurantes y cafés de la región (Viña del Mar, Valparaíso, Concón y Quilpué) tienen horas de baja demanda, *(por ejemplo, entre las 16:00 y las 18:30)*, en las que sus mesas, su personal y sus insumos quedan subutilizados. Al mismo tiempo, los comensales buscan buenas ofertas, pero no cuentan con una forma sencilla de descubrir descuentos cercanos, vigentes y acordes a sus gustos.

### 3.2 Problema
| Actor | Problema que enfrenta |
|-------|-----------------------|
| **Locales gastronómicos** | Capacidad ociosa en horario valle; no tienen una herramienta simple para promocionar descuentos con cupos controlados. |
| **Comensales** | Dificultad para encontrar ofertas relevantes y no enterarse a tiempo de que un beneficio está por vencer. |
| **Referentes de local** | No existe un canal para administrar la presencia de su local (platos, descuentos, datos) desde el celular. |

### 3.3 Objetivo
Desarrollar una aplicación móvil que permita rentabilizar las horas valle de los locales mediante descuentos controlados por cupos, entregando a los usuarios ofertas personalizadas, geolocalizadas y con recordatorios antes del vencimiento.

### 3.4 Alcance
- **Piloto:** 4 comunas del Gran Valparaíso (Viña del Mar, Valparaíso, Concón y Quilpué). La arquitectura permite agregar más comunas desde los catálogos.
- **3 roles:** Usuario (consumidor), Local y Referente.
- **Modelo de negocio planteado:** suscripción mensual para locales o comisión por cupón efectivamente canjeado.
-  Proyecto académico (prototipo funcional).

---

## 4. Solución propuesta

CocinaCapital es una aplicación Android nativa con tres perfiles de uso, conectada a un backend REST y con respaldo local para seguir funcionando ante cortes de conexión.

### 4.1 Propuesta de valor

| Usuario | Local | Referente |
|-----------|---------|-------------|
| Explora locales por comuna, categoría, promoción activa y horario valle | Publica platos con fotos y crea descuentos con cupos | Administra uno o más locales asociados |
| Recibe recomendaciones según sus sabores preferidos | Ve métricas en un dashboard (ventas, clientes, cupos, flujo diario) | Ve un resumen de sus locales y entra al modo Local |
| Guarda cupones (disponibles, usados y vencidos) y recibe recordatorios | Edita datos y foto de su local | Puede alternar entre modo Referente, Local y Usuario |

### 4.2 Funcionalidades principales
- **Registro multipaso** según tipo de cuenta, con validaciones (nombre, correo, contraseña mínima de 6 caracteres, comuna y aceptación de términos).
- **Login seguro:** contraseñas con hash SHA-256 + sal aleatoria de 16 bytes y comparación en tiempo constante (`MessageDigest.isEqual`).
- **Descubrimiento:** pantalla Explorar y Búsqueda con filtros.
- **Cupones** con estados *disponible / usado / vencido* y generación de código QR.
- **Recordatorios** con WorkManager: 1 día antes del vencimiento, máximo 2 avisos por semana y nunca sobre cupones ya canjeados.
- **Geolocalización nativa** (GPS/red, sin Google Play Services) con modos REAL, SIMULADA y NINGUNA.
- **Fotos** de perfil, local y platos desde cámara o galería.
- **Funcionamiento híbrido:** API REST + persistencia local (Room y DataStore).

### 4.3 Tecnologias

| Tecnología | Uso |
|------------|-----|
| **Kotlin** | Lenguaje principal |
| **Jetpack Compose + Material 3** | Interfaz declarativa, modularizada por rol |
| **Navigation Compose** | Grafo de navegación con animaciones |
| **Retrofit + OkHttp + Gson** | Consumo de la API REST (DTOs y Mappers) |
| **Room (KSP)** | Base de datos local SQLite |
| **DataStore Preferences** | Sesión activa y preferencias rápidas |
| **WorkManager** | Recordatorios persistentes |
| **LocationManager nativo** | Ubicación sin dependencias de Google |
| **Coil** | Carga asíncrona de imágenes |
| **ZXing** | Generación de códigos QR |

**Parámetros:** `minSdk 24` · `targetSdk 36` · paquete `com.cocinacapital.cocinacapital`

---

## 5. Diagramas

### 5.1 Arquitectura general

<img src="images/5.1.png">

### 5.2 Modelo de datos

<img src="images/5.2.png">

### 5.3 Autenticación (secuencia)

<img src="images/5.3.png">

### 5.4 Recordatorio de cupones

```mermaid
flowchart LR
    A["Usuario obtiene cupón"] --> B["Recordatorios.kt programa WorkManager"]
    B --> C{"¿Falta 1 día para vencer?"}
    C -- No --> B
    C -- Sí --> D{"¿Cupón ya canjeado?"}
    D -- Sí --> X["No notifica"]
    D -- No --> E{"¿Ya recibió 2 avisos esta semana?"}
    E -- Sí --> X
    E -- No --> F["Envía notificación"]
```

---

## 6. Flujos de navegación

### 6.1 Flujo global de la aplicación

<img src="images/6.1.png">

### 6.2 Flujo de registro multipaso

```mermaid
flowchart TD
    T["Tipo de cuenta"] -->|Soy usuario / referente| ER["¿Eres referente de un local?"]
    T -->|Registrar mi local| FL["Datos del local"]
    ER -->|No| FORM["Datos personales"]
    ER -->|Sí| RL["Selecciona tu local"]
    RL -->|Local existente| FORM
    RL -->|Local nuevo| FL
    FL --> UL["Ubicación del local"]
    UL -->|rol = REFERENTE| FORM
    FORM --> SAB["Preferencias de sabores y notificaciones"]
    SAB -->|Consumidor| USR(["Modo Usuario"])
    SAB -->|Referente| REF(["Modo Referente"])
```

### 6.3 Navegación del modo Usuario

<img src="images/6.3.png">

### 6.4 Navegación del modo Local y Referente

```mermaid
flowchart LR
    subgraph BL["Barra inferior: Local"]
        D["Dashboard"] --- PL["Platos"] --- DS["Descuentos"] --- ML["Mi Local"]
    end
    PL --> EPL["Editar plato + fotos"]
    DS --> ND["Nuevo descuento"]
    ML --> EL["Editar local"]

    subgraph BR["Barra inferior: Referente"]
        RS["Resumen"] --- RL["Mis Locales"] --- RP["Perfil"]
    end
    RL -->|Entrar a un local| D
```

---

## 7. Capturas de pantalla

### 7.1 Acceso y registro
| | | |
|:--:|:--:|:--:|
| <img src="images/bienvenida.webp" width="200"><br><sub>**Bienvenida**</sub> | <img src="images/login.webp" width="200"><br><sub>**Login**</sub> | <img src="images/registro-tipo-cuenta.webp" width="200"><br><sub>**Tipo de cuenta**</sub> |
| <img src="images/registro-local-referente.webp" width="200"><br><sub>**Vincular local (referente)**</sub> | <img src="images/registro-formulario.webp" width="200"><br><sub>**Datos personales**</sub> | <img src="images/registro-sabores.webp" width="200"><br><sub>**Preferencias de sabores**</sub> |
| <img src="images/registro-local-datos.webp" width="200"><br><sub>**Datos del local**</sub>  | <img src="images/registro-local-ubicacion.webp" width="200"><br><sub>**Ubicación del local**</sub> |  |

**Descripción:** El usuario inicia sesión o se registra eligiendo su rol (*Regular* o *Local*). Luego completa sus datos personales validados (incluyendo RUT y contraseña), indica si es referente y selecciona sus preferencias de sabor y notificaciones.

### 7.2 Modo Usuario
| | | |
|:--:|:--:|:--:|
| <img src="images/usuario-inicio.webp" width="200"><br><sub>**Inicio**</sub> | <img src="images/usuario-explorar.webp" width="200"><br><sub>**Explorar**</sub> | <img src="images/usuario-busqueda.webp" width="200"><br><sub>**Búsqueda y filtros**</sub> |
| <img src="images/usuario-cupones.webp" width="200"><br><sub>**Cupones**</sub> | <img src="images/usuario-perfil.webp" width="200"><br><sub>**Perfil (1/2)**</sub> | <img src="images/usuario-perfil-2.webp" width="200"><br><sub>**Perfil (2/2)**</sub> |
| <img src="images/usuario-editar-perfil.webp" width="200"><br><sub>**Editar perfil**</sub> |

**Descripción:** Permite descubrir locales recomendados según preferencias, explorar cartas aplicando filtros por cocina, calificación u horario valle, canjear cupones disponibles mediante código QR y gestionar datos personales y alertas desde el perfil.

### 7.3 Modo Local
| | | |
|:--:|:--:|:--:|
| <img src="images/local-dashboard.webp" width="200"><br><sub>**Dashboard**</sub> | <img src="images/local-platos.webp" width="200"><br><sub>**Platos**</sub> | <img src="images/local-editar-plato.webp" width="200"><br><sub>**Editar plato**</sub> |
| <img src="images/local-descuentos.webp" width="200"><br><sub>**Descuentos**</sub> | <img src="images/local-nuevo-descuento.webp" width="200"><br><sub>**Nuevo descuento**</sub> | <img src="images/local-mi-local.webp" width="200"><br><sub>**Mi Local**</sub> |

**Descripción:** Centraliza las métricas del comercio en un dashboard, permite administrar el catálogo de platos con precios, stock y hasta 5 fotos por producto, crear promociones en horario valle asignando cupones por RUT y consultar la ficha del local.

### 7.4 Modo Referente
| | | |
|:--:|:--:|:--:|
| <img src="images/referente-resumen.webp" width="200"><br><sub>**Resumen**</sub> | <img src="images/referente-mis-locales.webp" width="200"><br><sub>**Mis Locales**</sub> | <img src="images/referente-registrar-local.webp" width="200"><br><sub>**Registrar local**</sub> |
| <img src="images/referente-perfil.webp" width="200"><br><sub>**Perfil**</sub> |

**Descripción:** Permite al referente visualizar sus establecimientos vinculados, registrar nuevos locales con sus datos básicos y administrar o desvincular los comercios que representa.

---

## 8. Decisiones técnicas destacadas

| Decisión | Motivo |
|----------|--------|
| **Patrón Repositorio + DTOs + Mappers** | Aísla la UI del origen de datos: si cambia el JSON de la API solo se modifica el DTO/mapper. |
| **Room + DataStore** | Room para datos relacionales (usuarios, sabores, preferencias); DataStore para la sesión y ajustes ligeros. |
| **Escritura a disco en un solo hilo (`AppState`)** | Primero se actualiza el estado en memoria (UI instantánea) y luego se persiste en orden secuencial. |
| **Hash SHA-256 con sal + comparación en tiempo constante** | Evita guardar contraseñas en texto plano y mitiga ataques de temporización. |
| **LocationManager nativo** | Sin depender de Google Play Services; con fallback a última ubicación conocida y modo simulado. |
| **WorkManager** | Los recordatorios sobreviven al cierre de la app y a reinicios del teléfono. |

---

## 9. Mejoras futuras

- Desplegar el backend productivo con **HTTPS y JWT**, y migrar el hash de contraseñas a **bcrypt/PBKDF2** en el servidor.
- Agregar **migraciones formales de Room** (hoy una migración destructiva borraría datos locales).
- Crear **pruebas unitarias** para `Validaciones.kt`, hashing y `DtoMappers`.
- Ampliar la cobertura a más comunas de la región.

---

<p align="center"><sub>Proyecto académico · CocinaCapital · com.cocinacapital.cocinacapital</sub></p>
