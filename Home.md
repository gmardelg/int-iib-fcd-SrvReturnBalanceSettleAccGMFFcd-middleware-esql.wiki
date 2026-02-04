# Servicio
 
### SrvCreateContactAccountASTFcdRest
 
## Funcionalidad
 
La fachada **SrvCreateContactAccountASTFcdRest** expone el servicio REST **SrvCreateContactAccountAST**, el cual permite la creación de un contacto en la agenda de AST para Transferencias y Transferencias sin inscripción. Su función principal es **recibir las peticiones provenientes del canal ADL**, validar los encabezados de negocio, registrar la trazabilidad y **enrutar la solicitud hacia el servicio atómico `SrvCreateContactAccountAST`** dentro del bus de integración. Asimismo, gestiona las respuestas del backend **AST**, normalizando el formato al modelo canónico **AVAL REST JSON** antes de devolver la respuesta al consumidor.
 
## Contrato de exposición
 
SrvCreateContactAccountAST.yaml
 
## Protocolo
 
JSON/HTTPS
 
## Repositorios servicios atómicos de la funcionalidad:
 
[iib-srv-SrvCreateContactAccountAST-middleware-esql](https://github.com/BancoPopular/iib-srv-SrvCreateContactAccountAST-middleware-esql)
 
## Fecha de Elaboración
 
05/01/2026