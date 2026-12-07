# Zion 🚀

**Windows y Linux** · [Descargar](https://github.com/4nime1234r/Zion-escritorio/releases/latest)

Zion es una app de escritorio para comunidades y chat en tiempo real: servidores, canales, voz, foros, roles con permisos granulares y bots propios, todo en una sola aplicación.

## Funcionalidades

### Servidores y estructura
- Servidores con categorías y canales de texto, voz y foro.
- Reordenamiento de canales y categorías por arrastrar y soltar.
- Plantillas de servidor para replicar una estructura ya armada.
- Creación de canales directamente desde una categoría, heredando su configuración.

### Roles y permisos
- Roles personalizados con color propio.
- Motor de permisos granular: permisos generales por rol con overrides específicos por canal o categoría, con jerarquía y precedencia estrictas.
- Vista previa en vivo ("Ver como rol") que muestra exactamente lo que cada rol puede ver y hacer.

### Canales de foro
- Publicaciones con título y cuerpo, organizadas en hilos.
- Etiquetas para clasificar publicaciones.
- Fijar, bloquear y eliminar hilos según permisos.

### Mensajería
- Formato enriquecido, fragmentos de código, respuestas, reenvío de mensajes, mensajes fijados y búsqueda.
- Reacciones, menciones y autocompletado de emojis.
- Separadores por día en el chat: Hoy, Ayer o la fecha completa.
- Comandos slash dentro del chat.
- Notas de voz y adjuntos de imagen, video o audio.
- Emojis y stickers propios por servidor (Expresiones).

### Voz y video
- Canales de voz con cámara, compartir pantalla, silenciar/ensordecer y ajustes de audio.

### Miembros y moderación
- Gestión de miembros, apodos, expulsiones y baneos.
- Niveles de moderación configurables por servidor.
- Registro de auditoría de las acciones realizadas en el servidor.
- Zona de peligro: transferir titularidad o eliminar el servidor.

### Mensajes directos y social
- Conversaciones directas y panel de amigos.
- Notificaciones dentro de la app, con acciones para aceptar solicitudes de amistad y unirte a servidores desde una invitación.
- Perfiles personalizables: avatar, banner, biografía, color, color del texto y fondo animado.
- Actividad de juego (opcional): muestra a qué estás jugando y hace cuánto.
- Explorar: directorio de comunidades públicas con búsqueda y filtros.
- Mensajes guardados como marcadores personales.
- Estados de presencia (en línea, ausente, ocupado, desconectado).

### Apps y Webhooks
- Webhooks atados a un canal fijo para integraciones simples.
- Apps con token propio atado a un rol: cada app crea un bot con identidad real (miembro del servidor, con insignia "BOT", nombre y avatar personalizables), limitado exactamente a los permisos de su rol.
- Guía integrada en Zion con ejemplos listos para implementar bots y servicios externos.

### Seguridad y privacidad
- Verificación en dos pasos (TOTP), con códigos de recuperación y opción si perdiste el autenticador.
- Suspender o eliminar tu propia cuenta desde Ajustes, en la zona de peligro.
- Comentarios y reportes de errores privados: solo los ve el equipo de Zion.

### Apariencia, accesibilidad y atajos
- Temas, fondos y densidad de la interfaz; las preferencias se sincronizan con tu cuenta.
- Opciones para lector de pantalla, teclado y vista.
- Idioma de la app, con traducciones que propone la comunidad y revisa el equipo de Zion.
- Atajos de teclado.

### Beta / Desarrollo
- Se activa en Ajustes › Acerca de: catálogo de Temas.

### Equipo de Zion
- Panel de staff con roles y permisos editables, historial que se puede corregir según el rol y comentarios de los usuarios.
- Sección de errores de la app, separada de las ideas y comentarios.

### Actualizaciones
- Aviso dentro de Zion cuando hay una versión nueva; nada se instala sin que lo confirmes.
- Vuelta a una versión estable anterior desde Ajustes › Acerca de, si una actualización te da problemas.

## Cómo funciona

Zion combina dos capas:

- **En la nube**: el contenido de las comunidades (mensajes, servidores, roles, canales, archivos) se sincroniza en tiempo real entre todos tus dispositivos apenas se envía o se modifica, sin que tengas que actualizar nada manualmente.
- **En local**: Zion corre como un ejecutable instalado en tu escritorio, con integración nativa al sistema operativo (notificaciones, portapapeles, enlaces de invitación directos, actualizaciones automáticas en segundo plano). La personalización local solo está disponible a través de los archivos y herramientas oficiales que provee el desarrollador — nunca modificando el código o los binarios por cuenta propia.

> **Plataformas**: Zion de escritorio está disponible para Windows (`Zion.exe`) y Linux (`Zion-linux`). En Mac y iOS no hay app: Zion se usa solo a través de la [web](https://zionq.netlify.app).

## Licencia

Zion es una app de código propietario: podés usarla tal como se distribuye oficialmente, pero no copiarla, redistribuirla ni modificarla. Ver [LICENSE](./LICENSE) para los términos completos.

Contacto: avisoszion@gmail.com

© 2026 @anime1234rr. Todos los derechos reservados.
