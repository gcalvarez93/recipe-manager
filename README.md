# Recipe Manager

An Android recipe and meal planning app built as part of the CastroDev portfolio. Create and manage your own recipes, plan your weekly meals, and generate automatic shopping lists — with TheMealDB integration to import thousands of external recipes.

---

## 📱 Screenshots

<p align="center">
  <img src="screenshots/login_light.png" alt="Login screen" width="23%" />
  <img src="screenshots/recipes_light.png" alt="Recipes list" width="23%" />
  <img src="screenshots/recipe_detail_light.png" alt="Recipe detail with ingredients and steps" width="23%" />
  <img src="screenshots/profile_dark.png" alt="User profile in dark mode" width="23%" />
</p>
<p align="center">
  <img src="screenshots/mealplan_dark.png" alt="Weekly meal planner in dark mode" width="23%" />
  <img src="screenshots/shopping_dark.png" alt="Shopping list in dark mode" width="23%" />
</p>

---

## ✨ Features

- 🍽️ **Recipes** — Create and manage recipes with ingredients, steps, prep/cook time and servings
- ✏️ **Edit recipes** — Update name, ingredients and steps at any time
- 🔍 **External search** — Search and import recipes from [TheMealDB](https://www.themealdb.com) (no API key required)
- ❤️ **Favourites** — Mark recipes as favourites for quick access
- 📅 **Weekly meal planner** — Assign breakfast, lunch and dinner to each day of the week
- 🛒 **Shopping list** — Auto-generated from the weekly meal plan; tap the refresh icon to regenerate after editing recipes
- ✅ **Check off items** — Mark ingredients as purchased while shopping
- 🌙 **Dark mode** — Automatic dark/light mode based on system settings
- 👤 **Profile** — Edit name, manage notifications; language follows system settings
- 🌍 **Multilingual** — English and Spanish support

> **Note:** The shopping list is generated from the current ingredients of each recipe in the meal plan. If you edit a recipe's ingredients, tap the refresh icon in the Shopping tab to regenerate the list with the updated data.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI Framework | Jetpack Compose |
| State Management | ViewModel + StateFlow |
| Dependency Injection | Hilt |
| Authentication | Firebase Auth (Email + Google) |
| Backend | .NET 10 REST API (Clean Architecture) |
| Database | Cloud Firestore |
| External API | TheMealDB (free, no API key) |
| Networking | Retrofit + OkHttp |
| Image Loading | Coil |
| Logging | Timber |
| Testing | JUnit 4 + MockK |
| Infrastructure | Google Cloud Run |

---

## 🏗️ Architecture

The app follows **Clean Architecture** per feature. The presentation layer depends on domain abstractions only; Hilt wires the data implementations.

```
recipemanager/
├── core/
│   ├── error/         # AppError: typed errors, no Android code
│   ├── network/       # API config, token provider, interceptor, 401 authenticator
│   ├── ui/            # AppError → localized message resource
│   ├── util/          # safeCall + exception → AppError mapping
│   └── theme/         # Colors, typography, Material3 theme
├── di/                # Hilt modules (network, Firebase, bindings)
├── features/
│   ├── auth/          # Login, register, Google Sign-In
│   ├── recipes/       # CRUD recipes, external search & import
│   ├── mealplan/      # Weekly meal planner
│   ├── shopping/      # Shopping list generation & management
│   └── profile/       # User profile & settings
└── navigation/        # App navigation & bottom tabs
```

Each feature follows the pattern:

```
Feature/
├── data/
│   ├── datasource/    # Retrofit API service & remote data source
│   ├── model/         # DTO models & request/response
│   └── repository/    # Repository implementations
├── domain/
│   ├── entity/        # Domain entities
│   ├── repository/    # Abstract repository interfaces
│   └── usecase/       # Business logic use cases
└── presentation/
    ├── screen/        # Composable screens
    ├── viewmodel/     # ViewModels with StateFlow
    └── components/    # Reusable UI components
```

---

## 🧭 Technical Decisions

- **Clean Architecture per feature.** Each feature has its own `data / domain / presentation`. The domain layer has no Android, Retrofit or Firebase code, so use cases and repository contracts can be tested on the JVM.
- **Hilt for dependency injection.** ViewModels receive their use cases through the constructor and never import the `data` package. Each repository interface is bound to its implementation in a single module (`BindingsModule`), so tests swap in fakes without touching production code.
- **ViewModel + StateFlow with sealed UI states.** Each screen exposes a `Loading / Success / Error` state, so the UI cannot show data that has not loaded.
- **`Result` with a `safeCall` helper instead of `runCatching`.** Repositories return `Result<T>`. `safeCall` re-throws `CancellationException`, which `runCatching` would swallow and turn into a failure when a coroutine is cancelled.
- **Typed errors, translated once.** `safeCall` logs the original exception with Timber and returns it as an `AppError` (network, timeout, server, session expired, no permission, invalid credentials, email already in use…). Retrofit and Firebase exceptions are mapped in a single place (`ErrorMapping.kt`), so nothing above the repositories depends on them. One detail worth knowing: `FirebaseAuthWeakPasswordException` extends `FirebaseAuthInvalidCredentialsException`, so the weak-password check has to come first; a test pins that order.
- **The user never sees exception text.** ViewModel error states hold a string resource id instead of a message. `AppError` contains no Android code, and a single mapping in `core/ui` turns it into a localized English or Spanish text. Technical detail only goes to the log.
- **A failed write does not wipe the screen.** Create, edit, delete, favourite, import, check-off and profile updates keep the data that was already loaded when they fail. The error appears inside the form or dialog that was open (which stays open, so nothing typed is lost) or in a snackbar, and the save button is disabled while a request is in flight to avoid double submits.
- **Reloads happen in the background.** If recipes are already on screen, reloading the list (after a create, edit, delete or favourite) does not replace it with a spinner, and if the reload fails the list stays and the error shows in a snackbar. Only when there is nothing to show does a failed load become a full-screen error, with a **Retry** button.
- **Latest request wins.** Loading a list cancels the previous load, so switching week quickly cannot end up showing the data of an older week.
- **One Retrofit client, configured once.** A singleton OkHttp client adds the Firebase token through an interceptor, with 30 s connect, read and write timeouts. Request and response bodies are logged only in debug builds and the `Authorization` header is always redacted.
- **An expired session signs the user out.** On a 401 an OkHttp `Authenticator` forces a Firebase token refresh and retries the request once. If the server still answers 401, or there is no session, it emits a `SessionEvents` notice; `AppNavigation` collects it, signs out and returns to the login screen with an explanatory message. Losing the connection during the refresh is a network error, not a sign-out. A 403 is a separate "no permission" error and does not end the session.
- **HTTP errors are not ignored.** Retrofit does not throw for `Response<Unit>` calls with an error status, so delete, update and toggle calls check the response and fail explicitly.
- **Use cases per operation.** Most only delegate to the repository; login, register and recipe create/update validate their input first (trimmed values and typed validation errors) before calling it.
- **Shared .NET 10 API.** Business rules live on the server and the app only talks to it with the user's Firebase token. One backend serves every app in this portfolio.
- **Tests with fakes and MockK.** Use cases, the recipes repository, the auth and recipes ViewModels, `safeCall`, the error mapping, the auth interceptor and the 401 authenticator are covered with in-memory fakes of the domain interfaces. MockK is used where the collaborator is a concrete class (the remote data source) and to stand in for Firebase exceptions, whose constructors do not run in JVM tests. Snackbars, dialogs and sheets are not covered by UI tests.

### Known limitations

Deliberate technical debt, documented rather than hidden:

- **Only the recipes list has retry and background reload.** The load error with a Retry button and the reload that keeps the list on screen apply to the recipes list. The recipe detail, meal plan and shopping screens still show a spinner on reload and only the error message when a load fails.
- **No pull-to-refresh.** When a background reload fails and the list stays on screen, the error appears in a snackbar without a retry action; the list is refreshed again on the next action or screen visit.
- **Gson does not enforce Kotlin null-safety.** Most response models have default values, so a missing field is filled in, but an explicit `null` in the JSON (or a missing field in a model without defaults) can put a `null` into a non-null property and fail later instead of at parse time. The risk is low because the backend is under the same control and does not send nulls for these fields; the alternative would be a Kotlin-aware converter such as `kotlinx.serialization` or Moshi.
- **Release builds are not minified.** `isMinifyEnabled` is off, so R8 does not shrink or obfuscate the release build.
- **Test coverage.** Use cases, the recipes and auth ViewModels, the recipes repository, `safeCall`, the error mapping and the network pieces are covered. The meal plan, shopping and profile ViewModels, and the repositories other than recipes, have no tests, and there are no automated UI tests (snackbars, dialogs and sheets are checked by hand).
- **Shared code is copied, not shared.** `AppError`, `safeCall`, the error mapping and the network layer also exist in workout-tracker; there is no shared module, so a fix has to be applied in both.

### Other projects in this portfolio

| Project | Platform | Language |
|---|---|---|
| [finance-tracker](https://github.com/gcalvarez93/finance-tracker) | Flutter (iOS + Android) | Dart |
| [habit-tracker](https://github.com/gcalvarez93/habit-tracker) | Flutter (iOS + Android) | Dart |
| [task-manager](https://github.com/gcalvarez93/task-manager) | iOS | Swift |
| [task-manager-kmp](https://github.com/gcalvarez93/task-manager-kmp) | Android + iOS | Kotlin Multiplatform + Swift |
| [budget-scanner](https://github.com/gcalvarez93/budget-scanner) | iOS | Swift |
| [recipe-manager](https://github.com/gcalvarez93/recipe-manager) | Android | Kotlin |
| [workout-tracker](https://github.com/gcalvarez93/workout-tracker) | Android | Kotlin |
| [castrodev-api](https://github.com/gcalvarez93/castrodev-api) | Shared backend | C# (.NET 10) |

---

## 🚀 Getting Started

### Prerequisites

- Android Studio Hedgehog or later
- Android SDK 26+
- Firebase project configured
- A running API: the deployed one at `https://castrodev-api-440067364782.europe-west1.run.app`, or your own instance. The base URL is set in `ApiConfig.kt`

### Installation

```bash
# Clone the repository
git clone https://github.com/gcalvarez93/recipe-manager.git

# Open in Android Studio
```

Then:

1. Add your `google-services.json` to the `app/` folder
2. Sync Gradle dependencies
3. Build and run with the Run button or `Shift + F10`

### Running Tests

```bash
./gradlew test
```

---

## 🔗 Related

- [CastroDev API](https://github.com/gcalvarez93/castrodev-api) — Shared .NET 10 backend
- [Finance Tracker](https://github.com/gcalvarez93/finance-tracker) — Personal finance app (Flutter)
- [Habit Tracker](https://github.com/gcalvarez93/habit-tracker) — Daily habit tracking app (Flutter)
- [Task Manager](https://github.com/gcalvarez93/task-manager) — Board-based task management (iOS)
- [Budget Scanner](https://github.com/gcalvarez93/budget-scanner) — Budget & expense tracking (iOS)

---

## 📄 License

MIT © Gabriel Castro

---

---

# Recipe Manager

App Android de gestión de recetas y planificación de comidas desarrollada como parte del portfolio de CastroDev. Crea y gestiona tus propias recetas, planifica tus comidas semanales y genera listas de la compra automáticas — con integración con TheMealDB para importar miles de recetas externas.

---

## ✨ Funcionalidades

- 🍽️ **Recetas** — Crea y gestiona recetas con ingredientes, pasos, tiempo de preparación y porciones
- ✏️ **Editar recetas** — Actualiza nombre, ingredientes y pasos en cualquier momento
- 🔍 **Búsqueda externa** — Busca e importa recetas de [TheMealDB](https://www.themealdb.com) (sin API key)
- ❤️ **Favoritos** — Marca recetas como favoritas para acceso rápido
- 📅 **Plan semanal** — Asigna desayuno, almuerzo y cena a cada día de la semana
- 🛒 **Lista de la compra** — Generada automáticamente desde el plan semanal; pulsa el icono de actualizar para regenerarla tras editar recetas
- ✅ **Marcar ingredientes** — Marca los ingredientes como comprados mientras haces la compra
- 🌙 **Modo oscuro** — Modo oscuro/claro automático según la configuración del sistema
- 👤 **Perfil** — Edita tu nombre y gestiona notificaciones; el idioma sigue los ajustes del sistema
- 🌍 **Multiidioma** — Soporte para español e inglés

> **Nota:** La lista de la compra se genera a partir de los ingredientes actuales de cada receta del plan. Si editas los ingredientes de una receta, pulsa el icono de actualizar en la pestaña Compras para regenerar la lista con los datos actualizados.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología |
|---|---|
| Lenguaje | Kotlin |
| UI Framework | Jetpack Compose |
| Estado | ViewModel + StateFlow |
| Inyección de dependencias | Hilt |
| Autenticación | Firebase Auth (Email + Google) |
| Backend | API REST .NET 10 (Clean Architecture) |
| Base de datos | Cloud Firestore |
| API Externa | TheMealDB (gratuita, sin API key) |
| Red | Retrofit + OkHttp |
| Imágenes | Coil |
| Logging | Timber |
| Testing | JUnit 4 + MockK |
| Infraestructura | Google Cloud Run |

---

## 🧭 Decisiones Técnicas

- **Clean Architecture por feature.** Cada feature tiene su propio `data / domain / presentation`. La capa de dominio no tiene código de Android, Retrofit ni Firebase, así que los casos de uso y los contratos de repositorio se prueban en la JVM.
- **Hilt para la inyección de dependencias.** Los ViewModels reciben sus casos de uso por constructor y nunca importan el paquete `data`. Cada interfaz de repositorio se enlaza con su implementación en un único módulo (`BindingsModule`), así que los tests sustituyen las dependencias por fakes sin tocar el código de producción.
- **ViewModel + StateFlow con estados de UI sellados.** Cada pantalla expone un estado `Loading / Success / Error`, y la UI no puede mostrar datos que no se han cargado.
- **`Result` con un helper `safeCall` en lugar de `runCatching`.** Los repositorios devuelven `Result<T>`. `safeCall` vuelve a lanzar `CancellationException`, que `runCatching` se tragaría y convertiría en fallo cuando se cancela una corrutina.
- **Errores tipados, traducidos una sola vez.** `safeCall` registra la excepción original con Timber y la devuelve como un `AppError` (red, timeout, servidor, sesión caducada, sin permiso, credenciales incorrectas, correo ya en uso…). Las excepciones de Retrofit y Firebase se traducen en un único sitio (`ErrorMapping.kt`), así que nada por encima de los repositorios depende de ellas. Un detalle importante: `FirebaseAuthWeakPasswordException` hereda de `FirebaseAuthInvalidCredentialsException`, por lo que la comprobación de contraseña débil debe ir primero; un test fija ese orden.
- **El usuario nunca ve el texto de una excepción.** Los estados de error de los ViewModels guardan el id de un recurso de texto en lugar de un mensaje. `AppError` no contiene código de Android, y un único mapeo en `core/ui` lo convierte en un texto localizado en inglés o español. El detalle técnico solo va al log.
- **Un fallo al escribir no vacía la pantalla.** Crear, editar, borrar, favoritos, importar, marcar la compra y actualizar el perfil conservan los datos ya cargados si fallan. El error aparece dentro del formulario o diálogo abierto (que se queda abierto, así no se pierde lo escrito) o en un snackbar, y el botón de guardar se desactiva mientras hay una petición en curso para evitar dobles envíos.
- **Las recargas se hacen en segundo plano.** Si ya hay recetas en pantalla, recargar la lista (tras crear, editar, borrar o marcar favorito) no la sustituye por un indicador de carga, y si la recarga falla la lista se queda y el error sale en un snackbar. Solo cuando no hay nada que mostrar, un fallo de carga pasa a ser un error a pantalla completa, con un botón de **Reintentar**.
- **Gana siempre la última petición.** Cargar una lista cancela la carga anterior, así que cambiar de semana rápido no puede acabar mostrando los datos de una semana anterior.
- **Un único cliente Retrofit, configurado una vez.** Un cliente OkHttp singleton añade el token de Firebase mediante un interceptor, con timeouts de 30 s de conexión, lectura y escritura. Los cuerpos de peticiones y respuestas solo se registran en builds de debug y la cabecera `Authorization` siempre se oculta.
- **Una sesión caducada cierra la sesión.** Ante un 401, un `Authenticator` de OkHttp fuerza la renovación del token de Firebase y reintenta la petición una vez. Si el servidor sigue respondiendo 401, o no hay sesión, emite un aviso por `SessionEvents`; `AppNavigation` lo recoge, cierra la sesión y vuelve al login con un mensaje explicativo. Perder la conexión durante la renovación es un error de red, no cierra la sesión. Un 403 es un error aparte de «sin permiso» y no termina la sesión.
- **Los errores HTTP no se ignoran.** Retrofit no lanza excepción en las llamadas `Response<Unit>` con un estado de error, así que borrar, actualizar y marcar favoritos comprueban la respuesta y fallan de forma explícita.
- **Casos de uso por operación.** La mayoría solo delegan en el repositorio; login, registro y crear/editar receta validan los datos (valores sin espacios sobrantes y errores de validación tipados) antes de llamarlo.
- **API compartida en .NET 10.** Las reglas de negocio viven en el servidor y la app solo habla con él usando el token de Firebase del usuario. Un solo backend sirve a todas las apps de este portfolio.
- **Tests con fakes y MockK.** Casos de uso, el repositorio de recetas, los ViewModels de auth y recetas, `safeCall`, el mapeo de errores, el interceptor de auth y el autenticador de 401 están cubiertos con fakes en memoria de las interfaces del dominio. MockK se usa donde el colaborador es una clase concreta (el datasource remoto) y para simular las excepciones de Firebase, cuyos constructores no se ejecutan en tests de JVM. Los snackbars, diálogos y hojas no tienen tests de UI.

### Limitaciones conocidas

Deuda técnica asumida a propósito, documentada en lugar de ocultada:

- **Solo la lista de recetas tiene reintento y recarga en segundo plano.** El error de carga con botón de Reintentar y la recarga que mantiene la lista en pantalla se aplican a la lista de recetas. El detalle de receta, el plan semanal y la compra siguen mostrando un indicador de carga al recargar y solo el mensaje de error cuando falla una carga.
- **Sin pull-to-refresh.** Cuando una recarga en segundo plano falla y la lista se queda en pantalla, el error sale en un snackbar sin acción de reintento; la lista se vuelve a actualizar en la siguiente acción o al volver a la pantalla.
- **Gson no respeta la null-safety de Kotlin.** La mayoría de modelos de respuesta tienen valores por defecto, así que un campo ausente se rellena, pero un `null` explícito en el JSON (o un campo ausente en un modelo sin valores por defecto) puede meter un `null` en una propiedad no nula y fallar más tarde, en lugar de al parsear. El riesgo es bajo porque el backend es propio y no envía nulos en esos campos; la alternativa sería un conversor que entienda Kotlin, como `kotlinx.serialization` o Moshi.
- **Las builds de release no están minificadas.** `isMinifyEnabled` está desactivado, así que R8 no reduce ni ofusca la build de release.
- **Cobertura de tests.** Están cubiertos los casos de uso, los ViewModels de recetas y auth, el repositorio de recetas, `safeCall`, el mapeo de errores y las piezas de red. Los ViewModels de plan semanal, compra y perfil, y los repositorios distintos del de recetas, no tienen tests, y no hay tests de UI automáticos (los snackbars, diálogos y hojas se comprueban a mano).
- **Código compartido copiado, no compartido.** `AppError`, `safeCall`, el mapeo de errores y la capa de red existen también en workout-tracker; no hay un módulo común, así que una corrección hay que aplicarla en los dos.

### Otros proyectos del portfolio

| Proyecto | Plataforma | Lenguaje |
|---|---|---|
| [finance-tracker](https://github.com/gcalvarez93/finance-tracker) | Flutter (iOS + Android) | Dart |
| [habit-tracker](https://github.com/gcalvarez93/habit-tracker) | Flutter (iOS + Android) | Dart |
| [task-manager](https://github.com/gcalvarez93/task-manager) | iOS | Swift |
| [task-manager-kmp](https://github.com/gcalvarez93/task-manager-kmp) | Android + iOS | Kotlin Multiplatform + Swift |
| [budget-scanner](https://github.com/gcalvarez93/budget-scanner) | iOS | Swift |
| [recipe-manager](https://github.com/gcalvarez93/recipe-manager) | Android | Kotlin |
| [workout-tracker](https://github.com/gcalvarez93/workout-tracker) | Android | Kotlin |
| [castrodev-api](https://github.com/gcalvarez93/castrodev-api) | Backend compartido | C# (.NET 10) |

---

## 🚀 Instalación

### Requisitos previos

- Android Studio Hedgehog o posterior
- Android SDK 26+
- Proyecto Firebase configurado
- Una API en funcionamiento: la desplegada en `https://castrodev-api-440067364782.europe-west1.run.app`, o tu propia instancia. La URL base está en `ApiConfig.kt`

### Pasos

```bash
# Clonar el repositorio
git clone https://github.com/gcalvarez93/recipe-manager.git

# Abrir en Android Studio
```

A continuación:

1. Añade tu `google-services.json` a la carpeta `app/`
2. Sincroniza las dependencias de Gradle
3. Compila y ejecuta con el botón Run o `Shift + F10`

### Tests

```bash
./gradlew test
```

---

## 🔗 Relacionado

- [CastroDev API](https://github.com/gcalvarez93/castrodev-api) — Backend compartido en .NET 10
- [Finance Tracker](https://github.com/gcalvarez93/finance-tracker) — App de finanzas personales (Flutter)
- [Habit Tracker](https://github.com/gcalvarez93/habit-tracker) — App de seguimiento de hábitos (Flutter)
- [Task Manager](https://github.com/gcalvarez93/task-manager) — Gestión de tareas por tableros (iOS)
- [Budget Scanner](https://github.com/gcalvarez93/budget-scanner) — Seguimiento de presupuestos (iOS)

---

## 📄 Licencia

MIT © Gabriel Castro