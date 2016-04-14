__NOTOC__
=Especificación de Estándares=

En el sistema Tangerine se ha definido un estándar para el ID de los requerimientos y los Casos de uso que es el siguiente : 

'''Requerimientos: '''

Siglas del Proyecto_RF_Número de Módulo_Número de Requerimiento

'''Requerimientos no funcionales:'''

Siglas del Proyecto_RNF_Número de Requerimiento

'''Casos de Uso:'''

Siglas del Proyecto_CU_Número de Módulo_Número de Requerimiento Asociado_Número Caso de Uso


=Requerimientos Funcionales=

A continuación se describen los requerimientos Funcionales asociados al proyecto Totem, divididos por Módulos de funcionalidades.

==Modulo 1==
===Módulo de ingreso, seguridad y Dashboard inicial===
Este módulo se encarga.........

{|
!ID Requerimiento
|TGE_RF_1_1
|-
!Requerimiento
|El sistema deberá permitir el inicio de sesión, pidiendo a los usuarios el Username y la contraseña.
|-
!Prioridad del Requerimiento
|Alta
|}



==Modulo 2==
===Módulo de usuarios y roles===
Este módulo se encarga .....

{|
!ID Requerimiento
|TGE_RF_2_1
|-
!Requerimiento
|El sistema deberá permitir al administrador agregar, los datos a manejar son:
* RIF.
* Razón Social.
* País.
* Estado.
* Dirección.
* Código Postal.
* Teléfono.
|-
!Prioridad del Requerimiento
|Alta
|}


==Modulo 3==
===Módulo para la gestión de leads (clientes potenciales)===
Este módulo se encarga .......

{|
!ID Requerimiento
|TGE_RF_3_1
|-
!Requerimiento
|El sistema deberá permitir la asignación al  proyecto él o los empleados involucrados del cliente.
|-
!Prioridad del Requerimiento
|Alta
|}


==Modulo 4==
=== Módulo para la gestión de compañías.===
Este módulo se encarga.....

{|
!ID Requerimiento
|TGE_RF_4_1
|-
!Requerimiento
|El sistema deberá permitir al administrador crear proyectos los cuales tedran los siguientes datos:
código del proyecto: ''<nowiki><iniciales de las palabras del nombre del proyecto>_<identificador numérico en secuencia></nowiki>'' (El código de proyecto podrá ser editado por el administrador del proyecto). Nombre del proyecto, estado del proyecto (activo, inactivo), una breve descripción de lo que consiste el proyecto y por ultimo el costo del proyecto.
|-
!Prioridad del Requerimiento
|Alta
|}


=Modulo 5=
==Módulo para la gestión de contactos x compañías o por leads==
Este módulo se encarga .........
{|
!ID Requerimiento
|TGE_RF_5_1
|-
!Requerimiento
|El sistema deberá permitir agregar, modificar y eliminar requerimientos, solo cuando valide que el proyecto se encuentra activo.
|-
!Prioridad del Requerimiento
|Alta
|}



==Módulo 6==
===Módulo para la gestion de propuestas por compañias.===
Este módulo se encarga de la gestión de todo lo relacionado con las propuestas de la compañía.

{|
!ID Requerimiento
|TGE_RF_6_1
|-
!Requerimiento
|El sistema deberá permitir la creación de los los casos de uso de un proyecto siempre que estén relacionados en al menos a un requerimiento. Los datos a manejar serán:
* Nombre de caso de uso.
* Precondición.
* Condición final de éxito.
* Condición final de fallo.
* Actor Primario.
* Disparador.
* Escenario principal de éxito.
* Extensiones.
|-
!Prioridad del Requerimiento
|Alta
|}

{|
!ID Requerimiento
|TGE_RF_6_2
|-
!Requerimiento
|El sistema deberá permitir la actualización de los campos de los casos de uso así como los requerimientos asociados a este siempre que el caso de uso esté relacionado en al menos a un requerimiento. 
|-
!Prioridad del Requerimiento
|Alta
|}

