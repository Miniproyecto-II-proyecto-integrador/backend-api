# Prompt para implementar la foto de avatar en el frontend

Implementa de punta a punta la función para que el usuario pueda subir una foto y usarla como avatar, respetando la arquitectura y el diseño existentes. Primero inspecciona el proyecto para identificar cómo maneja Firebase Auth, Firebase Storage, el perfil, las salas y los mensajes; reutiliza los servicios y flujos existentes.

## Requisitos

- Añade en el perfil una opción para elegir una imagen desde el dispositivo, mostrar una vista previa y presentar estados de carga, éxito y error.
- Valida que el archivo sea una imagen permitida y que no supere 5 MB. Informa claramente si no cumple.
- Sube el archivo desde el frontend a Firebase Storage, en una ruta asociada al UID autenticado. No envíes la imagen en Base64 ni como archivo a la API.
- Cuando termine la subida, guarda su URL en el perfil mediante `PATCH /api/users/me`, con el token de Firebase y el cuerpo JSON `{ "avatar": "<downloadURL>" }`. El backend admite avatares de hasta 2048 caracteres.
- Si falla la actualización del perfil, conserva el avatar anterior. Elimina el archivo nuevo solo si puedes confirmar que pertenece a esta operación y al usuario autenticado.
- Al reemplazar una foto, elimina la anterior solo después de confirmar el cambio y únicamente si pertenece al usuario y a la ruta esperada de Firebase Storage.
- Muestra el avatar guardado en el perfil y en todos los lugares donde aparece la persona, incluidas las salas, los mensajes y las listas de participantes. Conserva un avatar predeterminado si no hay foto y el tratamiento actual de usuarios eliminados.
- El historial del backend ya devuelve `senderAvatar` con el avatar actual cuando está disponible. Integra ese campo. Para mensajes en tiempo real, sigue el mecanismo que ya usa el proyecto y mantén los avatares sincronizados al cambiar una foto, sin recargar la página.
- No leas perfiles privados completos para sincronizar avatares ni expongas correo u otros datos personales. Si no existe una forma segura de sincronizar avatares en tiempo real, documenta el soporte mínimo que falta en backend o Firestore y no debilites las reglas de seguridad.
- Revisa las reglas de Firebase Storage existentes. Si están en este proyecto, verifica que cada usuario solo pueda subir o borrar sus propios archivos y que se validen el tipo y el tamaño. No debilites las reglas existentes.
- Añade pruebas enfocadas al flujo de selección, validación, actualización del perfil y errores, usando las herramientas del proyecto. Ejecuta las pruebas y los chequeos disponibles.

Al terminar, resume los archivos modificados, cómo probar la carga y cualquier limitación que dependa de la configuración de Firebase o de cambios adicionales en el backend.
