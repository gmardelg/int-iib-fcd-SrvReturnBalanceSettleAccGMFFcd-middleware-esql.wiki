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
 
| Campo | Valor |
|:------|:------|
| **Nombre Servicio** | SrvCreateContactAccountAST |
| **Nombre Técnico** | SrvCreateContactAccountAST<br>SrvCreateContactAccountASTFcdRest|
| **Operaciones del Servicio** | postCreateContactAccount |
| **Contexto del Servicio** | /customerManagement/v1/Affiliation/CreateContact |
| **Protocolo** | HTTPS |
| **Proyecto** | Best in Class - Agenda para Transferencias y Transferencias sin Inscripción|
| **Consumidor (Frontend)** | ADL (PB, BM) |
| **Proveedor (Backend)** | AST |
| **Contiene Reverso Manual** | No |
| **Contiene Reverso Automático** | No |
| **Contiene Orquestaciones** | No |
| **Tiene más de un componente simple** | No |
 
---
 
## Descripción del Servicio
 
El servicio **SrvCreateContactAccountAST** es una API **REST** que permite la creación de un contacto en la agenda de AST para posteriormente poder realizar transferencias con y sin inscripción.  
El servicio expone un método `POST` para recibir los datos del contacto destino a crear e invoca a los sistemas backend (AST), retornando un Id de Contacto asociado a la creación, el cual mediante operaciones posteriores permitirá hacer la administración de ese contacto.
 
---
 
### Diagrama de Arquitectura
```mermaid
architecture-beta
 
    group canal(cloud)[Canal]
    group banco_popular(cloud)[BANCO POPULAR]
   
 
    group seguridad_front(internet)[Seguridad Front] in banco_popular
    group integracion(server)[Integracion y Auditoria] in banco_popular
    group seguridad_back(server)[Integracion y Auditoria] in banco_popular
    group backends(cloud)[Backends] in banco_popular
    service canal1(server)[ADL] in canal
    service dp_front(internet)[Datapower Front] in seguridad_front
    service bus(server)[ESB] in integracion
    service auditoria(database)[BD Auditoria] in integracion
    service wsrr(disk)[WSRR] in integracion
    service dp_back(internet)[Datapower Legacy] in seguridad_back
    service backend2(cloud)[AST] in backends
 
    canal1:R <--> L:dp_front
    dp_front:B <--> T:bus
    bus:B --> T:auditoria
    bus:B --> T:wsrr
    bus:R <--> L:dp_back
    dp_back:R <--> L:backend2
```
---
 
### Diagrama de Secuencia
```mermaid
sequenceDiagram
    participant ADL
    participant DP_EXT as DP-EXT-BPOP
    participant BUS as BUS (IIB)
    participant DP_INT as DP-INT-BPOP
    participant AST
   
    ADL->>DP_EXT: Creación contacto
    DP_EXT->>BUS: Servicio: SrvCreateContactAccountAST <br/>Operación: postCreateContactAccount
    BUS->>DP_INT: createContact
    DP_INT->>AST: createContact
    AST-->>DP_INT: return
    DP_INT-->>BUS: return
    BUS-->>DP_EXT: return
    DP_EXT-->>ADL: return
```
---
 
### Diagrama de Componentes
 
```mermaid
graph LR
    Canal[«Canal»<br/>ADL]
    DP_Ext[«Datapower»<br/>Externo]
    Fcd[«Fcd»<br/>SrvCreateContactAccountASTFcdRest]
    Atm[«Atm»<br/>SrvCreateContactAccountAST]
    AST[«Proveedor»<br/>AST]
    DP_Int[«Datapower»<br/>Interno]
   
    Canal <-->|HTTPS/REST| DP_Ext
    DP_Ext <-->|Petición/Respuesta| Fcd
    Fcd <-->|MQ| Atm
    Atm <-->|REST / Post| DP_Int
    DP_Int <-->|Petición/Respuesta| AST
   
    subgraph ESB
        Fcd
        Atm
    end
```
---

### Descripcion del Diagrama de interaccion de Componentes


| Tipo  | Nombre | Descripcion | 
|---|---|---|
| Fachada | SrvReturnBalanceSettleAccGMFFcd | Aplicación para exponer la funcionalidad  |
| Atómico (específico) | SrvReturnBalanceSettleAccGMF | Devolución de Saldo GMF a clientes con cuentas saldadas o por saldar  |
| Atómico (específico) | SrvReturnBalanceSettleAccGMFRev | Reverso devolución de Saldo GMF a clientes con cuentas saldadas o por saldar  |
| Atómico (específico) | SrvReturnBalanceSettleAccGMFAST | Actualizacion de devolución de Saldo GMF |
| Atómico (Orquestador) | SrvReturnBalanceSettleAccGMFOrch | Aplicación para orquestar la funcionalidad  |
| Atómico (Adaptador) | AdapterJMSFC_CORE | Adaptador de conexión JMS de Flexcube  |

