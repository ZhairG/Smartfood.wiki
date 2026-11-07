# Arquitectura

SmartFood tiene dos partes: la **app Android** (Kotlin + Jetpack Compose) y un **backend en Firebase**. Lo que no es seguro
hacer desde un teléfono (enviar correos, cambiar la contraseña de una cuenta) lo hacen las **Cloud Functions**, escritas en
TypeScript.

Documento completo, con el flujo de una pantalla línea por línea y el mapa de carpetas:
[`docs/arquitectura.md`](https://github.com/ZhairG/Smartfood/blob/master/docs/arquitectura.md).

## Las tres capas de la app (Clean Architecture)

| Capa | Qué contiene | Qué **no** puede conocer |
|---|---|---|
| `ui` | Pantallas de Compose y un ViewModel por pantalla | Firebase |
| `domain` | Modelos, reglas de negocio (casos de uso) e **interfaces** de repositorio. Kotlin puro | Android, Firebase, Compose |
| `data` | Las implementaciones de esas interfaces (Firebase, DataStore, WorkManager) | Las pantallas |

Las dependencias apuntan siempre al dominio: `ui → domain ← data`. Gracias a eso, las reglas se prueban sin internet con
repositorios falsos (*fakes*), y cambiar de backend no toca pantallas ni reglas.

## MVVM con flujo unidireccional

Cada pantalla define su contrato en un archivo `XContract.kt`:

- **`UiState`:** todo lo que la pantalla necesita para dibujarse. Es inmutable y se expone como `StateFlow`.
- **`Event`:** lo que hace el usuario (escribir, tocar un botón).
- **`Effect`:** acciones de una sola vez, como navegar.

Los eventos suben de la pantalla al ViewModel y el estado baja del ViewModel a la pantalla. Las pantallas son *stateless*:
reciben el estado y funciones, nunca el ViewModel, y por eso se prueban con un estado construido a mano.

## Errores con nombre propio

```
excepción de Firebase → FirebaseErrorMapper → AuthError → AuthErrorText → texto de strings.xml
     (data)                  (data)           (domain)        (ui)
```

Cada traducción vive en un solo lugar: comparar tipos es más seguro que comparar mensajes.

## Funcionalidades (`feature/`)

| Paquete | Contenido |
|---|---|
| `auth` | Registro, inicio de sesión y recuperación de contraseña |
| `inventory` | Lista por vencimiento, búsqueda por voz, editor con foto, aviso diario y uso sin conexión |
| `recipes` | Catálogo, agente de IA, cocina guiada y recetas guardadas y propias |
| `profile` | Perfil y preferencias alimentarias |
| `legal`, `splash` | Términos y política de privacidad; pantalla de arranque |

Inyección de dependencias con **Hilt**, navegación con **Navigation Compose** y rutas tipadas, y sistema de diseño propio
(`core/designsystem`) fiel al [Figma](https://www.figma.com/design/z1AoQvluQcmx98gjP4vHF6/SmartFood).
