# Casos de Uso


==Modulo 4==
Este módulo se encarga de la gestión de las compañías.

{|
!Caso de Uso
|TGE_CU_4_1 Crear Compañía
|-
!Precondición
|*Conexión de red.
*Inicio de sesión en el sistema.
|-
!Condición Final de Éxito
|Registro de la compañía en la base de datos.	
|-
!Condición Final de Fallo
|No se registra la compañía.
|-
!Actor Primario
|
*Administrador, Gerente.
|-
!Disparador 
|Seleccionar la opción “Compañías” → ”Registrar Compañía”. 
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El usuario selecciona la opción “Compañías”→”Registrar Compañía”. 
#El sistema despliega un formulario para el ingreso de datos de la compañía.
#El usuario ingresa exitosamente datos validos de la compañía a crear.
#El sistema notifica que el registro fue exitoso
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
No existen extensiones para este caso de uso

|-
|}





{|
!Caso de Uso 
|TGE_CU_4_2 Modificar Compañia
|-
!Precondición
|*Conexión de red.
*La compañía a modificar debe estar registrada en el sistema.

|-

!Condición Final de Éxito
|Registro de los nuevos datos de la compañía en la base de datos.
|-
!Condición Final de Fallo
|No se modifican los datos de la compañia.
|-
!Actor Primario
|*Usuario
*Administrador, Gerente.
|-
!Disparador 
|Seleccionar la opción “Compañías”→”Modificar Compañía”. 

|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El usuario Selecciona la opción “Compañías”→”Modificar Compañía”.
#El sistema despliega una lista con las compañías registradas.
#El usuario selecciona la compañía a modificar.
#El sistema despliega un formulario para la modificación de datos de la compañía.
#El sistema notifica que la modificación fue exitosa. 
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
No existen extensiones para este caso de uso

|-
|}
{|
!Caso de Uso 
|TGE_CU_4_3 Consultar Compañía 
|-
!Precondición
|*Conexión de red. 
*La compañía a consultar debe estar registrada en el sistema.
|-
!Condición Final de Éxito
|Visualización de la/las compañía/s.
|-
!Condición Final de Fallo
|No se muestran los datos de la compañía
|-
!Actor Primario
|
*Administrador, Gerente, Director, Programador.
|-
!Disparador 
|Seleccionar la opción “Compañías”→”Consultar Compañía”.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El usuario selecciona la opción “Compañías”→”Consultar Compañía”.
#El sistema despliega una lista con las compañías registradas.
#El usuario selecciona la compañía a consultar.4.El sistema muestra los datos de la compañía. 
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
No existen extensiones para este caso de uso
|-
|}



{|
!Caso de Uso 
|TGE_CU_4_4   Habilitar/Inhabilitar Compañia
|-
!Precondición
|*Conexión de red. 
*La compañía a habilitar/inhabilitar debe estar registrada en el sistema.  
|-
!Condición Final de Éxito
|Cambio de status de la compañía seleccionada 
|-
!Condición Final de Fallo
|No se modifican los datos de la compañía
|-
!Actor Primario
|
*Administrador, Gerente.
|-
!Disparador 
| Seleccionar la opción “Compañías”→”Status de compañías”.

|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
#El usuario selecciona la opción “Compañías”→”Status de Compañías”.
#El sistema despliega una lista con las compañías registradas.
#El usuario selecciona la compañía a modificar su status.
#El sistema despliega las opciones para habilitar o inhabilitar la compañía.
#El sistema notifica que la modificación fue exitosa.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
No existen extensiones para este caso de uso.
|-
|}

# Diagramas de Caso de Uso

##Modulo 2
###Usuarios y Roles
[ ![Diagrama de Caso de Uso Modulo 2] (http://i.imgur.com/WKWsDWV.png?1) ](http://i.imgur.com/WKWsDWV.png?1)

##Modulo 4
###Gestión de compañías
[ ![Diagrama de Caso de Uso Modulo 4](http://imgur.com/182lZ9F.jpg) ](http://imgur.com/182lZ9F.jpg) 

##Modulo 7
###Gestión de Proyecto
[ ![Diagrama de Caso de Uso Modulo 7](http://imgur.com/bHu78mP.png) ](http://imgur.com/bHu78mP.png) 

[ ![Diagrama de Caso de Uso Modulo 7](http://imgur.com/8jQhPGM.png) ](http://imgur.com/8jQhPGM.png) 

[ ![Diagrama de Caso de Uso Modulo 7](http://imgur.com/qu4jlPE.png) ](http://imgur.com/qu4jlPE.png) 

##Modulo 8
###Gestión de Facturas por Proyecto
[ ![Diagrama de Caso de Uso Modulo 8](http://imgur.com/lTBM6cv.png) ](http://imgur.com/lTBM6cv.png)

##Modulo 9
##Gestión de Pagos
![http://i.imgur.com/08SubAt.png](http://i.imgur.com/08SubAt.png)
