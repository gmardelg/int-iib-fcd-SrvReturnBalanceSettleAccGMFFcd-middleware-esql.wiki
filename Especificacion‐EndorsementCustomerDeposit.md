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

| Nombre Servicio  | SrvCustomerDepositAdmin_EndorsementCustomerDeposit |
|---|---|
| Nombre Tecnico | SrvEndorsementCustomerDepositSoap_Fcd<br>SrvEndorsementCustomerDepositFlexcube |
| Operaciones del Servicio | EndorsementCustomerDeposit |
| Contexto del Servicio | accounts/SSL/EndorsementCustomerDeposit |
| Proyecto  | Administracion CDTs |
| Consumidor (Frontend)  | Sofia |
| Proveedor (Backend) | Flexcube  |
| Contiene Reverso Manual | No  |
| Contiene Reverso Automatico | No |
| Contiene Orquestaciones | No |
| Tiene mas de un componente simple | No |

## Descripcion del Servicio

Servicio encargado del Endoso de CDT desde el aplicativo de SOFIA hasta FC

### Diagrama de Arquitectura

```mermaid
architecture-beta

    group canal(cloud)[Canal]
    group banco_popular(cloud)[BANCO POPULAR]
    group backends(cloud)[Backends]

    group seguridad_front(internet)[Seguridad Front] in banco_popular
    group integracion(server)[Integracion y Auditoria] in banco_popular
    service canal1(server)[Sofia] in canal
    service dp_front(internet)[Datapower Front] in seguridad_front
    service bus(server)[ESB] in integracion
    service auditoria(database)[BD Auditoria] in integracion
    service wsrr(disk)[WSRR] in integracion
    service backend1(cloud)[Flexcube] in backends

    canal1:R --> L:dp_front
    dp_front:R -->L:bus
    bus:B --> T:auditoria
    bus:B --> T:wsrr
    bus:R --> L:backend1
```

### Diagrama de Secuencia

```mermaid
sequenceDiagram
    title Transacción de SOFIA PC209 "ABONOATJTACREDAVAL" 

    actor Sofia
    participant Datapower Interno
    participant BUS
    participant Fiserv

    %% -------- PRIMERA CONSULTA --------
    Sofia->>Datapower Interno:Realizar Consultar valores facturados para realizar pago de TDC
    Datapower Interno->>BUS: Consultar valores facturados para realizar pago de TDC
    BUS->>Fiserv: Consulta listado de productos del Cliente  CUSTCHANNEL-L8V4
    Fiserv-->>BUS: Return listado de productos del Cliente

    %% -------- SEGUNDA CONSULTA --------
    
    BUS->>Fiserv: Consulta el detalle de la tarjeta de crédito  EMBOSSER-R8V4

    Fiserv-->>BUS: Return detalle de la tarjeta de crédito

     %% -------- TERCERA CONSULTA --------
    
    BUS->>Fiserv: Consulta los datos de las cuentas  ACCOUNT-L8VC

    Fiserv-->>BUS: Return datos de las cuentas

    %% -------- RESPUESTA FINAL --------
    BUS-->>Datapower Interno: Response Consolidado
    Datapower Interno-->>Sofia: Response
```

### Diagrama de Componentes

```mermaid
graph LR
    Client[Sofia]
    Server[Datapower]
    Client -->| HTTPS/Soap | Server
    Server -->|Request| SrvEndorsementCustomerDepositSoap_Fcd
    SrvEndorsementCustomerDepositSoap_Fcd -->|MQ| App1[SrvEndorsementCustomerDepositFlexcube]
    App1 -->|Peticion/Respuesta| Flexcube

    subgraph ESB
        SrvEndorsementCustomerDepositSoap_Fcd
        App1
    end
```

### Descripcion del Diagrama de interaccion de Componentes

| Tipo  | Nombre | Descripcion |
|---|---|---|
| Fachada | SrvEndorsementCustomerDepositSoap_Fcd | Encarga de exponer la operacion Endoso de CDT desde el aplicativo de SOFIA hasta FC |
| Atomico | SrvEndorsementCustomerDepositFlexcube | Encarga de la logica y comunicacion con Flexcube |


## Especificacion Detallada del Servicio

### Descripcion Mensaje de Entrada

WSDL:

### Tabla de Campos XML
| |
| --- |
| NameSpaces: <br>soapenv="http://schemas.xmlsoap.org/soap/envelope/"<br>v1 = "urn://grupoaval.com/accounts/v1/"<br>ifx = "urn://grupoaval.com/xsd/ifx/"<br>v2 = "urn://grupoaval.com/xsd/ifx/v2/" |
| Xpath : soapenv:Body/v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ |
|  |

