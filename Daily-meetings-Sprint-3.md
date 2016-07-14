![Hasta acá llegamos con el desarrollo de CouchInn. Itt se lo agradece](https://github.com/marcos09/CouchInn/blob/master/images/couchinn.png)

# Primera reunión
## Fecha 01/07/2016 11:00hs

Se planificó el tercer y último sprint. 

Se realizó la puntuación de las siguientes Historias: - Aceptar una solicitud de un couch (8) - Rechazar una solicitud (3) - Ver hospedajes donde me quedé (5) - Conocer solicitudes aceptadas (8) - Puntuar couch (3) - Conocer la puntuación de un couch (2) - Puntuar a un visitante (3) - Conocer la puntuación de un usuario (2) - Hacer una pregunta sobre un couch (5) - Responder una pregunta (8) - Ver mis hospedajes (5) - Conocer las ganancias entre dos fechas (8)

# Segunda reunión
## Fecha 02/07/2016 20:00hs

Se comenzó a trabajar sobre las historias asignadas para el sprint. Además, se comenzó la modificación de historias anteriores para darle más sentido a la nueva funcionalidad.

Comienzo de _Ver hospedajes donde me quedé._

# Tercera reunión
## Fecha 03/07/2016 20:00hs

Se comenzó a desarrollar las _Preguntas para un couch_. Resta ver cómo se asigna a cada pregunta su respuesta con un único mensaje. 
Además, se continúan modificando historias anteriores.

# Cuarta reunión
## Fecha 04/07/2016 17:00hs

Se logró realizar el reporte de _Solicitudes aceptadas entre dos fechas_ para el dueño del sistema. En la misma se muestra el couch, los usuarios involucrados (dueño del couch y el usuario que solicitó la reserva) y la fecha de la misma, desde que fecha fue solicitado hasta la fecha fin de reserva. 

Además se comenzó _Aceptar una solicitud de un couch_ y _Rechazar una solicitud de hospedaje_.

# Quinta reunión
## Fecha 05/07/2016 18:25hs

Se comenzó con el desarrollo de _Ver mis hospedajes_. Resta agregar la opción publicar para los couchs que se encuentren despublicados para completar la funcionalidad de la misma. 

Además se comenzó a desarrollar _Responder una pregunta sobre un couch disponible_.
 
# Sexta reunión
## Fecha 06/07/2016 9:30hs

Se nos notificó a cerca de cambios realizados para el reporte de _Solicitudes aceptadas entre dos fechas_. Deberá mostrar 
las reservas que se les dio ACEPTAR en ese rango de fechas. Es decir que se debe guardar en la base la fecha en la que se acepta la reserva para poder realizar correctamente el reporte. 

Se comenzó las modificaciones correctas para dicha historia.

# Séptima reunión
## Fecha 07/07/2016 17:20hs

Se comenzó a realizar _Puntuar un couch_, _Puntuar un visitante_, _Conocer la puntuación de un couch_, _Conocer la puntuación de otro usuario_.   

# Octava reunión
## Fecha 08/07/2016 17:04hs

Se completó _Aceptar una solicitud de un couch:_ se podrá aceptar una solicitud que cumpla con una capacidad menor o igual a la capacidad máxima y con disponibilidad en las fechas que se solicitó.

Se comenzó con el desarrollo de _Conocer las ganancias entre dos fechas_.

# Novena reunión
## Fecha 08/07/2016 20:10hs

Se completó _Rechazar una solicitud de un couch:_ la solicitud será rechazada por decisión del dueño del couch, como así también cuando se acepte una solicitud dentro del rango de fechas solicitado y el couch deje de estar disponible para reservas. 

Se finalizó _Ver mis couchs_ se puede visualizar todos los couchs que le pertenezcan a un usuario. Ya sea publicado, o despublicado. Los couchs que tengan estado despublicado tendrán la opción "Publicar". Todos podrán acceder a "Ver detalles".

# Décima reunión
## Fecha 09/07/2016 16:20hs

Se arreglaron detalles de la historia _Ver hospedajes donde me quedé_ dando fin a la misma. En la vista es posible visualizar los couchs donde se alojó el usuario, con la opción "ver detalles" y "puntuar couch".

Se terminó de realizar _Conocer solicitudes aceptadas_, el admin podrá tener un registro activo sobre todas las solicitudes que hayan sido aceptadas. Cuenta con la búsqueda entre dos fechas y tener una vista de las solicitudes acotadas a dicho rango.

Se finalizó _Conocer las ganancias entre dos fechas_, en esta vista el admin podrá visualizar de manera clara información acerca de las ganancias. Info visible: **fecha de pago**, **Número de tarjeta**, **Usuario**, **Monto abonado**.
También estará visible el **Total de ganancias**. En todo momento se podrá optar por una búsqueda acotada entre dos fechas. 

# Décima primera reunión
## Fecha 09/07/2016 20:05hs

Se finalizó _Hacer una pregunta sobre un couch_ y _Responder una pregunta_. Podrán hacer una pregunta los usuarios sobre los couchs que no hayan sido publicados por ellos. Las respuestas serán UNICAS y solamente tiene el derecho de responder el dueño del couch. 

# Décima segunda reunión
## Fecha 10/07/2016 21:30hs

Se terminaron de desarrollar las historias _Puntuar un couch_, _Puntuar un usuario_, _Conocer la puntuación de un couch_, _Conocer la puntuación de un usuario_. Las puntuaciones a couch y usuarios estarán activas para los couchs donde un usuario se haya alojado, una vez finalizada la estadía. El mismo podrá puntuar al couch, o el couch puntuar a un usuario. **Ambos son opcionales**.

Las puntuaciones de cada couch estarán visibles en los detalles. No se verá cada puntuación, sino que un promedio de los puntajes obtenidos. Mientras que las puntuaciones de los usuarios serán utilizadas de referencia en la vista de "Mis Reservas". 

# Décima tercera reunión
## Fecha 11/07/2016 11:00hs

Se nos informó acerca de cambios a realizar para la historia de _"Mis Reservas"_ en la misma una vez aceptada una reserva no se deberá poder realizar más nada. Exponiendo los datos de contacto de quién solicitó el couch. 

Se comenzó a trabajar sobre los cambios, a demás de pulir detalles en las historias _Puntuar un couch_ y _Conocer puntuación de un usuario_ y _Conocer las ganancias entre dos fechas_.

# Décima cuarta reunión
## Fecha 12/07/2016 20:00hs

Se comenzó a desarrollar _Ver mis solicitudes aceptadas_ donde se listarán todos los couchs que hayan aceptado la reserva entre ciertas fechas y junto a la información del couch será visible la información de contacto del dueño del couch. 

# Décima quinta reunión
## Fecha 13/07/2016 17:10hs

Se finalizó _"Mis reservas"_, luego de un arduo trabajo de modificación. Las reservas `aceptadas` solamente podrán ser *canceladas*, y será posible visualizar los datos de contacto de los usuarios, una vez cancelada la reserva no se dispondrá de acciones a realizar. Las reservas `pendientes` podrán ser *aceptadas* o *rechazadas*. Las reservas que hayan sido `rechazadas automáticamente por superposición de fechas` una vez que esté disponible la fecha podrán ser *aceptadas*. Mientras que las `reservas rechazadas por decisión propia` no tendrán acciones disponibles. 

Se trabajó sobre _Puntuar un couch_ para que sea posible puntuar de todas maneras un couch en el que me alojé más de una vez. 

# Décima sexta reunión
## Fecha 13/07/2016 20:00hs

Se modificaron los headers correspondientes para los usuarios premium, free y admin. Se simplificó el acceso a las vistas asignadas al tercer y último sprint. 

Se desarrolló _Conocer mis solicitudes_: listado de las reservas que realizó un usuario. Será posible visualizar las solicitudes PENDIENTES, ACEPTADAS (con el plus de _Ver datos de contacto_), RECHAZADAS y PUNTUADAS.

![](https://github.com/marcos09/CouchInn/blob/master/images/itt.jpg) 
> Gracias por confiar en Itt.

