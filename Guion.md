# Tabla de Contenido

- [Descripción de Entrega o Cambio](#descripción-de-entrega-o-cambio)
  - [Glosario](#glosario)
  - [Prerrequisitos](#prerrequisitos)
  - [Configuración de Objetos MQ](#configuración-de-objetos-mq)
  - [Configuración Base de Datos](#configuración-base-de-datos)
  - [Despliegue de Componente de Configuración en WSRR](#despliegue-de-componente-de-configuración-en-wsrr)
  - [Despliegue de los Componentes de la Solución](#despliegue-de-los-componentes-de-la-solución)
  - [Configuración Consumo de Servicios REST](#configuración-consumo-de-servicios-rest)
- [DESCRIPCIÓN DEL PROCEDIMIENTO DE REVERSO](#descripción-del-procedimiento-de-reverso)
  - [Restauración de los Componentes de la Solución](#restauración-de-los-componentes-de-la-solución)
  - [Restauración de Objetos MQ](#restauración-de-objetos-mq)
  - [Restauración Base de Datos](#restauración-base-de-datos)
  - [Restauración de Componente de Configuración en WSRR](#restauración-de-componente-de-configuración-en-wsrr)

## Descripción de Entrega o Cambio

Guión de montaje para el paso entre ambientes del Banco Popular para el requerimiento que corresponde a los servicios de SrvIndividualAccountCreationSoap_Fcd:

Servicio encargado para la Creación de una cuenta individual a través del canal de PB y BM

## Glosario

NOTA: Para la correcta ejecución de los comandos que hacen parte del guión de montaje y sus anexos, se debe realizar el reemplazo de las siguientes palabras clave con el valor adecuado para cada ambiente:

BROKERNAME: Reemplazar por el nombre de la instancia de IBM Integration Bus creada para el ambiente donde se ejecutarán los comandos.

GRUPOEJECUCION: Reemplazar por el nombre del grupo de ejecución donde se desplegaran las aplicaciones.

WSRRURL: Reemplazar por la URL del ambiente de WSRR donde se realizará el despliegue.

WSRRUSER: Reemplazar por nombre de usuario usado para conectarse a WSRR.

QMNAME: Reemplazar por el nombre el Queue Manager creada para el ambiente donde se ejecutarán los comandos.

DBUSER: Reemplazar por el nombre de usuario usado para conectarse a la base de datos.

FOLDERPATH: Reemplazar por la ruta base donde reposa la documentación, scripts y fuentes ubicada en el directorio de SVN: 


## Prerrequisitos

Para el montaje de los servicios de SrvIndividualAccountCreationSoap_Fcd que cubren los escenarios descritos en el numeral *2. Descripción de entrega o cambio*, es necesario tener desplegados previamente los componentes comunes descritos a continuación:

|**Componente**|**Descripción**|**Ruta del Guion de instalación**|**Servidor de Integración en el cual desplegar**|
| :-: | :-: | :-: | :-: |
|<p>GlobalCacheJava</p><p>GlobalCache</p>|Librerías comunes de la nueva arquitectura|svn://10.200.156.33/REPOSITORIO_SISTEMAS_INTEGRACION/BUS/PRODUCCION/DESPLIEGUES/DESPLIEGUES_PR/BUS/Commons/GlobalCacheJava| BPOPCLIENTESOFIA |
|Commons|Librerías comunes de la nueva arquitectura|svn://10.200.156.33/REPOSITORIO_SISTEMAS_INTEGRACION/BUS/PRODUCCION/DESPLIEGUES/DESPLIEGUES_PR/BUS/Commons/Commons| BPOPCLIENTESOFIA |


- Cada archivo .bar generado se debe configurar con 25 instancias adicionales.
- Para realizar la instalación se debe validar que el directorio donde se requieran colocar los archivos ejecutables, tenga permisos de ejecución del usuario mqsi.
- El componente se debe desplegar en el grupo de ejecución: BPOPCLIENTESOFIA


## Configuración de Objetos MQ

Utilizando una herramienta de transferencia de archivos remota (p.e: WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar los scripts de configuración de objetos MQ: 

MQ-SrvIndividualAccountCreationSoap_Fcd.mq y Verify\_MQ-SrvIndividualAccountCreationSoap_Fcd.mq que se encuentran en el directorio */FOLDERPATH/MQ*.

1. Utilizando la consolaSSH (Putty) asignar permisos (775) sobre los scripts en el servidor.
1. Utilizando la consolaSSH (Putty) ejecutar los siguientes comandos como usuario mqsi:

runmqsc QMNAME  < /FOLDERPATH/MQ-SrvIndividualAccountCreationSoap_Fcd.mq |tee MQ-SrvIndividualAccountCreationSoap_Fcd.log

runmqsc QMNAME  < /FOLDERPATH/Verify\_MQ-SrvIndividualAccountCreationSoap_Fcd.mq |tee Verify\_MQ-SrvIndividualAccountCreationSoap_Fcd.log

1. Verificar que los dos scripts no generen errores.
1. Descargar los archivos MQ-SrvIndividualAccountCreationSoap_Fcd.log y Verify\_MQ-SrvIndividualAccountCreationSoap_Fcd.log que se generan en el punto 2 como soporte de evidencias del despliegue.

## Configuración Base de Datos

N/A

## Despliegue de Componente de Configuración en WSRR

Ingresar a *WSRRURL* con *WSRRUSER* y cargar el documento XML en la opción de Documentos XML en WSRR.

Cargar o realizar upload de los archivos de configuración ubicados en la ruta */FOLDERPATH/Config* y completar la información solicitada con los siguientes datos:

|**Name**|IndividualAccountCreate.xml|
| - | - |
|**Description**|Servicio Encargado de Creación de una cuenta individual a través del canal de PB y BM|
|**Namespace**|N/A|
|**Version**|1\.0|

## Despliegue de los Componentes de la Solución

*(configuración bar en propiedades que lo requiera)*

Utilizando una herramienta de transferencia de archivos remota (Ej, WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar el archivo de despliegue *SrvIndividualAccountCreationSoap_Fcd.bar* que se encuentran en el directorio */FOLDERPATH/BAR*.

Utilizando la consolaSSH (Putty)  asignar permisos (775) sobre cada archivo de despliegue en el servidor.

Utilizando la consola SSH (Putty) ejecutar los siguientes comandos como usuario mqsi: 

mqsideploy *BROKERNAME* -e *GRUPOEJECUCION* -a /FOLDERPATH/SrvIndividualAccountCreationSoap_Fcd.bar -w 200 | tee BAR\_SrvIndividualAccountCreationSoap_Fcd.log

Descargar los archivos *BAR\_SrvIndividualAccountCreationSoap_Fcd.log* y que se generan como soporte de evidencias.

## Configuración Consumo de Servicios REST

N/A

# DESCRIPCIÓN DEL PROCEDIMIENTO DE REVERSO

## Restauración de los Componentes de la Solución

Utilizando la consola SSH (Putty) ejecutar los siguientes comandos como usuario mqsi: 

mqsideploy *BROKERNAME*  -e  *GRUPOEJECUCION* -d SrvIndividualAccountCreationSoap_Fcd -w 200 | tee BAR\_REVERSE\_SrvIndividualAccountCreationSoap_Fcd.log

Descargar los archivos BAR\_REVERSE\_SrvIndividualAccountCreationSoap_Fcd.log que se generan como soporte de evidencia.

## Restauración de Objetos MQ

Utilizando una herramienta de transferencia de archivos remota (Ej, WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar los scripts de configuración de objetos MQ: Reverse\_MQ-SrvIndividualAccountCreationSoap_Fcd.mq y Verify\_MQ-SrvIndividualAccountCreationSoap_Fcd.mq que se encuentran en el directorio */FOLDERPATH/MQ*.

1. Utilizando la consolaSSH (Putty) asignar permisos (775) sobre los scripts en el servidor.
1. Utilizando la consolaSSH (Putty) ejecutar los siguientes comandos como usuario mqsi:

runmqsc QMNAME  < /FOLDERPATH/Reverse\_MQ-SrvIndividualAccountCreationSoap_Fcd.mq |tee Reverse\_MQ-SrvIndividualAccountCreationSoap_Fcd.log

runmqsc QMNAME  < /FOLDERPATH/Verify\_MQ-SrvIndividualAccountCreationSoap_Fcd.mq |tee Verify\_MQ-SrvIndividualAccountCreationSoap_Fcd.log

1. Verificar que los dos scripts no generen errores.
1. Descargar los archivos Reverse\_MQ-SrvIndividualAccountCreationSoap_Fcd.log y Verify\_MQ-SrvIndividualAccountCreationSoap_Fcd.log que se generan en el punto 2 como soporte de evidencias del despliegue.

## Restauración Base de Datos

N/A

## Restauración de Componente de Configuración en WSRR

Ingresar a *WSRRURL* con *WSRRUSER* y buscar los documentos XML en la opción de Documentos XML en WSRR.

Eliminar los siguientes archivos de tipo XML y con versión 1.0: IndividualAccountCreate.xml