| Xpath Campo | Tipo (Longitud) | Obligatorio | Opcional | Descripcion |
|-------------|-----------------|-------------|----------|-------------|
| ifx:RqUID | string | X |  | Identificador unico del mensaje que entrega la aplicacion.  |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | string |  | X | Codigo unico asignado a la aplicacion. BPOP |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | string |  | X | Codigo aplicacion. Canales |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | string |  | X | Version Interfaz |
| ifx:MsgRqHdr/v2:Channel | string |  | X | Codigo del canal. Canales |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType | string |  | X | Señal que indica la jornada. Jornada normal = 1. Jornada adicional = 2 |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId | string | X |  | Codigo del Banco. 0002 |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:Name | string |  | X | Nombre del Banco. BPOP |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId | string |  | X | Codigo de la Oficina. |
| ifx:MsgRqHdr/v2:ClientDt | datetime |  | X | Fecha y hora del sistema. Ejemplo: 2017-11-06T10:46:08.227 |
| ifx:MsgRqHdr/v2:IPAddr | string |  | X | Direccion IP de donde se realiza la peticion.  |
| ifx:MsgRqHdr/v2:SessKey | string |  | X | Identificador interno.  |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string | X |  | Tipo de Identificacion del usuario.  |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum | string | X |  | Identificacion del usuario.  |
| ifx:MsgRqHdr/v2:KeyAcctId | string |  | X | Valor señal de supervision. Puede tomar los valores SI(1) o NO(2) |
| ifx:MsgRqHdr/v2:Reverse | boolean | X |  | Identificador del Reverso. True o False |
| ifx:MsgRqHdr/v2:Language | string | X |  | Lenguaje. ES-CO |
| ifx:MsgRqHdr/v2:NextDay | string |  | X | Dia siguiente a la transaccion. Ejemplo: 2016-09-07T09:42:31 |
| ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string | X |  | Tipo Identificacion titular nuevo. |
| ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum | string | X |  | Numero de identificacion de titular Nuevo |
| ifx:AcctId | string |  | X | Numero de CDT |
| ifx:Amt | decimal |  | X | Valor de Venta de CDT, si no se conoce enviar 0 |
| v1:JointholdersName[]/ifx:Name | string | X |  | Nombre Titular Adicional |
| v1:JointholdersUidName[]/ifx:GovIssueIdentType | string | X |  | Tipo de identificacion de titular Adicional |
| v1:JointholdersUidVal[]/ifx:IdentSerialNum | string | X |  | Numero de identificacion de titular Adicional |
| ifx:AcctIdFC | string |  | X | Cuenta abono rendimientos FC |
| ifx:AcctIdSFB | string |  | X | Enviar cuenta a cual acreditar intereses SFB Solo enviar si es cuenta abono SFB |
| ifx:OptDocType | string |  | X | Modo de operacion del CDT. Posibles Valores<br>S- Solo Hay un titular (Si el valor externo es nulo enviar este valor)<br>J- En Conjunto (Usar si se necesitan todas las firmas)<br>E- Cualquiera titular (Usar si se necesitan todas las firmas) |
| v1:Jointholders-Del-Name[]/ifx:Name | string | X |  | Nombre Titular Adicional Antiguo |
| v1:Jointholders-Del-UidName[]/ifx:GovIssueIdentType | string | X |  | Tipo de identificacion de titular Antiguo |
| v1:Jointholders-Del-UidVal[]/ifx:IdentSerialNum | string | X |  | Numero de identificacion de titular Antiguo |
| ifx:Autoroll | string |  | X | Determina si se elimina la marcacion de cancelacion automatica |


<!--### Ejemplo Mensaje de Entrada

