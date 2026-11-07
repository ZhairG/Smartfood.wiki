# Backend y despliegue

El backend vive en Firebase (proyecto `smartfood-f62a1`, región `southamerica-east1`). Guía completa:
[`docs/backend.md`](https://github.com/ZhairG/Smartfood/blob/master/docs/backend.md).

| Servicio | Para qué |
|---|---|
| **Authentication** | Cuentas con correo y contraseña |
| **Cloud Firestore** | Perfiles, inventario, favoritas y recetas propias, en `users/{uid}`. Cada persona solo accede a lo suyo |
| **Cloud Storage** | Fotos de los productos del inventario (JPEG de menos de 2 MB) |
| **Cloud Functions** (TypeScript) | Recuperación de contraseña y correo de bienvenida |

## Cloud Functions

| Función | Cómo se activa | Qué hace |
|---|---|---|
| `requestPasswordResetCode` | La app la llama | Envía un código de 4 dígitos por correo |
| `verifyPasswordResetCode` | La app la llama | Comprueba el código |
| `resetPasswordWithCode` | La app la llama | Cambia la contraseña con el Admin SDK |
| `sendWelcomeEmail` | Sola, al crearse un perfil | Envía un único correo de bienvenida con el enlace de verificación |

La lógica vive en archivos sin dependencias de Firebase (`recoveryService.ts`, `registrationService.ts`) y se prueba con
implementaciones en memoria; solo `adapters.ts` conoce Firebase y Gmail. Las credenciales de Gmail están en Secret Manager,
nunca en el repositorio ni en la APK. Las colecciones `passwordResets` y `welcomeEmails` son solo del servidor.

## Trabajar sin tocar el proyecto real

| Modo | Cómo | Para qué |
|---|---|---|
| **Emuladores** | `firebase emulators:start --only auth,firestore,functions,storage` y `-PuseFirebaseEmulator=true` | Probar todo en local: los códigos y enlaces salen en la consola |
| **Demo** | `-PrecoveryDemo=true` (solo *debug*) | Simular la recuperación de contraseña. Correos `demo@smartfood.com` o `prueba@smartfood.com`; código `1234` |

## Pruebas del backend

```bash
npm --prefix functions test        # Cloud Functions
firebase emulators:exec --only firestore,storage "npm --prefix rules-test test"   # Reglas de seguridad
```

Las reglas están en `firestore.rules` y `storage.rules`, y se prueban en `rules-test/`.
