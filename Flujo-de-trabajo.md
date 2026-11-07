# Flujo de trabajo

Cómo trabaja el equipo en GitHub. El repositorio es `ZhairG/Smartfood` y la rama principal, con la última versión funcional,
es **`master`**. Todo cambio llega a `master` por pull request.

```mermaid
flowchart LR
    A[Issue asignado] --> B[Plan en el Issue]
    B --> C[Rama desde master]
    C --> D[Un commit por tarea]
    D --> E[Pruebas en verde]
    E --> F[Pull request]
    F --> G[Revisión y Merge commit]
```

## Ramas

- Siempre se parte de `master` actualizado.
- **Una rama por módulo** cuando la spec lo indica (por ejemplo `feature/010-recetas-guardadas`); si no, una por Issue
  (`feature/NNN-<issue>-<tema>`). Para lo demás: `fix/<tema>`, `docs/<tema>` o `refactor/<tema>`.
- Nunca se trabaja ni se hace push directo a `master`, y no se reescribe el historial publicado.

## Commits

Convencionales y en español: `feat`, `fix`, `test`, `docs`, `refactor` o `chore`, con el ámbito y la spec o el criterio que
cubren. **Un commit por tarea** de la spec, con su código y sus pruebas:

```
feat(perfil): pantalla Editar información (spec 008, T007, CA-PER-02-01)
```

Nunca se suben `google-services.json`, llaves de firma ni otros secretos.

## Antes de abrir el pull request

1. `./gradlew :app:testDebugUnitTest` en verde.
2. `./gradlew :app:assembleDebug` compila y `./gradlew :app:lintDebug` no agrega errores nuevos.
3. Si el cambio toca la interfaz, las pruebas instrumentadas de las pantallas que toca, en un teléfono o emulador.
4. `spec.md` y `tasks.md` reflejan el cambio y la matriz criterio → prueba está al día.
5. La app se probó en un dispositivo.

## Pull request

La descripción lleva **resumen**, **trazabilidad** (spec, historias y criterios), **pruebas** ejecutadas con su resultado y,
si cambia la interfaz, **capturas**. Se fusiona con **Merge commit**, que conserva cada commit con su criterio; no se usa
*squash* ni *rebase*.

Ejemplos: [#132 — evaluación del agente](https://github.com/ZhairG/Smartfood/pull/132),
[#133 — recetas guardadas](https://github.com/ZhairG/Smartfood/pull/133),
[#134 — cocinas del mundo](https://github.com/ZhairG/Smartfood/pull/134).

## Diseño

Cada pantalla se implementa leyendo el archivo de Figma, no desde capturas. El código que entrega Figma es una referencia
que se adapta a los tokens y componentes `SmartFood*` del sistema de diseño.