## Especificación Detallada del Servicio

### Descripción Mensaje de Entrada Header

### Tabla de Campos XML

|  Xpath Campo | Tipo (Longitud)  | Obligatorio  |  Opcional | Descripción  |
|---|---|---|---|---|
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:RqUID | String | X |   | Identificador único de la transacción  |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | String | X |   | Constante  Debe venir con "Bpop" |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | String | X |   | Constante Debe venir con "Bpop"  |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | String | X |   | Versión del aplicativo en este caso Se debe colocar "1.0"  |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/v2:Channel | String | X |   | Se debe enviar el canal consumidor |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId | String | X |   | Codigo Banco |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:Name | String | X |   | Nombre Banco |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId | String | X |   | Codigo Oficina |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/v2:ClientDt | DateTime |  | X  | Fecha en que se realiza la transacción, con formato timestamp con milisegundos |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/v2:IPAddr | String | X |   | IP de donde se consume el servicio |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType | String | X |   | Tipo de documento del operador que consume el servicio |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum | String | X |   | Número de documento del operador que consume el servicio |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/v2:Reverse | Boolean | X |   | Indicador de Reverso de la transacción. Constante False |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/v2:Language | String | X |   | Constante es_CO |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/v2:NextDay | DateTime |  |  X | Fecha del día siguiente en format timestamp con milisegundos  |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType | String | X |   | Tipo de identificación del clientes  |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum | String | X |   | Tipo de identificación del clientes  |

#### Descripción Mensaje De Entrada  Body

|  Xpath Campo | Tipo (Longitud)  | Obligatorio  |  Opcional | Descripción  |
|---|---|---|---|---|
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:ProductId/ifx:Concept | String | X |   | Tipo Concepto, Se Usara solo dos valores estandar: SE: Saldo Efectivo, DD:Debito DIAN|
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:ProductId/ifx:AccountNumber | String | X |   | Número de Cuenta |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:ProductId/ifx:Amt | Decimal | X |   | Monto de la transacción|
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:ProductId/ifx:BranchId | String | X |   | Oficina de la cuenta principal de la transacción |


### Ejemplo Mensaje de Entrada

```xml

<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:v1="urn://grupoaval.com/accounts/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
   <soapenv:Header/>
   <soapenv:Body>
      <v1:addRtnBcSettleAccGMFRequest>
         <v1:RtnBcSettleAccGMFRq>
           <ifx:RqUID xmlns:ifx="urn://grupoaval.com/xsd/ifx/">${=java.lang.System.currentTimeMillis()}</ifx:RqUID>
            <ifx:MsgRqHdr xmlns:ifx="urn://grupoaval.com/xsd/ifx/">
                <ifx:ClientApp>
                    <ifx:Org>BPOP</ifx:Org>
                    <ifx:Name>CANALES</ifx:Name>
                    <ifx:Version>1</ifx:Version>
                </ifx:ClientApp>
                <v2:Channel xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">CANALES</v2:Channel>
                <ifx:BankInfo>
                    <ifx:BankId>0002</ifx:BankId>
                    <ifx:Name>BPOP</ifx:Name>
                    <ifx:BranchId>089</ifx:BranchId>
                </ifx:BankInfo>
                <v2:ClientDt xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">2024-03-08T10:00:00</v2:ClientDt>
                <v2:IPAddr xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">1</v2:IPAddr>
                <ifx:UserId>
                    <ifx:GovIssueIdent>
                        <ifx:GovIssueIdentType>CC</ifx:GovIssueIdentType>
                        <ifx:IdentSerialNum>79641609B</ifx:IdentSerialNum>
                    </ifx:GovIssueIdent>
                </ifx:UserId>
                <v2:Reverse xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">false</v2:Reverse>
                <v2:Language xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">ES</v2:Language>
                <v2:NextDay xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">2021-07-16T17:14:59.489-05:00</v2:NextDay>
            </ifx:MsgRqHdr>
            <ifx:CustId xmlns:ifx="urn://grupoaval.com/xsd/ifx/">
                <ifx:GovIssueIdent>
                    <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                    <ifx:IdentSerialNum>79641609</ifx:IdentSerialNum>
                </ifx:GovIssueIdent>
            </ifx:CustId>
            <ifx:ProductId>
               <ifx:Concept>DD</ifx:Concept>
               <ifx:AccountNumber>500800393227</ifx:AccountNumber>               
               <ifx:Amt>1000</ifx:Amt>
            </ifx:ProductId>
         </v1:RtnBcSettleAccGMFRq>
      </v1:addRtnBcSettleAccGMFRequest>
   </soapenv:Body>
</soapenv:Envelope>

```

