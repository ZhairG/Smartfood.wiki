# Instalación

Hay dos caminos. La guía completa, con permisos y todos los errores, está en el repositorio:
[`docs/instalacion.md`](https://github.com/ZhairG/Smartfood/blob/master/docs/instalacion.md).

| Quiero… | Camino | Tiempo | Qué necesito |
|---|---|---|---|
| **Probar la app** | A. Instalar la APK | 2 minutos | Un teléfono Android 7.0 o superior con internet |
| **Compilar el código** | B. Compilar desde el código | 30 minutos o más | Android Studio y un archivo privado del equipo |

## A. Instalar la APK

1. Desde el teléfono, abre el Release [`v1.0-entrega`](https://github.com/ZhairG/Smartfood/releases/tag/v1.0-entrega) y descarga
   **`SmartFood-release.apk`**.
2. Ábrela. Android avisará que no permite instalar apps de esa fuente: toca **Configuración** y activa **Permitir desde esta fuente**.
3. Vuelve atrás y toca **Instalar**. Si Google Play Protect pregunta, elige **Instalar de todos modos**.
4. Abre **SmartFood**, toca **Regístrate** y crea una cuenta con tu correo.

La APK está firmada con la llave de depuración del equipo: sirve para probar y entregar, no para Google Play. Si el teléfono
ya tenía SmartFood firmada con otra llave, desinstálala primero.

## B. Compilar desde el código

La app usa un backend real en Firebase, y eso pone **tres restricciones**:

| Restricción | Qué pasa si falta |
|---|---|
| El archivo `app/google-services.json` es privado: no está en el repositorio | El proyecto **no compila** |
| La clave de API solo acepta la app `com.smartfood.app` con una huella **SHA-1** registrada | Compila y abre, pero el **registro y el inicio de sesión fallan** |
| Cada computador tiene su propia huella SHA-1 | El mismo bloqueo, hasta registrarla |

Por eso, para ejecutar la app contra el backend real hay que pedir al equipo el `google-services.json` y el registro de la
huella. Solo para leer el código no hace falta nada. Los modos **demo** y **emuladores** evitan tocar el proyecto real, pero
también exigen el `google-services.json`.

**Herramientas:** Android Studio 2026.2 o más reciente, Android SDK 37 y Git. El *Gradle Wrapper* 9.6.0 descarga el JDK 25 por
su cuenta.

1. **Clonar:** `git clone https://github.com/ZhairG/Smartfood.git` y abrir la carpeta raíz con Android Studio.
2. **Confiar y sincronizar:** elegir *Trust Project* y esperar a *Gradle Sync*.
3. **Agregar `google-services.json`** en `app/`.
4. **Registrar la SHA-1:** `gradlew.bat :app:signingReport` y enviar la línea `SHA1:` de `Variant: debug` al equipo.
5. **Compilar:** *Build → Assemble Project*. Debe decir `BUILD SUCCESSFUL`.
6. **Ejecutar:** elegir un teléfono (con depuración USB) o un emulador y pulsar *Run ▶*.

Errores comunes y sus soluciones: [guía completa](https://github.com/ZhairG/Smartfood/blob/master/docs/instalacion.md#problemas-comunes-al-compilar).
