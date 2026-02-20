# Tabla de Contenido
 
- [Introduccion](#introduccion)
  - [Informacion General](#informacion-general)
 
- [Descripcion del Servicio](#descripcion-del-servicio)
  - [Diagrama de Integracion](#diagrama-de-integracion)
  - [Diagrama de Secuencia](#diagrama-de-secuencia)
  - [Diagrama de Componentes](#diagrama-de-componentes)
  - [Descripcion del Diagrama de interaccion de Componentes](#descripcion-del-diagrama-de-interaccion-de-componentes)
 
- [Especificacion Detallada del Servicio](#especificacion-detalada-del-servicio)
  - [Descripcion Mensaje de Entrada](#descripcion-mensaje-de-entrada)
  - [Ejemplo Mensaje de Entrada](#ejemplo-mensaje-de-entrada)
  - [Descripcion Mensaje de Salida](#descripcion-mensaje-de-salida)
  - [Ejemplo Mensaje de Respuesta Exitosa](#ejemplo-mensaje-de-respuesta-exitosa)
  - [Ejemplo Mensaje de Respuesta Error de Negocio](#ejemplo-mensaje-de-respuesta-error-de-negocio)
  - [Codigos IFX de respuesta y error](#codigos-ifx-de-respuesta-y-error)
 
 
## Introduccion
 
### Informacion General
 
| Nombre Servicio  | SrvOverdraftLine_ModifyOverdraftLine |
|---|---|
| Nombre Tecnico | SrvModifyOverdraftLineFlexcube<br>SrvModifyOverdraftLineSoap_Fcd |
| Operaciones del Servicio | ModifyOverdraftLine  |
| Contexto del Servicio | /prodschnsmngt/SSL/ModifyOverdraftLine |
| Proyecto  | Lineas de Sobregiro |
| Consumidor (Frontend)  | Sofia |
| Proveedor (Backend) | Flexcube  |
| Contiene Reverso Manual | No  |
| Contiene Reverso Automatico | No |
| Contiene Orquestaciones | No |
| Tiene mas de un componente simple | No |
 
## Descripcion del Servicio
 
Servicio encargado de Modificacion de las lineas de sobregiro desde el canal Sofia
 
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
    title Secuencia de integracion - Sofia > BUS > Flexcube
 
    actor Sofia
    participant Dp as Datapower Front
    participant Bus as ESB
    participant B1 as Flexcube
 
    Sofia->>Dp: Request
    Dp->>Bus: Request
    Bus->>B1: LSFacilityService_FacilityModify
    B1-->>Bus: LSFacilityService_FacilityModify
    Bus-->>Dp: Response
    Dp-->>Sofia: Response
```
 
### Diagrama de Componentes
 
```mermaid
graph LR
    Client[Sofia]
    Server[Datapower Front]
    Client -->| HTTPS/Soap | Server
    Server -->|SSL| SrvModifyOverdraftLineSoap_Fcd
    SrvModifyOverdraftLineSoap_Fcd -->|MQ| App1[SrvModifyOverdraftLineFlexcube]
    App1 -->|JMS| Flexcube
 
    subgraph ESB
        SrvModifyOverdraftLineSoap_Fcd
        App1
    end
```
 
### Descripcion del Diagrama de interaccion de Componentes
| Tipo  | Nombre | Descripcion |
|---|---|---|
| Fachada | SrvModifyOverdraftLineSoap_Fcd | Encargada de exponer la Modificacion de las lineas de sobregiro desde el canal Sofia |
| Atomico | SrvModifyOverdraftLineFlexcube | Encargada de la logica y comunicacion con Flexcube |
 
 
## Especificacion Detallada del Servicio
### Descripcion Mensaje de Entrada
 
WSDL: ModifyOverdraftLine.wsdl
 
### Tabla de Campos XML
XPath base: soapenv:Body/v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/
|  Campo | Tipo (Longitud) | Obligatorio | Opcional | Descripcion |
|-------------|-----------------|-------------|----------|-------------|
| ifx:RqUID | string | X |  | Identificador unico de la transaccion |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | string |  | X | Nombre de la Organizacion |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | string |  | X | Nombre del Cliente |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | string |  | X | Version del aplicativo |
| ifx:MsgRqHdr/v2:Channel | string |  | X | Nombre del canal o aplicacion consumidora  |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType | string |  | X | Señal que indica la jornada Jornada normal (1), Jornada adicional (2) |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId | string | X |  | Codigo del banco |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:Name | string |  | X | Nombre del Banco |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId | string |  |  | Codigo de la Oficina |
| ifx:MsgRqHdr/v2:ClientDt | dateTime |  | X | Fecha en que se realiza la transaccion, con formato timestamp con milisegundos |
| ifx:MsgRqHdr/v2:IPAddr | string |  | X | IP de donde se consume el servicio |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string | X |  | Tipo de documento |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum | string | X |  | Numero de documento |
| ifx:MsgRqHdr/v2:KeyAcctId | string |  | X | Valor señal de supervision,  Puede tomar los valores SI(1) o NO(2)|
| ifx:MsgRqHdr/v2:Reverse | boolean | X |  | Indicador de Reverso de la transaccion (False) |
| ifx:MsgRqHdr/v2:Language | string | X |  | Constante es_CO |
| ifx:MsgRqHdr/v2:NextDay | dateTime |  | X | Fecha del dia siguiente |
| ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string |  X |  | Tipo de identificacion del cliente |
| ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum | string | X |  | Numero de identificacion del Cliente |
| ifx:ChkNum | string |  | X | Limite Global |
| v2:Code | string |  | X | Codigo de linea de Sobregiro |
| ifx:CurCode | string |  | X | Codigo de Serie de Linea de Sobregiro |
| ifx:MaxAmt | Decimal |  | X | Monto Limite del Cupo de Sobregiro |
| ifx:Amt | Decimal |  | X | Monto de Cupo de Sobregiro Aprobado |
 
 
### Ejemplo Mensaje de Entrada
```xml
<soapenv:Envelope xmlns:soapenv="[http://schemas.xmlsoap.org/soap/envelope/"](http://schemas.xmlsoap.org/soap/envelope/%22)
xmlns:v1="urn://grupoaval.com/prodschnsmngt/v1/"
xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
   <soapenv:Header/>
   <soapenv:Body>
      <v1:ModifyOverdraftLineRequest>
         <v1:ModifyOverdraftLineRq>
            <ifx:RqUID>${=java.lang.System.currentTimeMillis()}</ifx:RqUID>
            <ifx:MsgRqHdr>
               <ifx:ClientApp>
                  <ifx:Org>BPOP</ifx:Org>
                  <ifx:Name>CANALES</ifx:Name>
                  <ifx:Version>1</ifx:Version>
               </ifx:ClientApp>
               <v2:Channel>CANALES</v2:Channel>
               <ifx:BankInfo>
                  <ifx:BankIdType>1</ifx:BankIdType>
                  <ifx:BankId>2</ifx:BankId>
                  <ifx:RefInfo>
                     <ifx:RefType/>
                     <ifx:RefId/>
                  </ifx:RefInfo>
                  <ifx:Name/>
                  <ifx:BranchId>016</ifx:BranchId>
                  <ifx:BranchName/>
                  <ifx:City/>
                  <ifx:StateProv/>
                  <ifx:PostalCode/>
                  <ifx:Country/>
               </ifx:BankInfo>
               <v2:ClientDt>2026-01-21T14:27:49</v2:ClientDt>
               <v2:IPAddr>T068N/F</v2:IPAddr>
               <v2:SessKey/>
               <ifx:UserId>
                  <ifx:CustPermId/>
                  <ifx:CustLoginId>79641609C</ifx:CustLoginId>
                  <ifx:GovIssueIdent>
                     <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                     <ifx:IdentSerialNum>79641609C</ifx:IdentSerialNum>
                     <ifx:GovOrg/>
                     <ifx:GovOrgName/>
                     <ifx:GovRank/>
                     <ifx:StateProv/>
                     <ifx:Country/>
                     <ifx:Desc/>
                     <ifx:IssDt/>
                     <ifx:ExpDt/>
                  </ifx:GovIssueIdent>
                  <ifx:CustName>
                     <ifx:LastName/>
                     <ifx:FirstName/>
                     <ifx:Nickname/>
                     <ifx:LegalName/>
                  </ifx:CustName>
               </ifx:UserId>
               <v2:KeyAcctId>1</v2:KeyAcctId>
               <v2:Reverse>false</v2:Reverse>
               <v2:Language>ES-CO</v2:Language>
               <v2:NextDay>2026-01-24T12:27:49</v2:NextDay>
            </ifx:MsgRqHdr>
            <ifx:CustId>
               <ifx:CustPermId>1</ifx:CustPermId>
               <ifx:CustLoginId/>
               <ifx:GovIssueIdent>
                  <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                  <ifx:IdentSerialNum>485141526</ifx:IdentSerialNum>
                  <ifx:GovOrg/>
                  <ifx:GovOrgName/>
                  <ifx:GovRank/>
                  <ifx:StateProv/>
                  <ifx:Country/>
                  <ifx:Desc/>
                  <ifx:IssDt/>
                  <ifx:ExpDt/>
               </ifx:GovIssueIdent>
               <ifx:CustName>
                  <ifx:LastName/>
                  <ifx:FirstName/>
                  <ifx:Nickname/>
                  <ifx:LegalName/>
               </ifx:CustName>
            </ifx:CustId>
            <ifx:ChkNum>000227510</ifx:ChkNum>
            <v2:Code>000227510</v2:Code>
            <ifx:CurCode>1</ifx:CurCode>
            <ifx:MaxAmt>2500000</ifx:MaxAmt>
            <ifx:Amt>2500000</ifx:Amt>
         </v1:ModifyOverdraftLineRq>
      </v1:ModifyOverdraftLineRequest>
   </soapenv:Body>
</soapenv:Envelope>
```
 
### Descripcion Mensaje de Salida
### Tabla de Campos XML - Respuesta
XPath base: soapenv:Body/v1:ModifyOverdraftLineResponse/v1:ModifyOverdraftLineRs/
|  Campo | Tipo (Longitud) | Obligatorio | Opcional | Descripcion |
|-------------|-----------------|-------------|----------|-------------|
| ifx:Status/ifx:StatusCode | long | X |  | Codigo de respuesta de transaccion. |
| ifx:Status/ifx:Severity | string |  | X | Severidad del error |
| ifx:Status/ifx:StatusDesc | string |  | X | Descripcion del estado de la consulta, si fue exitosa u ocurrio algun error. |
| ifx:Status/ifx:AdditionalStatus/ifx:StatusCode | long |  | X | Codigo de respuesta de la transaccion en el BackEnd |
| ifx:Status/ifx:AdditionalStatus/ifx:StatusDesc | string |  | X | Descripcion de respuesta de la transaccion en el BackEnd |
| ifx:RqUID | string | X |  | Numero de la transaccion  |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | string |  | X | DEs un eco del campo Org del mensaje de solicitud. |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | string |  | X | Es un eco del campo Name del mensaje de solicitud. |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | string |  | X | Es un eco del campo Version del mensaje de solicitud. |
| ifx:MsgRqHdr/v2:Channel | string |  | X | Es un eco del campo Channel del mensaje de solicitud. || ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType | string |  | X | Es un eco del campo BankIdType del mensaje de solicitud. |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId | string | X |  | Es un eco del campo BankId del mensaje de solicitud. |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:Name | string |  | X | Es un eco del campo Name del mensaje de solicitud. |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId | string |  | X | Es un eco del campo BranchId del mensaje de solicitud. |
| ifx:MsgRqHdr/v2:ClientDt | dateTime |  | X | Es un eco del campo ClientDt del mensaje de solicitud. |
| ifx:MsgRqHdr/v2:IPAddr | string |  | X | Es un eco del campo IPAddr del mensaje de solicitud. |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string | X |  | Es un eco del campo GovIssueIdentType del mensaje de solicitud. |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum | string | X |  | Es un eco del campo GovIssueIdentNum del mensaje de solicitud.|
| ifx:MsgRqHdr/v2:Reverse | boolean | X |  | Es un eco del campo Reverse del mensaje de solicitud.(False) |
| ifx:MsgRqHdr/v2:Language | string | X |  |  Es un eco del campo Language del mensaje de solicitud. |
| ifx:MsgRqHdr/v2:NextDay | dateTime |  | X | Es un eco del campo NextDay del mensaje de solicitud.  |
| ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string | X |  | Es un eco del campo GovIssueIdentType del mensaje de solicitud. |
| ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum | string | X |  | Es un eco del campo IdentSerialNum del mensaje de solicitud. |
 
 
### Ejemplo Mensaje de Respuesta Exitosa
```xml
<soapenv:Envelope xmlns:soapenv="[http://schemas.xmlsoap.org/soap/envelope/"](http://schemas.xmlsoap.org/soap/envelope/%22)>
   <soapenv:Body>
      <NS1:ModifyOverdraftLineResponse xmlns:NS1="urn://grupoaval.com/prodschnsmngt/v1/">
         <v1:ModifyOverdraftLineRs xmlns:v1="urn://grupoaval.com/prodschnsmngt/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
            <ifx:Status>
               <ifx:StatusCode>0</ifx:StatusCode>
               <ifx:Severity>Info</ifx:Severity>
               <ifx:StatusDesc>Transaccion Exitosa</ifx:StatusDesc>
               <ifx:AdditionalStatus/>
            </ifx:Status>
            <NS2:RqUID xmlns:NS2="urn://grupoaval.com/xsd/ifx/">1769633244687</NS2:RqUID>
            <NS3:MsgRqHdr xmlns:NS3="urn://grupoaval.com/xsd/ifx/">
               <NS3:ClientApp>
                  <NS3:Org>BPOP</NS3:Org>
                  <NS3:Name>CANALES</NS3:Name>
                  <NS3:Version>1</NS3:Version>
               </NS3:ClientApp>
               <NS4:Channel xmlns:NS4="urn://grupoaval.com/xsd/ifx/v2/">CANALES</NS4:Channel>
               <NS3:BankInfo>
                  <NS3:BankIdType>1</NS3:BankIdType>
                  <NS3:BankId>2</NS3:BankId>
                  <NS3:RefInfo>
                     <NS3:RefType/>
                     <NS3:RefId/>
                  </NS3:RefInfo>
                  <NS3:Name/>
                  <NS3:BranchId>935</NS3:BranchId>
                  <NS3:BranchName/>
                  <NS3:City/>
                  <NS3:StateProv/>
                  <NS3:PostalCode/>
                  <NS3:Country/>
               </NS3:BankInfo>
               <NS5:ClientDt xmlns:NS5="urn://grupoaval.com/xsd/ifx/v2/">2026-01-21T14:27:49</NS5:ClientDt>
               <NS6:IPAddr xmlns:NS6="urn://grupoaval.com/xsd/ifx/v2/">T068N/F</NS6:IPAddr>
               <NS7:SessKey xmlns:NS7="urn://grupoaval.com/xsd/ifx/v2/"/>
               <NS3:UserId>
                  <NS3:CustPermId/>
                  <NS3:CustLoginId>10004126</NS3:CustLoginId>
                  <NS3:GovIssueIdent>
                     <NS3:GovIssueIdentType>1</NS3:GovIssueIdentType>
                     <NS3:IdentSerialNum>10004126</NS3:IdentSerialNum>
                     <NS3:GovOrg/>
                     <NS3:GovOrgName/>
                     <NS3:GovRank/>
                     <NS3:StateProv/>
                     <NS3:Country/>
                     <NS3:Desc/>
                     <NS3:IssDt/>
                     <NS3:ExpDt/>
                  </NS3:GovIssueIdent>
                  <NS3:CustName>
                     <NS3:LastName/>
                     <NS3:FirstName/>
                     <NS3:Nickname/>
                     <NS3:LegalName/>
                  </NS3:CustName>
               </NS3:UserId>
               <NS8:KeyAcctId xmlns:NS8="urn://grupoaval.com/xsd/ifx/v2/">1</NS8:KeyAcctId>
               <NS9:Reverse xmlns:NS9="urn://grupoaval.com/xsd/ifx/v2/">false</NS9:Reverse>
               <NS10:Language xmlns:NS10="urn://grupoaval.com/xsd/ifx/v2/">ES-CO</NS10:Language>
               <NS11:NextDay xmlns:NS11="urn://grupoaval.com/xsd/ifx/v2/">2026-01-24T12:27:49</NS11:NextDay>
            </NS3:MsgRqHdr>
            <NS12:CustId xmlns:NS12="urn://grupoaval.com/xsd/ifx/">
               <NS12:CustPermId>1</NS12:CustPermId>
               <NS12:CustLoginId/>
               <NS12:GovIssueIdent>
                  <NS12:GovIssueIdentType>1</NS12:GovIssueIdentType>
                  <NS12:IdentSerialNum>10004126</NS12:IdentSerialNum>
                  <NS12:GovOrg/>
                  <NS12:GovOrgName/>
                  <NS12:GovRank/>
                  <NS12:StateProv/>
                  <NS12:Country/>
                  <NS12:Desc/>
                  <NS12:IssDt/>
                  <NS12:ExpDt/>
               </NS12:GovIssueIdent>
               <NS12:CustName>
                  <NS12:LastName/>
                  <NS12:FirstName/>
                  <NS12:Nickname/>
                  <NS12:LegalName/>
               </NS12:CustName>
            </NS12:CustId>
         </v1:ModifyOverdraftLineRs>
      </NS1:ModifyOverdraftLineResponse>
   </soapenv:Body>
</soapenv:Envelope>
```
 
### Ejemplo Mensaje de Respuesta Error de Negocio
```xml
<soapenv:Envelope xmlns:soapenv="[http://schemas.xmlsoap.org/soap/envelope/"](http://schemas.xmlsoap.org/soap/envelope/%22)>
   <soapenv:Body>
      <NS1:ModifyOverdraftLineResponse xmlns:NS1="urn://grupoaval.com/prodschnsmngt/v1/">
         <v1:ModifyOverdraftLineRs xmlns:v1="urn://grupoaval.com/prodschnsmngt/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
            <ifx:Status>
               <ifx:StatusCode>100</ifx:StatusCode>
               <ifx:Severity>Error</ifx:Severity>
               <ifx:StatusDesc>No es posible procesar la transaccion. Comuniquese con la Entidad.</ifx:StatusDesc>
               <ifx:AdditionalStatus>
                  <ifx:StatusCode>100</ifx:StatusCode>
                  <ifx:StatusDesc>IV-INVALID:: Limit Line no valido.</ifx:StatusDesc>
               </ifx:AdditionalStatus>
            </ifx:Status>
            <NS2:RqUID xmlns:NS2="urn://grupoaval.com/xsd/ifx/">1769527306998</NS2:RqUID>
            <NS3:MsgRqHdr xmlns:NS3="urn://grupoaval.com/xsd/ifx/">
               <NS3:ClientApp>
                  <NS3:Org>BPOP</NS3:Org>
                  <NS3:Name>CANALES</NS3:Name>
                  <NS3:Version>1</NS3:Version>
               </NS3:ClientApp>
               <NS4:Channel xmlns:NS4="urn://grupoaval.com/xsd/ifx/v2/">CANALES</NS4:Channel>
               <NS3:BankInfo>
                  <NS3:BankIdType>1</NS3:BankIdType>
                  <NS3:BankId>2</NS3:BankId>
                  <NS3:RefInfo>
                     <NS3:RefType/>
                     <NS3:RefId/>
                  </NS3:RefInfo>
                  <NS3:Name/>
                  <NS3:BranchId>016</NS3:BranchId>
                  <NS3:BranchName/>
                  <NS3:City/>
                  <NS3:StateProv/>
                  <NS3:PostalCode/>
                  <NS3:Country/>
               </NS3:BankInfo>
               <NS5:ClientDt xmlns:NS5="urn://grupoaval.com/xsd/ifx/v2/">2026-01-21T14:27:49</NS5:ClientDt>
               <NS6:IPAddr xmlns:NS6="urn://grupoaval.com/xsd/ifx/v2/">T068N/F</NS6:IPAddr>
               <NS7:SessKey xmlns:NS7="urn://grupoaval.com/xsd/ifx/v2/"/>
               <NS3:UserId>
                  <NS3:CustPermId/>
                  <NS3:CustLoginId>79641609C</NS3:CustLoginId>
                  <NS3:GovIssueIdent>
                     <NS3:GovIssueIdentType>1</NS3:GovIssueIdentType>
                     <NS3:IdentSerialNum>79641609C</NS3:IdentSerialNum>
                     <NS3:GovOrg/>
                     <NS3:GovOrgName/>
                     <NS3:GovRank/>
                     <NS3:StateProv/>
                     <NS3:Country/>
                     <NS3:Desc/>
                     <NS3:IssDt/>
                     <NS3:ExpDt/>
                  </NS3:GovIssueIdent>
                  <NS3:CustName>
                     <NS3:LastName/>
                     <NS3:FirstName/>
                     <NS3:Nickname/>
                     <NS3:LegalName/>
                  </NS3:CustName>
               </NS3:UserId>
               <NS8:KeyAcctId xmlns:NS8="urn://grupoaval.com/xsd/ifx/v2/">1</NS8:KeyAcctId>
               <NS9:Reverse xmlns:NS9="urn://grupoaval.com/xsd/ifx/v2/">false</NS9:Reverse>
               <NS10:Language xmlns:NS10="urn://grupoaval.com/xsd/ifx/v2/">ES-CO</NS10:Language>
               <NS11:NextDay xmlns:NS11="urn://grupoaval.com/xsd/ifx/v2/">2026-01-24T12:27:49</NS11:NextDay>
            </NS3:MsgRqHdr>
            <NS12:CustId xmlns:NS12="urn://grupoaval.com/xsd/ifx/">
               <NS12:CustPermId>1</NS12:CustPermId>
               <NS12:CustLoginId/>
               <NS12:GovIssueIdent>
                  <NS12:GovIssueIdentType>1</NS12:GovIssueIdentType>
                  <NS12:IdentSerialNum>485141526</NS12:IdentSerialNum>
                  <NS12:GovOrg/>
                  <NS12:GovOrgName/>
                  <NS12:GovRank/>
                  <NS12:StateProv/>
                  <NS12:Country/>
                  <NS12:Desc/>
                  <NS12:IssDt/>
                  <NS12:ExpDt/>
               </NS12:GovIssueIdent>
               <NS12:CustName>
                  <NS12:LastName/>
                  <NS12:FirstName/>
                  <NS12:Nickname/>
                  <NS12:LegalName/>
               </NS12:CustName>
            </NS12:CustId>
         </v1:ModifyOverdraftLineRs>
      </NS1:ModifyOverdraftLineResponse>
   </soapenv:Body>
</soapenv:Envelope>
```
 
### Codigos IFX de respuesta y error
| Codigo  | Severidad | Descripcion  |
|:-------------:|:-------------:|-------------|
| 0     | info     | Transaccion Exitosa |
| 100      | error     | No es posible procesar la transaccion. Comuniquese con la entidad |
 
### Codigos HTTP de respuesta:
| Codigo  | Descripcion  |
|:-------------:|-------------|
| 200     | Transaccion Exitosa |
| 500      | Error interno en el servidor |