<img width="1925" height="600" alt="Class Diagram0" src="https://github.com/user-attachments/assets/6e83fc9b-0204-4907-a947-18e3e2858ca1" />

# Explicación de Clases
* Cuenta (Aggregate Root): 
Representa al usuario del sistema. Es raíz de agregado porque agrupa y gobierna entidades relacionadas (como Configuración, Listas de seguimiento y Calificaciones).
Contiene datos esenciales: usuario, contraseña, rol, nombre, apellido, correo, etc.

* Configuración (Entity)
Define preferencias del usuario respecto a notificaciones. Es Entity porque tiene identidad propia (id) y puede cambiar sin perder esa identidad.

* ListaSeguimiento (Aggregate Root)
Permite al usuario crear y gestionar listas de destinos turísticos. Es Aggregate Root porque agrupa destinos y gestiona notificaciones sobre cambios.

* Notificación (Aggregate Root)
Representa los mensajes enviados al usuario (p. ej., sobre cambios en la lista). Es raíz de agregado porque puede existir independientemente y se gestiona como unidad completa.

* NotificacionService (Service)
Lógica de dominio encargada de enviar notificaciones. No pertenece a ninguna entidad, por lo que se modela como Service.

* IClienteRepository, IListaSeguimientoRepository, INotificacionRepository (Repository)
Contratos para abstraer la persistencia de los agregados del bounded context (Cuenta, ListaSeguimiento, Notificación).

* PuntoTuristico (Aggregate Root)
Núcleo del dominio turístico. Tiene identidad propia y contiene datos como nombre, coordenadas, población y fecha de actualización.
Es raíz de agregado porque puede tener asociadas entidades (Calificaciones, Ciudad).

* Calificación (Entity)
Representa la evaluación que un usuario hace sobre un destino (puntaje, comentario, fecha). Es Entity porque depende del destino y del usuario, pero tiene identidad propia.

* País, Región, Ciudad (Entities)
Ubicaciones jerárquicas de un punto turístico. Se definen como Entities porque se identifican por un id y pueden ser compartidas por distintos destinos turísticos.

* BusquedaDestinoService (Service)
Encapsula la lógica de búsqueda de destinos según nombre, país o región. No tiene estado propio, por eso es Service.

* IPuntoTuristicoRepository (Repository)
Contrato para gestionar persistencia de los destinos turísticos.

# Justificación de diseño

* Aggregate Roots (Cuenta, ListaSeguimiento, Notificación, PuntoTuristico): gobiernan la consistencia de los objetos que contienen, por eso se definieron como raíces.

* Entities (Calificación, Configuración, Ciudad, Región, País): tienen identidad propia, independiente de sus atributos. Por ejemplo, un País no se define solo por su nombre (podría repetirse), sino por su id único.

* No hay Value Objects: porque en este diseño se privilegió la identidad (ej: nombre de país se podría haber modelado como Value Object, pero se decidió usar Entity ya que un país puede tener relaciones propias y necesita identidad).

* Services: se usan cuando la lógica no encaja dentro de una entidad (ej: búsqueda de destinos, envío de notificaciones).

* Repositories: cada Aggregate Root tiene su repositorio para separar lógica de dominio de persistencia.

# Relación entre clases y Bounded Contexts

* Contexto Azul (Usuarios y Seguimiento): gestiona todo lo relacionado con cuentas, preferencias y listas de seguimiento. Se enfoca en la experiencia del usuario.

* Contexto Rojo (Turismo y Calificaciones): modela el dominio de los destinos turísticos y las evaluaciones de los usuarios.