```xml
<soapenv:Envelope 
xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" 
xmlns:v1="urn://grupoaval.com/accounts/v1/" 
xmlns:ifx="urn://grupoaval.com/xsd/ifx/" 
xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
   <soapenv:Header/>
   <soapenv:Body>
      <v1:EndorsementCustomerDepositRequest>
         <v1:EndorsementCustomerDepositRq>
            <ifx:RqUID>202511060002</ifx:RqUID>
            <ifx:MsgRqHdr>
               <ifx:ClientApp>
                  <ifx:Org>BPOP</ifx:Org>
                  <ifx:Name>CANALES</ifx:Name>
                  <ifx:Version>1</ifx:Version>
               </ifx:ClientApp>
               <v2:Channel>CANALES</v2:Channel>
               <ifx:BankInfo>
                  <ifx:BankIdType>1</ifx:BankIdType>
                  <ifx:BankId>0002</ifx:BankId>
                  <ifx:Name>CANALES</ifx:Name>
                  <ifx:BranchId>040</ifx:BranchId>
               </ifx:BankInfo>
               <v2:ClientDt>2025-10-06T09:29:35</v2:ClientDt>
               <v2:IPAddr>W000735GCC05</v2:IPAddr>
               <v2:SessKey>2</v2:SessKey>
               <ifx:UserId>
                  <ifx:GovIssueIdent>
                     <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                     <ifx:IdentSerialNum>1000211100</ifx:IdentSerialNum>
                  </ifx:GovIssueIdent>
               </ifx:UserId>
               <v2:KeyAcctId>2</v2:KeyAcctId>
               <v2:Reverse>false</v2:Reverse>
               <v2:Language>ES-CO</v2:Language>
               <v2:NextDay>20251007 092935</v2:NextDay>
            </ifx:MsgRqHdr>
            <ifx:CustId>
               <ifx:GovIssueIdent>
                  <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                  <ifx:IdentSerialNum>1000211100</ifx:IdentSerialNum>
               </ifx:GovIssueIdent>
            </ifx:CustId>
            <ifx:AcctId>600000482840</ifx:AcctId>
            <ifx:Amt>0</ifx:Amt>
            <ifx:OptDocType>S</ifx:OptDocType>
            <ifx:Autoroll>1</ifx:Autoroll>
         </v1:EndorsementCustomerDepositRq>
      </v1:EndorsementCustomerDepositRequest>
   </soapenv:Body>
</soapenv:Envelope>
```-->

### Descripcion Mensaje de Salida

### Tabla de Campos XML - Respuesta
| |
| --- |
| NameSpaces: <br>soapenv="http://schemas.xmlsoap.org/soap/envelope/"<br>v1 = "urn://grupoaval.com/accounts/v1/"<br>ifx = "urn://grupoaval.com/xsd/ifx/"<br>v2 = "urn://grupoaval.com/xsd/ifx/v2/" |
| Xpath : soapenv:Body/v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ |
|  |

| Xpath Campo | Tipo (Longitud) | Obligatorio | Opcional | Descripcion |
|-------------|-----------------|-------------|----------|-------------|
| ifx:Status/ifx:StatusCode | Long | X |  | Codigo_Respuesta_IFX<br>Homologado previamente con tabla IFX |
| ifx:Status/ifx:Severity | String |  | X | Severidad_error.<br>Se homologa el valor del campo origen |
| ifx:Status/ifx:StatusDesc | String |  | X | Mensaje_Respuesta_IFX.<br>Homologado previamente con tabla IFX |
| ifx:Status/ifx:additionalStatus/ifx:StatusCode | Long |  | X | Codigo_Respuesta_HOST<br>Se mapea unicamente la parte numerica del codigo de la respuesta |
| ifx:Status/ifx:additionalStatus/ifx:StatusDesc | String |  | X | Mensaje_Respuesta_HOST<br>Se concatenan el codigo y la descripcion entregados por FC separados por “::” |
| ifx:RqUID | String | X |  | Es un eco del campo homologo del mensaje de la solicitud  |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | String |  | X | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | String |  | X | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | String |  | X | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/v2:Channel | String |  | X | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType | String |  | X | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId | String | X |  | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId | String |  | X | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/v2:ClientDt | datetime |  | X | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/v2:IPAddr | String |  | X | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType | String | x |  | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum | String | x |  | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/v2:KeyAcctId | String |  | X | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/v2:Reverse | Boolean | X |  | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/v2:Language | String | X |  | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:MsgRqHdr/v2:NextDay | String |  | X | Es un eco del campo homologo del mensaje de la solicitud |
| ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType | String | X |  | TIPO IDENTIFICACION: Viene de FlexCube |
| ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum | String | X |  | NuMERO IDENTIFICACION: Viene de FlexCube |
| ifx:CustId/ifx:CustName/ifx:LastName | String |  | X | Primer Apellido |
| ifx:CustId/ifx:CustName/ifx:FirstName | String |  | X | Primer Nombre |
| ifx:CustId/ifx:CustName/ifx:Nickname | String |  | X | Segundo Nombre |
| ifx:CustId/ifx:CustName/ifx:LegalName | String |  | X | Segundo Apellido |
| ifx:EstablishDt | DateTime |  | X | Fecha de constitucion CDT. |
| ifx:DueDt | DateTime |  | X | Fecha de vencimiento CDT. |
| ifx:LegalName | String |  | X | Nombre Titular Principal Nuevo registrado |
| ifx:ChkBkId | String |  | X | Tipo de identificacion de titular Nuevo registrado |
| ifx:ChkNum | String |  | X | Numero de identificacion de titular Nuevo registrado |
| v1:JointholdersName[]/ifx:Name | String | X |  | Nombre Titular Adicional Nuevo |
| v1:JointholdersUidName[]/ifx:GovIssueIdentType | String | X |  | Tipo de identificacion de titular Nuevo |
| v1:JointholdersUidVal[]/ifx:IdentSerialNum | String | X |  | Numero de identificacion de titular Nuevo |
| ifx:BalType | String |  | X | Valor del UDF Naturaleza de FIRMAS |
| ifx:NoteDetail | String |  | X | Modo de operacion del CDT. Posibles Valores<br>S- Solo Hay un titular (Si el valor externo es nulo enviar este valor)<br>J- En Conjunto (Usar si se necesitan todas las firmas)<br>E- Cualquiera titular (Usar si se necesitan todas las firmas) |


