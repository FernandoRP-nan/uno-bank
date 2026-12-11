# Uno Bank — App bancaria Android

App móvil fintech en **Kotlin** y **Jetpack Compose**: autenticación, dashboard, movimientos paginados, centro de seguridad y **backend simulado** para desarrollo sin servidor real.

## Características

- **Auth** — login, refresh token, sesión persistente (DataStore) y bootstrap al iniciar.
- **Dashboard** — resumen de cuenta (saldo, ingresos/egresos del mes).
- **Movimientos** — listado paginado con **Paging 3 + RemoteMediator** y detalle por operación.
- **Seguridad** — biometría, bloqueo de app, overlay de gate y pantalla de centro de seguridad.
- **Backend demo** — interceptor OkHttp con motor fake (`FakeBankEngine`); no requiere API externa.
- **Observabilidad** — correlación de requests, tracker de rendimiento y reporter de crashes.

## Stack

| Área | Tecnología |
|------|------------|
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Arquitectura | Clean Architecture por feature, MVVM, Use Cases |
| DI | Hilt + KSP |
| Red | Retrofit, OkHttp, Gson |
| Local | Room, DataStore Preferences |
| Seguridad | BiometricPrompt, cifrado de sesión |
| Tests | JUnit, Mockito, Turbine, coroutines-test |

## Ramas

| Rama | Descripción |
|------|-------------|
| `banca` | Rama principal de desarrollo (default) |
| `main` | Línea base alternativa |

## Arquitectura

```
app/
└── feature/
    ├── auth/        → login, startup, sesión
    ├── dashboard/   → resumen de cuenta
    ├── movements/   → listado paginado + detalle
    └── security/    → biometría y controles
└── core/
    ├── network/     → Retrofit, fake backend
    ├── security/    → tokens, interceptors, biometría
    ├── database/    → Room
    ├── navigation/  → NavHost
    └── designsystem/→ tema Uno Bank
```

Cada feature sigue capas **presentation → domain → data** con repositorios e inyección Hilt.

## Decisiones técnicas

- **Room como fuente de verdad de movimientos.** La UI no pagina directamente contra la red: `Pager` (páginas de 20, sin placeholders) lee del `PagingSource` del DAO de Room y `MovementRemoteMediator` se encarga de traer páginas del backend y persistirlas junto con su *remote key* (`nextPage`, fin de paginación y fecha de actualización) en una transacción. En un *refresh* se limpian movimientos y claves de la cuenta antes de insertar la primera página, para no mezclar datos de sesiones o cuentas distintas.
- **Caché con vigencia corta.** Si la última actualización tiene menos de 5 minutos, el mediator omite el refresh inicial y la lista se muestra desde Room; pasado ese tiempo vuelve a sincronizar. Es un compromiso entre arranque rápido y datos bancarios razonablemente frescos.
- **Refresh de tokens en el cliente HTTP.** `TokenAuthenticator` reacciona ante un 401, pide un nuevo par de tokens con el *refresh token* (con una API separada para no entrar en bucle si el propio `/auth/refresh` falla), guarda la sesión y reintenta la petición original con el nuevo `Authorization: Bearer`. Si el refresh falla, limpia la sesión local en lugar de dejar credenciales inválidas persistidas.
- **Sesión cifrada, no solo guardada.** DataStore Preferences no cifra por sí mismo, así que access token, refresh token y nombre de usuario se cifran antes de persistir con AES/GCM y una llave resguardada en Android Keystore (`CryptoManager`); en DataStore quedan el texto cifrado y el IV de cada valor.
- **Biometría como gate, no como login.** El desbloqueo usa `BiometricPrompt` con `BIOMETRIC_STRONG` o credencial del dispositivo, y `AppLockManager` exige desbloquear de nuevo si la app estuvo en segundo plano 30 segundos o más. La autenticación contra el backend sigue siendo la de usuario y contraseña; la biometría protege el acceso a una sesión ya iniciada.
- **Backend simulado como interceptor OkHttp.** En el variant debug, `FakeBankBackendInterceptor` intercepta las peticiones a `fake-bank.local` y las resuelve en memoria con `FakeBankEngine` (login, refresh, resumen y movimientos). Así se ejercita el mismo stack Retrofit/OkHttp —interceptores de auth, correlación y authenticator incluidos— sin depender de un servidor real, y cambiar a una API real no exige reescribir la capa de datos.

## Requisitos

- Android Studio Ladybug o superior
- JDK 17
- Android SDK 35 (compileSdk)
- minSdk 24

## Ejecución

```bash
git clone https://github.com/FernandoRP-nan/uno-bank.git
cd uno-bank
git checkout banca
./gradlew assembleDebug
```

Instala el APK debug en emulador o dispositivo. El variant **debug** usa `USE_FAKE_BACKEND=true` apuntando a `fake-bank.local` (resuelto en memoria por el interceptor).

### Credenciales demo

| Campo | Valor |
|-------|--------|
| Correo | `demo@unobank.com` |
| Contraseña | `Bank123!` |

La pantalla de login muestra estas credenciales en builds debug.

## Variants

| Variant | Uso |
|---------|-----|
| `debug` | Desarrollo con backend simulado |
| `staging` | Pruebas intermedias |
| `release` | Minify + shrink; requiere `keystore.properties` opcional |

Ejemplo de `keystore.properties` (no commitear):

```properties
storeFile=../release.keystore
storePassword=***
keyAlias=***
keyPassword=***
```

## Tests

```bash
./gradlew testDebugUnitTest
```

Incluye pruebas de `LoginViewModel` con `MainDispatcherRule` y Turbine.

## Colaboradores

- [Fernando Rodríguez Prianti](https://github.com/FernandoRP-nan)
- [Marco Antonio](https://github.com/Marco-Antonio-AH)

## Licencia

Uso educativo y como base de referencia. Consultar a los autores antes de uso comercial.
