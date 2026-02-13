# Tabla de Contenido
 
- [Introducción](#introducción)
  - [Información General](#información-general)
 
- [Descripción del Servicio](#descripción-del-servicio)
  - [Diagrama de Integración](#diagrama-de-integración)
  - [Diagrama de Secuencia](#diagrama-de-secuencia)
  - [Diagrama de Componentes](#diagrama-de-componentes)
  - [Descripcion del Diagrama de interaccion de Componentes](#descripcion-del-diagrama-de-interaccion-de-componentes)
 
- [Especificación Detallada del Servicio](#especificación-detalada-del-servicio)
  - [Descripción Mensaje de Entrada](#descripción-mensaje-de-entrada)
  - [Ejemplo Mensaje de Entrada](#ejemplo-mensaje-de-entrada)
  - [Descripción Mensaje de Salida](#descripción-mensaje-de-salida)
  - [Ejemplo Mensaje de Respuesta Exitosa](#ejemplo-mensaje-de-respuesta-exitosa)
  - [Ejemplo Mensaje de Respuesta Error de Negocio](#ejemplo-mensaje-de-respuesta-error-de-negocio)
  - [Códigos IFX de respuesta y error](#códigos-ifx-de-respuesta-y-error)
 
 
## Introducción
 
### Información General
 
| Nombre Servicio  | SrvOverdraftLine_CreateOverdraftLine |
|---|---|
| Nombre Técnico | SrvCreateOverdraftLineFlexcube<br>SrvCreateOverdraftLineSoap_Fcd |
| Operaciones del Servicio | CreateOverdraftLine  |
| Contexto del Servicio | prodschnsmngt/SSL/CreateOverdraftLine |
| Proyecto  | Lineas de Sobregiro |
| Consumidor (Frontend)  | Sofia |
| Proveedor (Backend) | Flexcube  |
| Contiene Reverso Manual | No  |
| Contiene Reverso Automático | No |
| Contiene Orquestaciones | No |
| Tiene más de un componente simple | No |
 
## Descripción del Servicio
 
Servicio encargado de la creación de linea de sobre giro desde el canal Sofia
 
### Diagrama de Arquitectura
 
```mermaid
architecture-beta
 
   
    group banco_popular(cloud)[BANCO POPULAR]
    group backends(cloud)[Backend] in banco_popular
    group canal(cloud)[Canal] in banco_popular
    group seguridad_front(internet)[Seguridad Front] in banco_popular
    group integracion(server)[Integracion y Auditoria] in banco_popular
    service canal1(server)[Sofia] in canal
    service dp_front(internet)[Datapower Front] in seguridad_front
    service bus(server)[ESB] in integracion
    service auditoria(database)[BD Auditoria] in integracion
    service wsrr(disk)[WSRR] in integracion
    service backend1(cloud)[Flexcube] in backends
 
    canal1:R --> L:dp_front
    dp_front:B --> T:bus
    bus:L --> R:auditoria
    bus:B --> T:wsrr
    bus:R --> L:backend1
```
 
### Diagrama de Secuencia
 
```mermaid
sequenceDiagram
    title Secuencia de integración - Sofia > BUS > Flexcube
 
    actor Sofia
    participant Dp as Datapower
    participant Bus as ESB
    participant B1 as Flexcube
 
    Sofia->>Dp: Request
    Dp->>Bus: Request
    Bus->>B1: Request
    B1-->>Bus: Response
    Bus-->>Dp: Response
    Dp-->>Sofia: Response
```
 
### Diagrama de Componentes
 
```mermaid
graph LR
    Client[Sofia]
    Server[Datapower]
    Client -->| HTTPS/Soap | Server
    Server -->|SSL| SrvCreateOverdraftLineSoap_Fcd
    SrvCreateOverdraftLineSoap_Fcd -->|MQ| App1[SrvCreateOverdraftLineFlexcube]
    App1 -->|JMS| Flexcube
 
    subgraph ESB
        SrvCreateOverdraftLineSoap_Fcd
        App1
    end
```
 
### Descripcion del Diagrama de interaccion de Componentes
 
| Tipo  | Nombre | Descripcion |
|---|---|---|
| Fachada | SrvCreateOverdraftLineSoap_Fcd | Encarga de exponer la Servicio que permite la creación de linea de sobre giro desde el canal Sofia |
| Atomico | SrvCreateOverdraftLineFlexcube | Encarga de la logica y comunicacion con Flexcube |
 
 
## Especificación Detallada del Servicio
 
### Descripción Mensaje de Entrada
 
WSDL: CreateOverdraftLine.wsdl
 
### Tabla de Campos XML
| Xpath : soapenv:Body/v1:CreateOverdraftLineRequest/v1:CreateOverdraftLineRq/ |
 
| Xpath Campo | Tipo (Longitud) | Obligatorio | Opcional | Descripción |
|-------------|-----------------|-------------|----------|-------------|
| ifx:RqUID | string | X |  | Identificador único de la transacción |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | string |  | X | Nombre de la Organizacion |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | string |  | X | Nombre del Cliente |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | string |  | X | Versión del aplicativo |
| ifx:MsgRqHdr/v2:Channel | string |  | X | Nombre del canal o aplicación consumidora |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType | string |  | X | Señal que indica la jornada Jornada normal (1), Jornada adicional (2) |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId | string |  | X | Código del banco |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:Name | string |  | X | Nombre del Banco |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId | string |  | X | Código de la Oficina |
| ifx:MsgRqHdr/v2:ClientDt | string |  | X | Fecha en que se realiza la transacción |
| ifx:MsgRqHdr/v2:IPAddr | string |  | X | IP de donde se consume el servicio |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string |  | X | Tipo de documento |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum | string |  | X | Número de documento |
| ifx:MsgRqHdr/v2:KeyAcctId | string |  | X | Valor señal de supervisión, Puede tomar los valores SI(1) o NO(2) |
| ifx:MsgRqHdr/v2:Reverse | boolean |  | X | Indicador de Reverso de la transaccion (False) |
| ifx:MsgRqHdr/v2:Language | string |  | X | Lenguaje |
| ifx:MsgRqHdr/v2:NextDay | string |  | X | Fecha del día siguiente |
| ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string |  | X | Tipo de identificación del cliente |
| ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum | string |  | X | Número de identificación del Cliente |
| ifx:ChkNum | string |  | X | Limite Global |
| v2:Code | string |  | X | Código de Línea de Sobregiro|
| ifx:CurCode | string |  | X | Código de Serie de Línea de Sobregiro |
| ifx:BranchId | string |  | X | Numero de Oficina del Cupo de Sobregiro |
| ifx:Desc | string |  | X | Descripción de Línea de Sobregiro |
| ifx:MaxAmt | decimal |  | X | Monto Limite del Cupo de Sobregiro |
| ifx:Amt | decimal |  | X | Monto de Cupo de Sobregiro Aprobado |
| ifx:TotalAmt | decimal |  | X | Cupo de Sobre Canje Se debe enviar siempre cero o bien omitir este campo para el cupo principal |
| ifx:Active | string |  | X | Señal que indica si el cupo esta disponible |
| ifx:CreatedDt | dateTime |  | X | Fecha de inicio de linea de sobregiro |
 
 
### Ejemplo Mensaje de Entrada
 
```xml
<soapenv:Envelope xmlns:soapenv="[http://schemas.xmlsoap.org/soap/envelope/"](http://schemas.xmlsoap.org/soap/envelope/%22) xmlns:v1="urn://grupoaval.com/prodschnsmngt/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
   <soapenv:Header/>
   <soapenv:Body>
      <NS1:CreateOverdraftLineRequest xmlns:NS1="urn://grupoaval.com/prodschnsmngt/v1/">
         <NS1:CreateOverdraftLineRq>
            <RqUID xmlns="urn://grupoaval.com/xsd/ifx/">202501220009</RqUID>
            <MsgRqHdr xmlns="urn://grupoaval.com/xsd/ifx/">
               <ClientApp>
                  <Org>BPOP</Org>
                  <Name>CANALES</Name>
                  <Version>1</Version>
               </ClientApp>
               <Channel xmlns="urn://grupoaval.com/xsd/ifx/v2/">CANALES</Channel>
               <BankInfo>
                  <BankIdType>1</BankIdType>
                  <BankId>0002</BankId>
                  <Name>CANALES</Name>
                  <BranchId>935</BranchId>
               </BankInfo>
               <ClientDt xmlns="urn://grupoaval.com/xsd/ifx/v2/">20251106 112433</ClientDt>
               <IPAddr xmlns="urn://grupoaval.com/xsd/ifx/v2/">W000839CORE42</IPAddr>
               <UserId>
                  <GovIssueIdent>
                     <GovIssueIdentType>1</GovIssueIdentType>
                     <IdentSerialNum>11438566V8</IdentSerialNum>
                  </GovIssueIdent>
                  <CustName/>
               </UserId>
               <Reverse xmlns="urn://grupoaval.com/xsd/ifx/v2/">false</Reverse>
               <Language xmlns="urn://grupoaval.com/xsd/ifx/v2/">ES-CO</Language>
               <NextDay xmlns="urn://grupoaval.com/xsd/ifx/v2/">20251107 112433</NextDay>
            </MsgRqHdr>
            <CustId xmlns="urn://grupoaval.com/xsd/ifx/">
               <GovIssueIdent>
                  <GovIssueIdentType>1</GovIssueIdentType>
                  <IdentSerialNum>1098654675</IdentSerialNum>
               </GovIssueIdent>
               <CustName/>
            </CustId>
            <ChkNum xmlns="urn://grupoaval.com/xsd/ifx/">000223832</ChkNum>
            <Code xmlns="urn://grupoaval.com/xsd/ifx/v2/">000223832</Code>
            <CurCode xmlns="urn://grupoaval.com/xsd/ifx/">1</CurCode>
            <BranchId xmlns="urn://grupoaval.com/xsd/ifx/">935</BranchId>
            <Desc xmlns="urn://grupoaval.com/xsd/ifx/">LÍNEA PRINCIPAL11098654675</Desc>
            <MaxAmt xmlns="urn://grupoaval.com/xsd/ifx/">10000000</MaxAmt>
            <Amt xmlns="urn://grupoaval.com/xsd/ifx/">0</Amt>
            <TotalAmt xmlns="urn://grupoaval.com/xsd/ifx/">0</TotalAmt>
            <Active xmlns="urn://grupoaval.com/xsd/ifx/">Y</Active>
            <CreatedDt xmlns="urn://grupoaval.com/xsd/ifx/">2025-11-06T00:00:00</CreatedDt>
         </NS1:CreateOverdraftLineRq>
      </NS1:CreateOverdraftLineRequest>
   </soapenv:Body>
</soapenv:Envelope>
```
 
### Descripción Mensaje de Salida
 
### Tabla de Campos XML - Respuesta
 
| Xpath : soapenv:Body/v1:CreateOverdraftLineResponse/v1:CreateOverdraftLineRs/ |
| Xpath Campo | Tipo (Longitud) | Obligatorio | Opcional | Descripción |
|-------------|-----------------|-------------|----------|-------------|
| ifx:Status/ifx:StatusCode | long | X |  | Código de respuesta de transacción |
| ifx:Status/ifx:Severity | string |  | X | Severidad del error |
| ifx:Status/ifx:StatusDesc | string |  | X | Descripción del estado de la consulta, si fue exitosa u ocurrió algún error |
| ifx:Status/ifx:AdditionalStatus/ifx:StatusCode | long | X |  | Código de respuesta de la transacción en el BackEnd |
| ifx:Status/ifx:AdditionalStatus/ifx:StatusDesc | string |  | X | Descripción de respuesta de la transacción en el BackEnd|
| ifx:RqUID | string | X |  | Numero de la transaccion |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | string |  | X | Es un eco del campo Org del mensaje de solicitud |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | string |  | X | Es un eco del campo Name del mensaje de solicitud |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | string |  | X | Es un eco del campo Version del mensaje de solicitud |
| ifx:MsgRqHdr/v2:Channel | string |  | X | Es un eco del campo Channel del mensaje de solicitud |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType | string |  | X | Es un eco del campo BankIdType del mensaje de solicitud |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId | string |  | X | Es un eco del campo BankId del mensaje de solicitud |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:Name | string |  | X | Es un eco del campo Name del mensaje de solicitud |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId | string |  | X | Es un eco del campo BranchId del mensaje de solicitud |
| ifx:MsgRqHdr/v2:ClientDt | string |  | X | Es un eco del campo ClientDt del mensaje de solicitud |
| ifx:MsgRqHdr/v2:IPAddr | string |  | X | Es un eco del campo IPAddr del mensaje de solicitud |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string |  | X | Es un eco del campo GovIssueIdentType del mensaje de solicitud |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum | string |  | X | Es un eco del campo GovIssueIdentNum del mensaje de solicitud |
| ifx:MsgRqHdr/v2:Reverse | boolean |  | X | Es un eco del campo Reverse del mensaje de solicitud.(False) |
| ifx:MsgRqHdr/v2:Language | string |  | X | Es un eco del campo Language del mensaje de solicitud |
| ifx:MsgRqHdr/v2:NextDay | string |  | X | Es un eco del campo NextDay del mensaje de solicitud |
| ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string |  | X | Es un eco del campo GovIssueIdentType del mensaje de solicitud |
| ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum | string |  | X | Es un eco del campo IdentSerialNum del mensaje de solicitud |
 
### Ejemplo Mensaje de Respuesta Exitosa
 
```xml
<soapenv:Envelope xmlns:soapenv="[http://schemas.xmlsoap.org/soap/envelope/"](http://schemas.xmlsoap.org/soap/envelope/%22)>
   <soapenv:Body>
      <NS1:CreateOverdraftLineResponse xmlns:NS1="urn://grupoaval.com/prodschnsmngt/v1/">
      <v1:CreateOverdraftLineRs xmlns:v1="urn://grupoaval.com/prodschnsmngt/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
         <ifx:Status>
            <ifx:StatusCode>0</ifx:StatusCode>
            <ifx:Severity>Info</ifx:Severity>
            <ifx:StatusDesc>Transaccion Exitosa</ifx:StatusDesc>
            <ifx:AdditionalStatus>
               <ifx:StatusCode>0</ifx:StatusCode>
               <ifx:StatusDesc>Transaccion Exitosa</ifx:StatusDesc>
            </ifx:AdditionalStatus>
         </ifx:Status>
         <ifx:RqUID>202501291002</ifx:RqUID>
         <MsgRqHdr xmlns="urn://grupoaval.com/xsd/ifx/">
            <ClientApp>
               <Org>BPOP</Org>
               <Name>CANALES</Name>
               <Version>1</Version>
            </ClientApp>
            <Channel xmlns="urn://grupoaval.com/xsd/ifx/v2/">CANALES</Channel>
            <BankInfo>
               <BankIdType>1</BankIdType>
               <BankId>0002</BankId>
               <Name>CANALES</Name>
               <BranchId>935</BranchId>
            </BankInfo>
            <ClientDt xmlns="urn://grupoaval.com/xsd/ifx/v2/">20251106 112433</ClientDt>
            <IPAddr xmlns="urn://grupoaval.com/xsd/ifx/v2/">W000839CORE42</IPAddr>
            <UserId>
               <GovIssueIdent>
                  <GovIssueIdentType>1</GovIssueIdentType>
                  <IdentSerialNum>79789748</IdentSerialNum>
               </GovIssueIdent>
               <CustName/>
            </UserId>
            <Reverse xmlns="urn://grupoaval.com/xsd/ifx/v2/">false</Reverse>
            <Language xmlns="urn://grupoaval.com/xsd/ifx/v2/">ES-CO</Language>
            <NextDay xmlns="urn://grupoaval.com/xsd/ifx/v2/">20251107 112433</NextDay>
         </MsgRqHdr>
         <CustId xmlns="urn://grupoaval.com/xsd/ifx/">
            <GovIssueIdent>
               <GovIssueIdentType>1</GovIssueIdentType>
               <IdentSerialNum>79789748</IdentSerialNum>
            </GovIssueIdent>
            <CustName/>
         </CustId>
      </v1:CreateOverdraftLineRs>
   </NS1:CreateOverdraftLineResponse>
   </soapenv:Body>
</soapenv:Envelope>
```
 
### Ejemplo Mensaje de Respuesta Error de Negocio
 
```xml
<soapenv:Envelope xmlns:soapenv="[http://schemas.xmlsoap.org/soap/envelope/"](http://schemas.xmlsoap.org/soap/envelope/%22)>
   <soapenv:Body>
      <NS1:CreateOverdraftLineResponse xmlns:NS1="urn://grupoaval.com/prodschnsmngt/v1/">
         <v1:CreateOverdraftLineRs xmlns:v1="urn://grupoaval.com/prodschnsmngt/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
            <ifx:Status>
               <ifx:StatusCode>100</ifx:StatusCode>
               <ifx:Severity>Error</ifx:Severity>
               <ifx:StatusDesc>No es posible procesar la transaccion Comuniquese con la Entidad.</ifx:StatusDesc>
               <ifx:AdditionalStatus>
                  <ifx:StatusCode>03</ifx:StatusCode>
                  <ifx:StatusDesc>GW-ROUT0003::No se han encontrado datos para la combinación de servicio, operación y origen</ifx:StatusDesc>
               </ifx:AdditionalStatus>
            </ifx:Status>
            <ifx:RqUID>202501220010</ifx:RqUID>
            <NS3:MsgRqHdr xmlns:NS3="urn://grupoaval.com/xsd/ifx/">
               <NS3:ClientApp>
                  <NS3:Org>BPOP</NS3:Org>
                  <NS3:Name>CANALES</NS3:Name>
                  <NS3:Version>1</NS3:Version>
               </NS3:ClientApp>
               <NS4:Channel xmlns:NS4="urn://grupoaval.com/xsd/ifx/v2/">SOFIA</NS4:Channel>
               <NS3:BankInfo>
                  <NS3:BankIdType>1</NS3:BankIdType>
                  <NS3:BankId>0002</NS3:BankId>
                  <NS3:BranchId>935</NS3:BranchId>
               </NS3:BankInfo>
               <NS5:ClientDt xmlns:NS5="urn://grupoaval.com/xsd/ifx/v2/">20251106 112433</NS5:ClientDt>
               <NS6:IPAddr xmlns:NS6="urn://grupoaval.com/xsd/ifx/v2/">W000839CORE42</NS6:IPAddr>
               <NS3:UserId>
                  <NS3:GovIssueIdent>
                     <NS3:GovIssueIdentType>1</NS3:GovIssueIdentType>
                     <NS3:IdentSerialNum>1143856688</NS3:IdentSerialNum>
                  </NS3:GovIssueIdent>
               </NS3:UserId>
               <NS7:Reverse xmlns:NS7="urn://grupoaval.com/xsd/ifx/v2/">false</NS7:Reverse>
               <NS8:Language xmlns:NS8="urn://grupoaval.com/xsd/ifx/v2/">ES-CO</NS8:Language>
               <NS9:NextDay xmlns:NS9="urn://grupoaval.com/xsd/ifx/v2/">20251107 112433</NS9:NextDay>
            </NS3:MsgRqHdr>
            <NS10:CustId xmlns:NS10="urn://grupoaval.com/xsd/ifx/">
               <NS10:GovIssueIdent>
                  <NS10:GovIssueIdentType>1</NS10:GovIssueIdentType>
                  <NS10:IdentSerialNum>1098654675</NS10:IdentSerialNum>
               </NS10:GovIssueIdent>
            </NS10:CustId>
         </v1:CreateOverdraftLineRs>
      </NS1:CreateOverdraftLineResponse>
   </soapenv:Body>
</soapenv:Envelope>
```
 
### Códigos IFX de respuesta y error
| Código  | Severidad | Descripción  |
|:-------------:|:-------------:|-------------|
| 0     | info     | Transacción Exitosa |
| 100      | error     | No es posible procesar la transacción. Comuniquese con la entidad |
 
### Códigos HTTP de respuesta
| Código  | Descripción  |
|:-------------:|-------------|
| 200     | Transacción Exitosa |
| 500      | Error interno en el servidor |