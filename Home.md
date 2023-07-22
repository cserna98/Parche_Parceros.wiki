# Requisitos y Objetivos del Proyecto:

El objetivo del proyecto es desarrollar una aplicación que permita llevar un control de los gastos compartidos entre amigos en una salida conjunta, como un viaje o una actividad recreativa. La aplicación se enfocará en calcular y distribuir de manera equitativa los gastos incurridos por cada persona durante el evento. Por ejemplo, si un grupo de amigos va de camping y algunos compran diferentes bienes necesarios para la actividad, al finalizar, la aplicación realizará los cálculos necesarios para determinar cuánto gastó cada individuo y cuánto debe pagar o recibir en función de la división acordada previamente (partes iguales o proporciones convenidas).

# Arquitectura y Diseño:
El backend del proyecto contará con tres entidades principales: "Parche," "Item," y "Asistente."

Parche: Representa una salida específica, por ejemplo, "camping en la montaña," y contendrá información como el nombre del evento, la fecha, los días de duración y el gasto total incurrido por todo el grupo.

Item: Hace referencia a los artículos o conceptos en los cuales los asistentes hicieron gastos durante el evento. Esta entidad incluirá detalles como el nombre del artículo, una descripción, el día en que se adquirió, una imagen (opcional), el costo del artículo, el ID del Parche al que pertenece y el ID del Asistente que hizo la compra.

Asistente: Representa a cada una de las personas que participaron en el evento y tendrán gastos compartidos. Esta entidad contendrá información como el nombre del asistente, el gasto individual realizado, la deuda pendiente o el monto a recibir (según los cálculos realizados), el ID del Parche al que pertenece y los días de participación en el evento.

## La estructura prevista para las tablas de la base de datos es la siguiente:

### Tabla "Parche":
id (Identificador único)
Nombre (Nombre del Parche, por ejemplo, "Camping en la montaña")
Fecha (Fecha del evento)
Dias (Cantidad de días que durará el evento)
Gasto_Total (Monto total de gastos para el Parche)

### Tabla "Item":
id (Identificador único)
Item name (Nombre del artículo)
Descripcion (Descripción del artículo, opcional)
Dia (Día en que se adquirió el artículo)
Img (Imagen del artículo, opcional)
costo (Costo del artículo)
ParcheId (ID del Parche al que pertenece el artículo)
AsistnteId (ID del Asistente que realizó la compra)

### Tabla "Asistente":
id (Identificador único)
Name (Nombre del Asistente)
Gasto (Gasto individual del Asistente)
Debe (Deuda pendiente o monto a recibir según los cálculos)
ParcheId (ID del Parche al que pertenece el Asistente)
Dias (Días en los que participará el Asistente en el evento)


# 3. Tecnologías Utilizadas:
La aplicación será desarrollada como una aplicación móvil, con el backend implementado utilizando Spring Boot y la base de datos gestionada con MySQL. El frontend se construirá utilizando React Native, lo que permitirá el desarrollo de aplicaciones nativas tanto para iOS como para Android.