### Ejemplo Mensaje de Respuesta Exitosa

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
   <soapenv:Body>
      <NS1:EndorsementCustomerDepositResponse xmlns:NS1="urn://grupoaval.com/accounts/v1/">
         <v1:EndorsementCustomerDepositRs xmlns:v1="urn://grupoaval.com/accounts/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
            <ifx:Status>
               <ifx:StatusCode>0</ifx:StatusCode>
               <ifx:Severity>Info</ifx:Severity>
               <ifx:StatusDesc>Transaccion Exitosa</ifx:StatusDesc>
               <ifx:AdditionalStatus>
                  <ifx:StatusCode>GW-SAV-03</ifx:StatusCode>
                  <ifx:StatusDesc>GW-SAV-03::La transaccion ha finalizado correctamente</ifx:StatusDesc>
               </ifx:AdditionalStatus>
            </ifx:Status>
            <ifx:RqUID>202511060002</ifx:RqUID>
            <ifx:MsgRqHdr>
               <ifx:ClientApp>
                  <ifx:Org>BPOP</ifx:Org>
                  <ifx:Name>CANALES</ifx:Name>
                  <ifx:Version>1</ifx:Version>
               </ifx:ClientApp>
               <v2:Channel>CANALES</v2:Channel>
               <ifx:BankInfo>
                  <ifx:BankIdType>1</ifx:BankIdType>
                  <ifx:BankId>0002</ifx:BankId>
                  <ifx:Name>CANALES</ifx:Name>
                  <ifx:BranchId>040</ifx:BranchId>
                  <ifx:BranchName/>
                  <ifx:City/>
                  <ifx:StateProv/>
                  <ifx:PostalCode/>
                  <ifx:Country/>
               </ifx:BankInfo>
               <v2:ClientDt>2025-10-06T09:29:35</v2:ClientDt>
               <v2:IPAddr>W000735GCC05</v2:IPAddr>
               <v2:SessKey>2</v2:SessKey>
               <ifx:UserId>
                  <ifx:CustPermId/>
                  <ifx:CustLoginId/>
                  <ifx:GovIssueIdent>
                     <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                     <ifx:IdentSerialNum>1000211100</ifx:IdentSerialNum>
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
               <v2:KeyAcctId>2</v2:KeyAcctId>
               <v2:Reverse>false</v2:Reverse>
               <v2:Language>ES-CO</v2:Language>
               <v2:NextDay>20251007 092935</v2:NextDay>
            </ifx:MsgRqHdr>
            <ifx:CustId>
               <ifx:CustPermId/>
               <ifx:CustLoginId/>
               <ifx:GovIssueIdent>
                  <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                  <ifx:IdentSerialNum>1000211100</ifx:IdentSerialNum>
                  <ifx:GovOrg/>
                  <ifx:GovOrgName/>
                  <ifx:GovRank/>
                  <ifx:StateProv/>
                  <ifx:Country/>
                  <ifx:Desc/>
                  <ifx:IssDt/>
                  <ifx:ExpDt/>
               </ifx:GovIssueIdent>
            </ifx:CustId>
         </v1:EndorsementCustomerDepositRs>
      </NS1:EndorsementCustomerDepositResponse>
   </soapenv:Body>
