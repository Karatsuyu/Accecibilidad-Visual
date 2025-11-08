# flutter_application_accecibilidad

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:


For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

A new Flutter project.

## Accesibilidad por voz

Este formulario ahora permite llenar los campos mediante dictado de voz en Chrome (Web) usando el paquete `speech_to_text`.

### Cómo usarlo
1. Abra la aplicación en Chrome (localhost o sitio con HTTPS).
2. En cada campo hay un ícono de micrófono:
	- Micrófono negro: presione para empezar a dictar.
	- Micrófono rojo con ícono de apagado: presione para detener el dictado.
3. Hable claramente. El texto reconocido reemplaza el contenido del campo mientras dicta.
4. Presione "Enviar formulario" al finalizar.

### Permisos
Chrome le pedirá permiso para usar el micrófono la primera vez. Debe aceptarlo para que funcione el dictado.

### Idioma
Se configura el reconocimiento para español (`es-ES`). Si necesita otro dialecto (por ejemplo `es-CO`), se puede ajustar en el método `_startListening` en `lib/main.dart` cambiando `localeId`.

### Limitaciones conocidas
* El dictado reemplaza el texto del campo (no hace append). Si desea concatenar, se puede modificar la lógica para hacer `controller.text += ' ' + result.recognizedWords;`.
* Requiere conexión a internet y soporte del navegador para Web Speech API.
* En algunos navegadores móviles puede no funcionar (se recomienda Chrome escritorio).

### Próximos pasos sugeridos
* Añadir botón global para dictar un resumen y validación de datos.
* Añadir soporte de accesibilidad adicional con `Semantics` para mensajes más descriptivos.
* Implementar modo de inserción incremental en lugar de reemplazo total.
