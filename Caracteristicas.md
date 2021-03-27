# Características proyecto

* Integración o planificación de actividades
* Comunicaciones
* Gestión del equipo de trabajo
* Cubrir las necesidades con material requerido
* Control de versiones
* Planificación de tareas en proyecto
* Control de recursos asociados al proyecto

## Descripción

Aplicacion MVC en lenguaje C# en .Net framework con los siguentes análisis y requerimientos del cliente Carniceria 'Los olimpos'.

## Documentación

Se hizo uso de diagramas y diccionario de datos:

Campos Obligatorios *

1. ### Tabla Categorías:
|           Nombre         	|     Tamaño    	|     Tipo de Dato    	|                Descripción               	|
|:------------------------:	|:-------------:	|:-------------------:	|:----------------------------------------:	|
|        id_categoria      	|               	|          Int        	|     Llave   primaria autoincremetable    	|
|     descrip_categoria    	|       30      	|        Varchar      	|       Descripción   de la categoría*     	|			

2. ### Tabla proveedores:
|           Nombre          	|     Tamaño    	|     Tipo de Dato    	|                Descripción               	|
|:-------------------------:	|:-------------:	|:-------------------:	|:----------------------------------------:	|
|        id_proveedor       	|               	|          Int        	|     Llave   primaria autoincremetable    	|
|        nit_proveedor      	|       30      	|        Varchar      	|            NIT   del proveedor*          	|
|        nom_proveedor      	|       30      	|        Varchar      	|          Nombre   del proveedor*         	|
|        dir_proveedor      	|       30      	|        Varchar      	|         Direccion   del proveedor*       	|
|     contacto_proveedor    	|       30      	|        Varchar      	|         Contacto   del proveedor*        	|

3. ### Tabla Productos:
|           Nombre          	|     Tamaño    	|     Tipo de Dato    	|                          Descripción                        	|
|:-------------------------:	|:-------------:	|:-------------------:	|:-----------------------------------------------------------:	|
|         id_producto       	|               	|          Int        	|               Llave   primaria autoincremetable             	|
|        nom_producto       	|       30      	|        Varchar      	|                    Nombre   del producto*                   	|
|      cantidad_producto    	|               	|          int        	|                    Cantidad   de producto*                  	|
|       precio_producto     	|               	|        decimal      	|                    Precio   del producto*                   	|
|       oferta_producto     	|        2      	|         Char        	|     Escribir   ‘si o ‘no’ en caso de que este en oferta*    	|
|     categoria_producto    	|               	|          Int        	|          Llave   foránea de categoría del producto*         	|
|     proveedor_producto    	|               	|          Int        	|          Llave   foránea de proveedor del producto*         	|

4. ### Tabla tipo_documentos:
|         Nombre        	|     Tamaño    	|     Tipo de Dato    	|                Descripción               	|
|:---------------------:	|:-------------:	|:-------------------:	|:----------------------------------------:	|
|      id_documento     	|               	|          Int        	|     Llave   primaria autoincremetable    	|
|     tipo_documento    	|       30      	|        Varchar      	|           Tipo   de Documento *          	|

5. ### Tabla clientes:
|          Nombre         	|     Tamaño    	|     Tipo de Dato    	|                        Descripción                       	|
|:-----------------------:	|:-------------:	|:-------------------:	|:--------------------------------------------------------:	|
|        id_cliente       	|               	|          Int        	|             Llave   primaria autoincremetable            	|
|      tipodoc_cliente    	|               	|          int        	|          Llave   foreanea del tipo de docuemento*        	|
|        doc_cliente      	|       30      	|        Varchar      	|                  Documento   del cliente*                	|
|        nom_cliente      	|       30      	|        Varchar      	|                   Nombre   del cliente*                  	|
|       apell_cliente     	|       30      	|        Varchar      	|                  Apellidos   del cliente*                	|
|     contacto_cliente    	|       30      	|        Varchar      	|                   Contacto   del cliente                 	|
|      genero_cliente     	|        1      	|         Char        	|     Escriba   ‘F’ si es Femenino ‘M’ si es Masculino*    	|

6. ### Tabla Ventas:
|           Nombre          	|     Tamaño    	|     Tipo de Dato    	|                  Descripción                 	|
|:-------------------------:	|:-------------:	|:-------------------:	|:--------------------------------------------:	|
|          id_venta         	|               	|          Int        	|       Llave   primaria autoincremetable      	|
|        cliente_venta      	|               	|          Int        	|      Llave   foránea de cliente de venta*    	|
|       producto_venta      	|               	|          Int        	|     Llave   foránea de producto de venta*    	|
|         fecha_venta       	|               	|         Date        	|               Fecha   de venta*              	|
|       cantidad_venta      	|               	|          int        	|               Cantidad   venta*              	|
|     precio_total_venta    	|               	|        decimal      	|          Precio   total de la venta*         	|