{|
!ID Requerimiento
|TGE_RF_6_3
|-
!Requerimiento
|El sistema deberá permitir la eliminación de los casos de uso de un proyecto.
|-
!Prioridad del Requerimiento
|Alta
|}

{|
!ID Requerimiento
|TGE_RF_6_4
|-
!Requerimiento
|El sistema deberá mostrar la información de los casos de uso en una plantilla única.
|-
!Prioridad del Requerimiento
|Alta
|}

{|
!ID Requerimiento
|TGE_RF_6_5
|-
!Requerimiento
|El sistema deberá permitir al usuario o administrador consultar los casos de uso clasificados por actor.
|-
!Prioridad del Requerimiento
|Alta
|}

{|
!ID Requerimiento
|TGE_RF_6_6
|-
!Requerimiento
|El sistema deberá permitir al usuario o administrador consultar los casos de uso ordenados por ID.
|-
!Prioridad del Requerimiento
|Alta
|}

==Modulo 7==
===Modulo para la gestion de proyectos por compañias===
Este módulo se encarga de .....

{|
!ID Requerimiento
|TGE_RF_7_1
|-
!Requerimiento
|El sistema deberá permitir el registro de nuevos usuarios, almacenando la siguiente información por usuario : username, clave, nombre y apellido del usuario, cargo del usuario dentro de la empresa, correo electrónico, pregunta y respuesta de seguridad.
|-
!Prioridad del Requerimiento
|Alta
|}

==Modulo 8==
===Módulo para la gestión de facturas por proyectos===
El presente módulo se encarga de .....

{|
!ID Requerimiento
|TGE_RF_8_1
|-
!Requerimiento
|El sistema deberá permitir al usuario crear minutas para los proyectos que se encuentren activos, con la
siguiente información:
*Proyecto al cual la minuta esta asociada.
*Fecha y hora de la minuta.
*Motivo de la reunión.
*Participante (Se almacenara si asistieron o no, correo electrónico y compañía).
*Puntos tratados y el nivel de desarrollo de los mismos.
*Observaciones.
*Acuerdos y sus responsables.
*Compromisos y fecha de cumplimiento de los mismos.
|-
!Prioridad del Requerimiento
|Alta
|}

==Modulo 9==
===Módulo para la gestión de pagos por facturas===
El presente módulo se encarga de .....

{|
!ID Requerimiento
|TGE_RF_9_1
|-
!Requerimiento
|El sistema deberá permitir al usuario crear minutas para los proyectos que se encuentren activos, con la
siguiente información:
*Proyecto al cual la minuta esta asociada.
*Fecha y hora de la minuta.
*Motivo de la reunión.
*Participante (Se almacenara si asistieron o no, correo electrónico y compañía).
*Puntos tratados y el nivel de desarrollo de los mismos.
*Observaciones.
*Acuerdos y sus responsables.
*Compromisos y fecha de cumplimiento de los mismos.
|-
!Prioridad del Requerimiento
|Alta
|}

==Modulo 10==
===Módulo para la gestión de empleados (cargos, pagos, vacaciones)===
El presente módulo se encarga de .....

{|
!ID Requerimiento
|TGE_RF_10_1
|-
!Requerimiento
|El sistema deberá permitir al usuario crear minutas para los proyectos que se encuentren activos, con la
siguiente información:
*Proyecto al cual la minuta esta asociada.
*Fecha y hora de la minuta.
*Motivo de la reunión.
*Participante (Se almacenara si asistieron o no, correo electrónico y compañía).
*Puntos tratados y el nivel de desarrollo de los mismos.
*Observaciones.
*Acuerdos y sus responsables.
*Compromisos y fecha de cumplimiento de los mismos.
|-
!Prioridad del Requerimiento
|Alta
|}
