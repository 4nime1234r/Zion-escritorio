# Zion 🚀

**Versión actual: 1.17.7** · [Descargar](https://github.com/4nime1234r/Zion-escritorio/releases/latest)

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
- Notificaciones dentro de la app.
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
- Ajuste de quién puede enviarte mensajes privados.
- Comentarios y reportes de errores privados: solo los ve el equipo de Zion.

### Apariencia, accesibilidad y atajos
- Temas, fondos y densidad de la interfaz; las preferencias se sincronizan con tu cuenta.
- Opciones para lector de pantalla, teclado y vista.
- Atajos de teclado.

### Beta / Desarrollo
- Se activa en Ajustes › Acerca de: catálogo de Temas y Solicitudes de mensajes.

### Equipo de Zion
- Panel de staff con roles y permisos editables, historial que se puede corregir según el rol y comentarios de los usuarios.

### Actualizaciones
- Actualización automática en segundo plano, con aviso dentro de Zion cuando hay una versión nueva lista para instalar.

## Cómo funciona

Zion combina dos capas:

- **En la nube**: el contenido de las comunidades (mensajes, servidores, roles, canales, archivos) se sincroniza en tiempo real entre todos tus dispositivos apenas se envía o se modifica, sin que tengas que actualizar nada manualmente.
- **En local**: Zion corre como un ejecutable instalado en tu escritorio, con integración nativa al sistema operativo (notificaciones, portapapeles, enlaces de invitación directos, actualizaciones automáticas en segundo plano). La personalización local solo está disponible a través de los archivos y herramientas oficiales que provee el desarrollador — nunca modificando el código o los binarios por cuenta propia.

> **Plataformas**: las versiones actuales se publican para Windows. La última con paquete para Linux es la 1.15.2. Mac todavía no está soportado.

## Versiones

### 1.17.7 (2026-12-03)

- **Panel de staff**: desde el Historial se pueden corregir sanciones, anuncios y reportes, según el rol.
- Se pueden **editar** las entradas del historial (quedan marcadas) y el fundador puede **borrarlas**.
- **Seguridad**: nadie del staff puede levantar su propia sanción.

### 1.17.6 (2026-12-03)

- **Actividad de juego**: activala para mostrar qué estás jugando y cuánto tiempo llevás.
- **Color del texto del perfil**, para que combine con tu banner.
- **Sincronización**: tus preferencias se aplican en todos tus dispositivos.
- **Verificación en dos pasos**: códigos de recuperación y opción si perdiste tu autenticador.
- Más **accesibilidad**, **atajos** y **preguntas frecuentes**. Se quitaron los subrayados.
- **Equipo**: historial del panel de staff, comentarios privados, permisos editables por rol y rol nuevo **Creativo**.
- **Términos y Privacidad** actualizados.

### 1.17.5 (2026-12-03)

- **Beta / Desarrollo**: activalo en Ajustes › Acerca de para ver Temas y Solicitudes de mensajes.
- **Preguntas frecuentes** ampliadas.
- **Accesibilidad**: foco visible con teclado, avisos anunciados por el lector de pantalla y respeto de "reducir movimiento" del sistema.

### 1.17.4 (2026-12-03)

- **Temas**: ahora se guardan en tu cuenta y se aplican en teléfono, web y escritorio.

### 1.17.3 (2026-12-03)

- **Explorar**: al buscar o filtrar ves directamente los resultados.
- **Explorar**: al unirte, la comunidad queda marcada en todas las secciones.
- **Temas**: se ve cuál está en uso y podés quitarlo para volver a tu apariencia anterior.
- **Temas**: búsqueda mientras escribís y orden por más usados o recientes.

### 1.17.2 (2026-12-03)

- **Actualizaciones**: con la app abierta, ahora te avisa cuando hay una versión nueva.
- **Rendimiento**: menos consultas cuando la ventana está minimizada u oculta.
- **Comentarios**: son privados, solo los ve el equipo de Zion.

### 1.17.1 (2026-12-03)

- **Temas**: ahora "Aplicar" funciona con los temas de otras personas.
- **Solicitudes de mensaje**: quien la envía ve que se la aceptaron sin reabrir el chat.

### 1.17.0 (2026-12-03)

- **Temas (Beta)**: explorá el catálogo de la comunidad, publicá, descargá y aplicá temas, crealos con código, importalos o exportalos y miralos en vista previa.
- **Solicitudes de mensaje (Beta)**: quien no es tu amigo pasa por una solicitud que podés aceptar, rechazar o marcar como spam.
- **Seguridad**: nuevo ajuste "Mensajes privados".

### 1.16.0 (2026-11-28)

- **Comandos con /**: al escribir / en un canal ahora aparecen los comandos de los bots.
- **Perfil de los bots**: podés cambiarles el nombre, la imagen, el banner, el color y la descripción.
- **Dueño del bot**: cada bot queda a nombre de quien lo crea, que puede transferirlo y generar un token nuevo.
- **Seguridad**: las apps y los webhooks solo publican en su servidor y con su propia identidad.

### 1.15.4 (2026-11-27)

- **Mensajes sin leer**: ahora junto a Inicio aparece quién te escribió.
- **Segundo plano**: arreglé que la app no se abriera al pulsar su icono.

### 1.15.3 (2026-11-27)

- **Contraseñas más seguras**: ahora pido al menos 16 caracteres con minúsculas, mayúsculas, números y símbolos, y rechazo las que aparecen en filtraciones públicas.
- **Cambio de contraseña**: lo arreglé; ahora te pide la contraseña actual.
- **Beta Tester**: preparé la app para que pueda dar acceso anticipado a novedades.

### 1.15.2 (2026-11-20) · Windows y Linux

- **Webhooks más seguros**: el token de un webhook ahora solo lo ven quienes gestionan el servidor.

### 1.15.1 (2026-11-20) · Windows y Linux

- **Preguntas frecuentes al día**: en Ayuda y soporte ahora está explicado todo lo que tiene Zion: servidores, roles, moderación, voz, personalización, seguridad y el equipo de Zion.

### 1.15.0 (2026-11-20)

- **Interfaz nueva**: los servidores ahora están en una barra arriba y la lista de miembros se abre como panel desplegable.
- **Más liviana**: usa menos memoria y el instalador pesa menos.
- **Más segura**: reforzamos la protección de la app y de tu sesión.
- **Roles de staff nuevos**: Soporte, Moderador, Seguridad, Comunidad, Administrador y roles de pruebas, cada uno con sus permisos e insignia.
- **Temas**: ya podés ver todo lo que traerá la sección Temas.

### 1.14.4 (2026-11-11)

- **Canales que no aparecían**: arreglamos un problema por el que en algunos servidores no se veían los canales.
- **Enviar comentarios**: desde el menú de la tuerca podés mandarnos ideas, mejoras o errores.
- **Aviso de fallos**: si la app tiene un fallo inesperado, nos avisa sola para que podamos arreglarlo.

### 1.14.3 (2026-11-10)

- **Actualización de seguridad**: se actualizaron componentes internos que tenían vulnerabilidades conocidas.

### 1.14.2 (2026-11-10)

- **Mejoras en la sesión**: se evita perder la sesión cuando una renovación se interrumpe y volvés a abrir la app.
- **Cerrar sesión ahora es solo en este dispositivo**: ya no te saca de tus otros dispositivos.

### 1.14.1 (2026-11-10)

- **Los mensajes ahora se leen con formato**: títulos, listas, **negritas** y enlaces clicables, en canales y mensajes directos.
- **Permisos de canal con varios roles**: ahora se combinan todos los roles que tenés. Si alguno te da un permiso, lo tenés; los permisos del canal o de su categoría mandan sobre los generales del rol.
- **Arreglo de estilos**: algunas copias de la 1.14.0 se descargaron sin diseño, con el texto suelto. Esta versión lo corrige.

### 1.14.0 (2026-11-10)

- **Barra lateral de servidores renovada**: el servidor activo se marca con un halo de color, y el panel se separa del resto con una sombra suave en vez de una línea.
- **Globitos de ayuda** al pasar el mouse por los íconos de la barra lateral.
- **Sin parpadeos blancos** al mover la ventana en Linux.
- **Mejor rendimiento**: la barra lateral ya no se actualiza de más cuando llegan mensajes y notificaciones.
- **Explorar sin imágenes rotas**: si una comunidad no tiene ícono o banner, se muestra un color de respaldo.
- **Explorar sin comunidades repetidas**: las de "Destacado" ya no vuelven a aparecer en la lista de abajo.
- **Explorar con secciones nuevas**: comunidades con voz activa, por categoría, verificadas y donde están tus amigos.
- **Cuenta oficial de Zion**: te avisa por mensaje directo si hay una acción de moderación sobre tu cuenta y te cuenta las novedades de la plataforma. A esa cuenta no se le puede escribir.

## Licencia

Zion es una app de código propietario: podés usarla tal como se distribuye oficialmente, pero no copiarla, redistribuirla ni modificarla. Ver [LICENSE](./LICENSE) para los términos completos.

Contacto: avisoszion@gmail.com

© 2026 @anime1234rr. Todos los derechos reservados.
