# Casos de Uso
##Modulo 1
##Modulo 2
##Modulo 3
##Modulo 4
==Modulo 5==
=== Módulo para la gestión de contactos. ===
Este módulo se encarga de la gestión de contactos de compañías y clientes potenciales

{|
!Caso de Uso
|TGE_CU_5_1 Crear Contacto
|-
!Precondición
|
*Debe estar creada la empresa a la que se va a agregar el contacto.

|-
!Condición Final de Éxito
|El contacto se crea y se guarda. 
|-
!Condición Final de Fallo
|No se crea el nuevo contacto
|-
!Actor Primario
|
*Administrador
*Usuario
|-
!Disparador 
|Seleccionar el botón Nuevo Contacto en la ventana de Consultar Contacto
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El sistema muestra los campos a llenar.
# El usuario introduce los valores y presiona el botón Agregar.
# El sistema valida los datos introducidos.
# El sistema muestra un mensaje de confirmación.

|-
!colspan="2"|Extensiones
|-
|colspan="2"|
1-A. El usuario presiona el botón Cancelar, el caso de uso termina

3-A. El usuario no introduce un campo obligatorio.
:A1. Se despliega un mensaje de error.
:A2. Vuelve al paso 2.
3-B. El usuario introduce un valor incorrecto
:B1. Se despliega un mensaje de error.
:B2. Vuelve al paso 2.

|-
|}
##Modulo 6
##Modulo 7
##Modulo 8
##Modulo 9
# Diagramas de Caso de Uso

##Modulo 2
###Usuarios y Roles
[ ![Diagrama de Caso de Uso Modulo 2] (http://i.imgur.com/WKWsDWV.png?1) ](http://i.imgur.com/WKWsDWV.png?1)

##Modulo 3
###Clientes Potenciales 
[ ![Diagrama de Caso de Uso Modulo 3] (http://i.imgur.com/C70YthE.png) ](http://i.imgur.com/C70YthE.png)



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
