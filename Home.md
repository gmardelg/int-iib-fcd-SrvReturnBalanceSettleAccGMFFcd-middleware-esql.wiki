# Servicio

### SrvFundsTransferSPIOnUsFcdRest

## Funcionalidad

La fachada **SrvFundsTransferSPIOnUsFcdRest** expone el servicio REST **SrvFundsTransferSPIOnUs**, el cual permite realizar transferencias internas On-Us para el Sistema de Pagos de Bajo Valor Inmediatos (SPBVI) o también conocido como Sistema de Pagos Inmediatos (SPI). Su función principal es **recibir las peticiones provenientes del canal ADL**, validar los encabezados de negocio, registrar la trazabilidad y **enrutar la solicitud hacia el servicio atómico `SrvFundsTransferSPIOnUsOrch`** dentro del bus de integración. Asimismo, gestiona las respuestas del backend **Flexcube**, normalizando el formato al modelo canónico **AVAL REST JSON** antes de devolver la respuesta al consumidor.

## Ruta contrato de exposicion

SrvFundsTransferSPIOnUs.yaml

## Protocolo

JSON/HTTPS

## Repositorios servicios atomicos de la funcionalidad

 -[iib-orch-SrvCreditCardPaymentAVALBySofiaOrch-middleware-esql](https://github.com/BancoPopular/iib-orch-SrvCreditCardPaymentAVALBySofiaOrch-middleware-esql.git) <br />
 -[iib-srv-SrvCreditCardPaymentAVALBySofiaR8V4Fiserv-middleware-esql](https://github.com/BancoPopular/iib-srv-SrvCreditCardPaymentAVALBySofiaR8V4Fiserv-middleware-esql.git) <br />
 -[iib-srv-SrvCreditCardPaymentAVALBySofiaL8VCFiserv-middleware-esql](https://github.com/BancoPopular/iib-srv-SrvCreditCardPaymentAVALBySofiaL8VCFiserv-middleware-esql.git)<br />
 -[iib-srv-SrvCreditCardPaymentAVALBySofiaL8V4Fiserv-middleware-esql](https://github.com/BancoPopular/iib-srv-SrvCreditCardPaymentAVALBySofiaL8V4Fiserv-middleware-esql.git)<br />

## Fecha de Elaboración

09/01/2026