### Descripción Mensaje de Salida

### Tabla de Campos XML - Respuesta

| XPath Campo | Tipo (Longitud) | Obligatorio | Opcional | Descripción |
|-------------|------------------|-----|-------------|-------------|
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:StatusCode | Long | X |  |Código de respuesta de transacción. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:Severity | String | X |  | Info |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:StatusDesc | String | X |  | Descripción del estado de la consulta, si fue exitosa o ocurrió algún error. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:StatusCode | Long | X |  | Código del estado de la consulta |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:AdditionalStatus/ifx:StatusDesc | String | X | | Descripción del estado de la consulta **Mensaje cuando la transacción se realizó correctamente** |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:RqUID | String | X |  | Identificador de la petición, corresponde a un eco de RqUID |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | String | X |  | Es un eco del campo **Org** del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | String | X |  | Es un eco del campo **Name** del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | String | X |  | Es un eco del campo **Version** del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:ClientApp/ifx:Channel | String | X |  | Es un eco del campo **Channel** del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId | String | X |  | Es un eco del campo **BankId** del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:ClientDt | String | X |  | Fecha de la transacción |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:IPAddr | String | X |  | Es un eco del campo **IPAddr** del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:SessKey | String | X |  | Es un eco del campo SessKey del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssuedIdentType | String | X |  | Es un eco del campo **GovIssuedIdentType** del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:UserId/ifx:IdentSerialNum | String | X |  | Es un eco del campo **IdentSerialNum** del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:Reverse | Boolean | X |  | Es un eco del campo **Reverse** del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:Language | String | X |  | Es un eco del campo **Language** del mensaje de solicitud. |
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:MsgRqHdr/ifx:NextDay | String | X |  | Es un eco del campo **NextDay** del mensaje de solicitud. |

### Descripción Mensaje De Salida  Body

|  Xpath Campo | Tipo (Longitud)  | Obligatorio  |  Opcional | Descripción  |
|---|---|---|---|---|
| soapenv:Envelope/soapenv:Body/v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:ProductId/ifx:CommisionValue | String|  | X | Valor de Comision  |

### Ejemplo Mensaje de Respuesta Exitosa

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
   <soapenv:Body>
      <NS1:addRtnBcSettleAccGMFResponse xmlns:NS1="urn://grupoaval.com/accounts/v1/">
         <v1:RtnBcSettleAccGMFRs xmlns:v1="urn://grupoaval.com/accounts/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
            <ifx:Status>
               <ifx:StatusCode>0</ifx:StatusCode>
               <ifx:Severity>Info</ifx:Severity>
               <ifx:StatusDesc>Transaccion Exitosa</ifx:StatusDesc>
               <ifx:AdditionalStatus>
                  <ifx:StatusCode>03</ifx:StatusCode>
                  <ifx:StatusDesc>GW-SAV-03::La transacción ha finalizado correctamente</ifx:StatusDesc>
               </ifx:AdditionalStatus>
            </ifx:Status>
            <ifx:RqUID>1743196487005</ifx:RqUID>
            <ifx:MsgRqHdr>
               <ifx:ClientApp>
                  <ifx:Org>BPOP</ifx:Org>
                  <ifx:Name>CANALES</ifx:Name>
                  <ifx:Version>1</ifx:Version>
               </ifx:ClientApp>
               <v2:Channel>CANALES</v2:Channel>
               <ifx:BankInfo>
                  <ifx:BankId>0002</ifx:BankId>
                  <ifx:Name>BPOP</ifx:Name>
                  <ifx:BranchId>025</ifx:BranchId>
               </ifx:BankInfo>
               <v2:ClientDt>2024-03-08T10:00:00</v2:ClientDt>
               <v2:IPAddr>1</v2:IPAddr>
               <ifx:UserId>
                  <ifx:GovIssueIdent>
                     <ifx:GovIssueIdentType>CC</ifx:GovIssueIdentType>
                     <ifx:IdentSerialNum>79641609B</ifx:IdentSerialNum>
                  </ifx:GovIssueIdent>
               </ifx:UserId>
               <v2:Reverse>false</v2:Reverse>
               <v2:Language>ES</v2:Language>
               <v2:NextDay>2025-03-28T16:14:47.483479-05:00</v2:NextDay>
            </ifx:MsgRqHdr>
            <ifx:MsgRsHdr>
               <ifx:TxCostAmt>
                  <ifx:CurAmt>
                     <ifx:Amt>0</ifx:Amt>
                     <ifx:CurCode>COP</ifx:CurCode>
                  </ifx:CurAmt>
               </ifx:TxCostAmt>
               <ifx:EffDt>2025-03-28T16:14:47.483479-05:00</ifx:EffDt>
               <ifx:RemainRec>false</ifx:RemainRec>
            </ifx:MsgRsHdr>
            <ifx:CustId>
               <ifx:GovIssueIdent>
                  <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                  <ifx:IdentSerialNum>79641609</ifx:IdentSerialNum>
               </ifx:GovIssueIdent>
            </ifx:CustId>
            <ifx:ProductId>
               <ifx:CommisionValue>0</ifx:CommisionValue>
            </ifx:ProductId>
         </v1:RtnBcSettleAccGMFRs>
      </NS1:addRtnBcSettleAccGMFResponse>
   </soapenv:Body>
