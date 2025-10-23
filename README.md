# PW-Laboratorio7
### ¿Cuál es la diferencia entre autenticación y autorizacion?
- La autenticación verifica la identidad de una persona o entidad. En el contexto de la seguridad en línea, esto generalmente implica proporcionar una contraseña, un código de seguridad o algún otro método para confirmar que la persona que está intentando acceder a un sistema o recurso es quien dice ser.
- La autorización determina qué acciones una persona autenticada puede realizar en un sistema o recurso.

La autenticación es el proceso de confirmar "quién es", mientras que la autorización es el proceso de determinar qué puede hacer, por ejemplo un usauario de una aplicación web, una vez que ha sido autenticado.

### ¿Cuál es la función del token JWT en la guía?
1. Autenticación: El token JWT se utiliza para autenticar las solicitudes entrantes. Cuando un usuario se autentica exitosamente, se genera un token JWT que contiene información sobre el usuario, como su ID. Este token se envía en las solicitudes posteriores para verificar la identidad del usuario.
2. Autorización: El token JWT también se utiliza para autorizar las solicitudes entrantes. Al analizar el contenido del token JWT, se puede determinar qué acciones o recursos están permitidos para el usuario autenticado. Por ejemplo establecer permisos específicos en el token JWT para permitir o denegar el acceso a ciertas rutas o acciones en nuestra aplicación.
3. Seguridad: Los tokens JWT son seguros porque son firmados y pueden ser verificados para asegurarse de que no han sido modificados durante su transmisión. Además, los tokens JWT tienen una vida útil definida, lo que significa que expiran después de un período de tiempo específico. Esto ayuda a prevenir ataques de replay.
