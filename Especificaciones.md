# Especificaciones

El proyecto sigue **Spec Driven Development**: ninguna funcionalidad se programa sin especificación. Cada una vive en
`specs/NNN-nombre/` con tres archivos:

| Archivo | Qué contiene |
|---|---|
| `spec.md` | **Qué y por qué:** historias de usuario y criterios de aceptación (Dado / Cuando / Entonces) |
| `plan.md` | **Cómo:** arquitectura, contratos, modelo de datos y decisiones |
| `tasks.md` | Tareas y la **matriz de trazabilidad** criterio → prueba |

Cada criterio de aceptación (por ejemplo `CA-COC-02-02`) tiene al menos una prueba que lo cita en su nombre. Los principios
del proyecto están en la [constitución](https://github.com/ZhairG/Smartfood/blob/master/specs/constitution.md).

## Especificaciones

| Spec | Qué cubre |
|---|---|
| [001 Autenticación](https://github.com/ZhairG/Smartfood/blob/master/specs/001-autenticacion/spec.md) | Registro e inicio de sesión |
| [002 Adaptabilidad de la UI](https://github.com/ZhairG/Smartfood/blob/master/specs/002-adaptabilidad-ui/spec.md) | Pantallas pequeñas, teclado, fidelidad con Figma |
| [003 Recuperación real](https://github.com/ZhairG/Smartfood/blob/master/specs/003-recuperacion-real/spec.md) | Recuperación de contraseña con código por correo |
| [004 Correo de bienvenida](https://github.com/ZhairG/Smartfood/blob/master/specs/004-correo-registro/spec.md) | Correo al registrarse |
| [005 Documentos legales](https://github.com/ZhairG/Smartfood/blob/master/specs/005-documentos-legales/spec.md) | Términos y política de privacidad |
| [006 Inventario](https://github.com/ZhairG/Smartfood/blob/master/specs/006-inventario/spec.md) | Lista, búsqueda, editor con foto, aviso y uso sin conexión |
| [008 Perfil](https://github.com/ZhairG/Smartfood/blob/master/specs/008-perfil/spec.md) | Perfil y preferencias alimentarias |
| [009 Recetas + IA](https://github.com/ZhairG/Smartfood/blob/master/specs/009-recetas-ia/spec.md) | Catálogo, agente de plan de 3 días y cocina guiada |
| [010 Recetas guardadas](https://github.com/ZhairG/Smartfood/blob/master/specs/010-recetas-guardadas/spec.md) | Favoritas y recetas propias |
| [011 Cocinas del mundo](https://github.com/ZhairG/Smartfood/blob/master/specs/011-cocinas-del-mundo/spec.md) | 70 recetas y Cocina Favorita en el agente |

## Fidelidad con el diseño

La app debe funcionar **exactamente como el prototipo** de [Figma](https://www.figma.com/design/z1AoQvluQcmx98gjP4vHF6/SmartFood):
íconos, colores, tipografía, estados y animaciones. Toda diferencia queda escrita en la sección *Desviaciones* de la
spec y se aprueba antes de programarla. Las capturas de referencia están en
[`disenos-figma/`](https://github.com/ZhairG/Smartfood/tree/master/disenos-figma).

## Pruebas

Más de 480 pruebas unitarias en la JVM, pruebas instrumentadas de pantallas y de las reglas de seguridad. Las unitarias no
llaman a Firebase: usan repositorios falsos. Estado y comandos:
[`docs/metodologia.md`](https://github.com/ZhairG/Smartfood/blob/master/docs/metodologia.md).