</soapenv:Envelope>
```

### Ejemplo Mensaje de Respuesta Error de Negocio

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
   <soapenv:Body>
      <NS1:addRtnBcSettleAccGMFResponse xmlns:NS1="urn://grupoaval.com/accounts/v1/">
         <v1:RtnBcSettleAccGMFRs xmlns:v1="urn://grupoaval.com/accounts/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
            <ifx:Status>
               <ifx:StatusCode>0</ifx:StatusCode>
               <ifx:Severity>Error</ifx:Severity>
               <ifx:StatusDesc>No es posible procesar la transacción. Comuníquese con la Entidad.</ifx:StatusDesc>
               <ifx:AdditionalStatus>
                  <ifx:StatusCode>18</ifx:StatusCode>
                  <ifx:StatusDesc>DE-TUD-018::La fecha de inicio de producto es posterior a la fecha de alta</ifx:StatusDesc>
               </ifx:AdditionalStatus>
            </ifx:Status>
            <ifx:RqUID>1743004514758</ifx:RqUID>
            <ifx:MsgRqHdr>
               <ifx:ClientApp>
                  <ifx:Org>BPOP</ifx:Org>
                  <ifx:Name>CANALES</ifx:Name>
                  <ifx:Version>1</ifx:Version>
               </ifx:ClientApp>
               <v2:Channel>CANALES</v2:Channel>
               <ifx:BankInfo>
                  <ifx:BankId>0002</ifx:BankId>
                  <ifx:Name>BPOP</ifx:Name>
                  <ifx:BranchId>089</ifx:BranchId>
               </ifx:BankInfo>
               <v2:ClientDt>2024-03-08T10:00:00</v2:ClientDt>
               <v2:IPAddr>1</v2:IPAddr>
               <ifx:UserId>
                  <ifx:GovIssueIdent>
                     <ifx:GovIssueIdentType>CC</ifx:GovIssueIdentType>
                     <ifx:IdentSerialNum>79641609B</ifx:IdentSerialNum>
                  </ifx:GovIssueIdent>
               </ifx:UserId>
               <v2:Reverse>false</v2:Reverse>
               <v2:Language>ES</v2:Language>
               <v2:NextDay>2025-03-26T10:55:15.675747-05:00</v2:NextDay>
            </ifx:MsgRqHdr>
            <ifx:MsgRsHdr>
               <ifx:TxCostAmt>
                  <ifx:CurAmt>
                     <ifx:Amt>0</ifx:Amt>
                     <ifx:CurCode>COP</ifx:CurCode>
                  </ifx:CurAmt>
               </ifx:TxCostAmt>
               <ifx:EffDt>2025-03-26T10:55:15.675747-05:00</ifx:EffDt>
               <ifx:RemainRec>false</ifx:RemainRec>
            </ifx:MsgRsHdr>
            <ifx:CustId>
               <ifx:GovIssueIdent>
                  <ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
                  <ifx:IdentSerialNum>79641609</ifx:IdentSerialNum>
               </ifx:GovIssueIdent>
            </ifx:CustId>
         </v1:RtnBcSettleAccGMFRs>
      </NS1:addRtnBcSettleAccGMFResponse>
   </soapenv:Body>
</soapenv:Envelope>


```
### Códigos IFX de respuesta y error
| Código  | Severidad | Descripción  | 
|:-------------:|:-------------:|-------------|
| 0     | info     | Transacción Exitosa |
| 100      | error     | No es posible procesar la transacción. Comuniquese con la entidad |
| 2323      | error     | Error al validar numero de cuenta. |

### Códigos HTTP de respuesta

| Código  | Descripción  | 
|:-------------:|-------------|
| 200     | Transacción Exitosa |
| 500 	  | Error interno en el servidor |