</soapenv:Envelope>
```

### Ejemplo Mensaje de Respuesta Error de Negocio

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
   <soapenv:Body>
      <NS1:EndorsementCustomerDepositResponse xmlns:NS1="urn://grupoaval.com/accounts/v1/">
         <v1:EndorsementCustomerDepositRs xmlns:v1="urn://grupoaval.com/accounts/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
            <ifx:Status>
               <ifx:StatusCode>100</ifx:StatusCode>
               <ifx:Severity>Error</ifx:Severity>
               <ifx:StatusDesc>No es posible procesar la transaccion Comuniquese con la Entidad.</ifx:StatusDesc>
               <ifx:AdditionalStatus>
                  <ifx:StatusCode>12</ifx:StatusCode>
                  <ifx:StatusDesc>ST-VALS-012::Valor 1 no valido para campo Renovacion automatica</ifx:StatusDesc>
               </ifx:AdditionalStatus>
            </ifx:Status>
            <ifx:RqUID>202511060002</ifx:RqUID>
            <ifx:MsgRqHdr>
               <ifx:ClientApp>
                  <ifx:Org>BPOP</ifx:Org>
                  <ifx:Name>CANALES</ifx:Name>
                  <ifx:Version>1</ifx:Version>
               </ifx:ClientApp>
               <v2:Channel>CANALES</v2:Channel>
               <ifx:BankInfo>
                  <ifx:BankIdType>1</ifx:BankIdType>
                  <ifx:BankId>0002</ifx:BankId>
                  <ifx:Name>CANALES</ifx:Name>
                  <ifx:BranchId>040</ifx:BranchId>
                  <ifx:BranchName/>
                  <ifx:City/>
                  <ifx:StateProv/>
                  <ifx:PostalCode/>
                  <ifx:Country/>
               </ifx:BankInfo>
               <v2:ClientDt>2025-10-06T09:29:35</v2:ClientDt>
               <v2:IPAddr>W000735GCC05</v2:IPAddr>
               <v2:SessKey>2</v2:SessKey>
               <ifx:UserId>
                  <ifx:CustPermId/>
                  <ifx:CustLoginId/>
                  <ifx:GovIssueIdent>
                     <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                     <ifx:IdentSerialNum>1000211100</ifx:IdentSerialNum>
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
               <v2:KeyAcctId>2</v2:KeyAcctId>
               <v2:Reverse>false</v2:Reverse>
               <v2:Language>ES-CO</v2:Language>
               <v2:NextDay>20251007 092935</v2:NextDay>
            </ifx:MsgRqHdr>
            <ifx:CustId>
               <ifx:CustPermId/>
               <ifx:CustLoginId/>
               <ifx:GovIssueIdent>
                  <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                  <ifx:IdentSerialNum>1000211100</ifx:IdentSerialNum>
                  <ifx:GovOrg/>
                  <ifx:GovOrgName/>
                  <ifx:GovRank/>
                  <ifx:StateProv/>
                  <ifx:Country/>
                  <ifx:Desc/>
                  <ifx:IssDt/>
                  <ifx:ExpDt/>
               </ifx:GovIssueIdent>
            </ifx:CustId>
         </v1:EndorsementCustomerDepositRs>
      </NS1:EndorsementCustomerDepositResponse>
   </soapenv:Body>
</soapenv:Envelope>
```

### Ejemplo Mensaje de Entrada
```json
X-RqUID: 1772740914957
X-Channel: BM
X-CompanyId: 0002
X-IdentSerialNum: 1029309203
X-IPAddr: 10.2.3.4
X-BankId: 0002
X-BankIdType: 1
X-BranchId: 001
X-ClientDt: 2026-03-05T16:19:00
X-NextDay: 2026-03-05T16:19:00
X-Reverse: false
X-Language: es_CO

{
  "ContactInfo": {
    "ContactId": 53
    }
}
```

### Codigos IFX de respuesta y error
| Codigo  | Severidad | Descripcion  | 
|:-------------:|:-------------:|-------------|
| 0     | info     | Transaccion Exitosa |
| 100      | error     | No es posible procesar la transaccion. Comuniquese con la entidad |

### Codigos HTTP de respuesta


WSDL:
| Codigo  | Descripcion  | 
|:-------------:|-------------|
| 200     | Transaccion Exitosa |
| 500 	  | Error interno en el servidor |