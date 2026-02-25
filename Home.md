# Servicio

### SrvUpdateContactAccountASTFcdRest

## Funcionalidad

La fachada **SrvUpdateContactAccountASTFcdRest** expone el servicio REST **SrvUpdateContactAccountAST**, el cual permite la modificación de un contacto en la agenda de AST para Transferencias y Transferencias sin inscripción. Su función principal es **recibir las peticiones provenientes del canal ADL**, validar los encabezados de negocio, registrar la trazabilidad y **enrutar la solicitud hacia el servicio atómico `SrvUpdateContactAccountAST`** dentro del bus de integración. Asimismo, gestiona las respuestas del backend **AST**, normalizando el formato al modelo canónico **AVAL REST JSON** antes de devolver la respuesta al consumidor.

## Contrato de exposición

SrvUpdateContactAccountAST.yaml

## Protocolo

JSON/HTTPS

## Repositorios servicios atómicos de la funcionalidad:

[iib-srv-SrvUpdateContactAccountAST-middleware-esql/wiki](https://github.com/BancoPopular/iib-srv-SrvUpdateContactAccountAST-middleware-esql/wiki)

## Fecha de Elaboración

29/01/2026