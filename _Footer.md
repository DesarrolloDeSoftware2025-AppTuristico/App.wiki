<img width="1925" height="600" alt="Class Diagram0" src="https://github.com/user-attachments/assets/6e83fc9b-0204-4907-a947-18e3e2858ca1" />

Explicación de Clases:
* Cuenta (Aggregate Root): 

   Representa al usuario del sistema. Es raíz de agregado porque agrupa y gobierna entidades relacionadas (como Configuración, Listas de seguimiento 
   y Calificaciones).
   Contiene datos esenciales: usuario, contraseña, rol, nombre, apellido, correo, etc.

Configuración (Entity)
Define preferencias del usuario respecto a notificaciones. Es Entity porque tiene identidad propia (id) y puede cambiar sin perder esa identidad.

ListaSeguimiento (Aggregate Root)
Permite al usuario crear y gestionar listas de destinos turísticos. Es Aggregate Root porque agrupa destinos y gestiona notificaciones sobre cambios.

Notificación (Aggregate Root)
Representa los mensajes enviados al usuario (p. ej., sobre cambios en la lista). Es raíz de agregado porque puede existir independientemente y se gestiona como unidad completa.

NotificacionService (Service)
Lógica de dominio encargada de enviar notificaciones. No pertenece a ninguna entidad, por lo que se modela como Service.

IClienteRepository, IListaSeguimientoRepository, INotificacionRepository (Repository)
Contratos para abstraer la persistencia de los agregados del bounded context (Cuenta, ListaSeguimiento, Notificación).