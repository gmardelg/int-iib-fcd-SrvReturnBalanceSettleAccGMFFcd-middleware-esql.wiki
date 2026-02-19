# Tabla de Contenido

- [Tabla de Contenido](#tabla-de-contenido)

  - [Introducción](#introducción)

    - [Información General](#información-general)

  - [Descripción del Servicio](#descripción-del-servicio)

    - [Diagrama de Arquitectura](#diagrama-de-arquitectura)

    - [Diagrama de Secuencia](#diagrama-de-secuencia)

    - [Diagrama de Componentes](#diagrama-de-componentes)

    - [Descripcion del Diagrama de interaccion de Componentes](#descripcion-del-diagrama-de-interaccion-de-componentes)

  - [Especificación Detallada del Servicio](#especificación-detallada-del-servicio)

    - [Descripción Mensaje de Entrada](#descripción-mensaje-de-entrada)

    - [Tabla de Campos XML](#tabla-de-campos-xml)

    - [Ejemplo Mensaje de Entrada](#ejemplo-mensaje-de-entrada)

    - [Descripción Mensaje de Salida](#descripción-mensaje-de-salida)

    - [Tabla de Campos XML - Respuesta](#tabla-de-campos-xml---respuesta)

    - [Ejemplo Mensaje de Respuesta Exitosa](#ejemplo-mensaje-de-respuesta-exitosa)

    - [Ejemplo Mensaje de Respuesta Error de Negocio](#ejemplo-mensaje-de-respuesta-error-de-negocio)

    - [Códigos IFX de respuesta y error](#códigos-ifx-de-respuesta-y-error)

    - [Códigos HTTP de respuesta](#códigos-http-de-respuesta)


## Introduccion

### Informacion General

| Nombre Servicio  | AccountInquiryBySofia |

|---|---|

| Nombre Técnico | SrvCustomerAccountsInquiriesFlexcube<br>SrvCustomerAccountsInquiriesSoap_Fcd |

| Operaciones del Servicio | AccountInquiryBySofia  |

| Contexto del Servicio | accounts/SSL/AccountInquiryBySofia |

| Proyecto  | ESB Banco Popular |

| Consumidor (Frontend)  | SOFIA |

| Proveedor (Backend) | Flexcube  |

| Contiene Reverso Manual | No  |

| Contiene Reverso Automático | No |

| Contiene Orquestaciones | No |

| Tiene más de un componente simple | No |

## Descripcion del Servicio

Servicio encargado de Consultar Cuentas de un Cliente desde el canal SOFIA a través de la convivencia de los diferentes aplicativos (SOFIA y FlexCube FC) que intervienen en estos procesos.

### Diagrama de Arquitectura

```mermaid

architecture-beta

    group canal(cloud)[Canal]

    group banco_popular(cloud)[BANCO POPULAR]

    group backends(cloud)[Backends]

    group seguridad_front(internet)[Seguridad Front] in banco_popular

    group integracion(server)[Integracion y Auditoria] in banco_popular

    service canal1(server)[SOFIA] in canal

    service dp_front(internet)[Datapower Front] in seguridad_front

    service bus(server)[ESB] in integracion

    service auditoria(database)[BD Auditoria] in integracion

    service wsrr(disk)[WSRR] in integracion

    service backend1(cloud)[Flexcube] in backends

    canal1:R --> T:dp_front

    dp_front:B --> T:bus

    bus:B --> T:auditoria

    bus:B --> T:wsrr

    bus:R --> L:backend1

```

### Diagrama de Secuencia

```mermaid

sequenceDiagram

    title Secuencia de integración - SOFIA > BUS > Flexcube

    actor SOFIA

    participant Dp as Datapower Front

    participant Bus as ESB

    participant B1 as Flexcube

    SOFIA->>Dp: getAccountRequest

    Dp->>Bus: getAccountRequest

    Bus->>B1: FCUBS_REQ_ENV

    B1-->>Bus: FCUBS_RES_ENV

    Bus-->>Dp: getAccountResponse

    Dp-->>SOFIA: getAccountResponse

```

### Diagrama de Componentes

```mermaid

graph LR

    Client[SOFIA]

    Server[Datapower Front]

    Client -->| HTTPS/Soap | Server

    Server -->|Request| SrvCustomerAccountsInquiriesSoap_Fcd

    SrvCustomerAccountsInquiriesSoap_Fcd -->|MQ| App1[SrvCustomerAccountsInquiriesFlexcube]

    App1 -->|Peticion/Respuesta| Flexcube

    subgraph ESB

        SrvCustomerAccountsInquiriesSoap_Fcd

        App1

    end

```

### Descripcion del Diagrama de interaccion de Componentes

| Tipo  | Nombre | Descripcion |

|---|---|---|

| Fachada | SrvCustomerAccountsInquiriesSoap_Fcd | Encarga de exponer la Consultar Cuentas de un Cliente desde el canal SOFIA a través de la convivencia de los diferentes aplicativos (SOFIA y FlexCube FC) que intervienen en estos procesos. |

| Atomico | SrvCustomerAccountsInquiriesFlexcube | Encarga de la logica y comunicacion con Flexcube |


## Especificacion Detallada del Servicio

### Descripcion Mensaje de Entrada

WSDL:

### Tabla de Campos XML

XPath Base: soapenv:Body/v1:getAccountRequest/v1:AcctInqRq/

| Xpath Campo | Tipo (Longitud) | Obligatorio | Opcional | Descripción |

|-------------|-----------------|-------------|----------|-------------|

| ifx:RqUID | string | X |  | Identificador único de la transacción |

| ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | string |  | X | Código único asignado a la aplicación. Constante BPOP |

| ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | string |  | X | Código aplicación. Constante Canales |

| ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | string |  | X | Version |

| ifx:MsgRqHdr/v2:Channel | string |  | X | Canal de origen |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType | string |  | X | Señal que indica la jornada. Jornada normal (1), Jornada adicional (2) |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId | string | X |  | Código Banco. Constante 0002 |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:RefInfo/ifx:RefType | string | X |  | Etiqueta asociada a datos de Referencia. |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:RefInfo/ifx:RefId | string | X |  | Valor asociado a datos de Referencia. |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:Name | string |  | X | Nombre del Banco. |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId | string |  | X | Identificador de la Oficina donde se realizó la solicitud (campo requerido por el Back-end y para efecto de trazabilidad). |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchName | string |  | X | Nombre de la Oficina. |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:City | string |  | X | Ciudad |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:StateProv | string |  | X | Estado / Provincia / Departamento. |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:PostalCode | string |  | X | Código Postal. |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:Country | string |  | X | País. |

| ifx:MsgRqHdr/v2:ClientDt | dateTime |  | X | Fecha y hora en que se realiza la transacción, con formato timestamp con milisegundos. |

| ifx:MsgRqHdr/v2:IPAddr | string |  | X | IP desde donde se consume el servicio. |

| ifx:MsgRqHdr/v2:SessKey | string |  | X | Clave. |

| ifx:MsgRqHdr/ifx:UserId/ifx:CustPermId | string |  | X | Id permanente del Usuario |

| ifx:MsgRqHdr/ifx:UserId/ifx:CustLoginId | string |  | X | Id login usuario |

| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string |  | X | Tipo de documento del usuario u operador que consume el servicio. |

| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum | string |  | X | Número de documento del operador que consume el servicio. |

| ifx:MsgRqHdr/v2:KeyAcctId | string |  | X | Valor señal de supervisión. Puede tomar los valores SI(1) o NO(2) |

| ifx:MsgRqHdr/v2:Reverse | boolean | X |  | Indicador de Reverso (por defecto tendrá el valor Constante false). Cuando se deba enviar un reverso manual será necesario enviar el valor true. |

| ifx:MsgRqHdr/v2:Language | string | X |  | Idioma (por defecto tendrá el valor Constante ES). |

| ifx:MsgRqHdr/v2:NextDay | dateTime |  | X | Fecha del día siguiente en formato timestamp con milisegundos. |

| ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string |  | X | Tipo de documento del cliente. |

| ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum | string |  | X | Número de documento del cliente. Se debe incluir el dígito de chequeo si este aplica (si el cliente es de Tipo de identificación 3) |


### Ejemplo Mensaje de Entrada

```xml
<soapenv:Envelope xmlns:soapenv="[http://schemas.xmlsoap.org/soap/envelope/"](http://schemas.xmlsoap.org/soap/envelope/%22) xmlns:v1="urn://grupoaval.com/accounts/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
<soapenv:Header/>
<soapenv:Body>
<v1:getAccountRequest>
<v1:AcctInqRq>
<ifx:RqUID>1770395431345</ifx:RqUID>
<ifx:MsgRqHdr>
<ifx:ClientApp>
<ifx:Org>BPOP</ifx:Org>
<ifx:Name>Canales</ifx:Name>
<ifx:Version>1</ifx:Version>
</ifx:ClientApp>
<v2:Channel>Canales</v2:Channel>
<ifx:BankInfo>
<ifx:BankIdType>1</ifx:BankIdType>
<ifx:BankId>0002</ifx:BankId>
<ifx:RefInfo>
<ifx:RefType/>
<ifx:RefId/>
</ifx:RefInfo>
<ifx:Name>BPOP</ifx:Name>
<ifx:BranchId>080</ifx:BranchId>
</ifx:BankInfo>
<v2:ClientDt>2014-12-16T08:41:56-05:00</v2:ClientDt>
<v2:IPAddr>10.0.0.1</v2:IPAddr>
<ifx:UserId>
<ifx:GovIssueIdent>
<ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
<ifx:IdentSerialNum>53214658</ifx:IdentSerialNum>
</ifx:GovIssueIdent>
</ifx:UserId>
<v2:KeyAcctId>1</v2:KeyAcctId>
<v2:Reverse>false</v2:Reverse>
<v2:Language>es_CO</v2:Language>
<v2:NextDay>2014-12-17T08:41:56-05:00</v2:NextDay>
</ifx:MsgRqHdr>
<ifx:CustId>
<ifx:GovIssueIdent>
<ifx:GovIssueIdentType>1</ifx:GovIssueIdentType>
<ifx:IdentSerialNum>1010020134</ifx:IdentSerialNum>
</ifx:GovIssueIdent>
</ifx:CustId>
</v1:AcctInqRq>
</v1:getAccountRequest>
</soapenv:Body>
</soapenv:Envelope>

```

### Descripcion Mensaje de Salida

### Tabla de Campos XML - Respuesta

XPath base: soapenv:Body/v1:getAccountResponse/v1:AcctInqRs/

| Xpath Campo | Tipo (Longitud) | Obligatorio | Opcional | Descripción |

|-------------|-----------------|-------------|----------|-------------|

| ifx:Status/ifx:StatusCode | long | X |  | Código de respuesta de transacción |

| ifx:Status/ifx:Severity | string |  | X | Severidad del error |

| ifx:Status/ifx:StatusDesc | string |  | X | Descripción del estado de la consulta, si fue exitosa u ocurrió algún error |

| ifx:Status/ifx:AdditionalStatus/ifx:StatusCode | long |  | X | Código de respuesta de la transacción en el BackEnd |

| ifx:Status/ifx:AdditionalStatus/ifx:StatusDesc | string |  | X | Descripción de respuesta de la transacción en el BackEnd |

| ifx:RqUID | string | X |  | Numero de la transaccion |

| ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | string |  | X | Es un eco del campo Org del mensaje de solicitud |

| ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | string |  | X | Es un eco del campo Name del mensaje de solicitud |

| ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | string |  | X | Es un eco del campo Version del mensaje de solicitud |

| ifx:MsgRqHdr/v2:Channel | string |  | X | Es un eco del campo Channel del mensaje de solicitud |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType | string |  | X | Es un eco del campo BankIdType del mensaje de solicitud |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId | string | X |  | Es un eco del campo BankId del mensaje de solicitud |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:RefInfo/ifx:RefType | string | X |  | Es un eco del campo RefType del mensaje de solicitud |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:RefInfo/ifx:RefId | string | X |  | Es un eco del campo RefId del mensaje de solicitud |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:Name | string |  | X | Es un eco del campo Name del mensaje de solicitud |

| ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId | string |  | X | Es un eco del campo BranchId del mensaje de solicitud |

| ifx:MsgRqHdr/v2:ClientDt | dateTime |  | X | Es un eco del campo ClientDt del mensaje de solicitud |

| ifx:MsgRqHdr/v2:IPAddr | string |  | X | Es un eco del campo IPAddr del mensaje de solicitud |

| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string |  | X | Es un eco del campo GovIssueIdentType del mensaje de solicitud |

| ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum | string |  | X | Es un eco del campo IdentSerialNum del mensaje de solicitud |

| ifx:MsgRqHdr/v2:KeyAcctId | string |  | X | Es un eco del campo KeyAcctId del mensaje de solicitud |

| ifx:MsgRqHdr/v2:Reverse | boolean | X |  | Es un eco del campo Reverse del mensaje de solicitud |

| ifx:MsgRqHdr/v2:Language | string | X |  | Es un eco del campo Languaje del mensaje de solicitud |

| ifx:MsgRqHdr/v2:NextDay | dateTime |  | X | Es un eco del campo NextDay del mensaje de solicitud |

| ifx:MsgRsHdr/ifx:TxCostAmt/ifx:CurAmt/ifx:Amt | decimal |  | X | Es un eco del campo Amt del mensaje de solicitud |

| ifx:MsgRsHdr/ifx:TxCostAmt/ifx:CurAmt/ifx:CurCode | string |  | X | Es un eco del campo CurCode del mensaje de solicitud |

| ifx:MsgRsHdr/ifx:EffDt | string |  | X | Es un eco del campo EffDt del mensaje de solicitud |

| ifx:MsgRsHdr/ifx:RemainRec | boolean |  | X | Es un eco del campo RemainRec del mensaje de solicitud|

| ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType | string |  | X | Es un eco del campo GovIssueIdenType del mensaje de solicitud |

| ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum | string |  | X | Es un eco del campo IdentSerialNum del mensaje de solicitud|

| ifx:BranchId | string |  | X | Oficina de Vinculación |

| ifx:ProductId[]/ifx:AccountNumber | string |  | X | Número de cuenta |

| ifx:ProductId[]/ifx:ClientID | string |  | X | Número de cliente Flexcube |

| ifx:ProductId[]/ifx:AcctType | string |  | X | Tipo de cuenta ( S para Ahorros , U para Corriente, Y para CDTS) |

| ifx:ProductId[]/ifx:AccountName | string |  | X | Nombre de cuenta |

| ifx:ProductId[]/ifx:Name | string |  | X | Nombre del Cliente |

| ifx:ProductId[]/ifx:Amt | decimal |  | X | Saldo de la total de la cuenta |

| ifx:ProductId[]/ifx:AvailableAmt | decimal |  | X | Saldo disponible de la cuenta |

| ifx:ProductId[]/ifx:Desc | string |  | X | Estado de la cuenta |

| ifx:ProductId[]/ifx:IssDt | string |  | X | Fecha último movimiento de la cuenta |

| ifx:ProductId[]/ifx:StartDt | string |  | X | Fecha apertura de la cuenta |

| ifx:ProductId[]/ifx:BranchId | string |  | X | Oficina del producto |

| ifx:ProductId[]/ifx:AccountClass | string |  | X | Clase de cuenta del producto |

| ifx:ProductId[]/ifx:Category | string |  | X | Descripción de la clase de cuenta del producto |

| ifx:ProductId[]/ifx:EffDt | string |  | X | Fecha vencimiento del CDT |

| ifx:ProductId[]/ifx:Channel | string |  | X | Canal donde fue constituido administrativamente el CDT |

| ifx:ProductId[]/ifx:PmtType | string |  | X | Indica el modo de pago para la consitución financiera. S-Cuenta de Ahorros. C para Efectivo, Q para Cheque. G Para cuenta contable (incluye cuenta SFB). |

| ifx:ProductId[]/ifx:XferId | string |  | X | Periodos pendientes por pagar del CDT.|

| ifx:ProductId[]/ifx:FirstBeneficiaryName | string |  | X | Nombre del Primer titular adicional |

| ifx:ProductId[]/ifx:FirstBeneficiaryType | string |  | X | Tipo de identificación del Primer titular adicional |

| ifx:ProductId[]/ifx:FirstBeneficiaryIdNum | string |  | X | Número de identificación del Primer titular adicional |

| ifx:ProductId[]/ifx:SecondBeneficiaryName | string |  | X | Nombre del Segundo titular adicional |

| ifx:ProductId[]/ifx:SecondBeneficiaryType | string |  | X | Tipo de identificación del Segundo titular adicional |

| ifx:ProductId[]/ifx:SecondBeneficiaryIdNum | string |  | X | Número de identificación del Segundo titular adicional |


### Ejemplo Mensaje de Respuesta Exitosa

```xml
<soapenv:Envelope xmlns:soapenv="[http://schemas.xmlsoap.org/soap/envelope/">](http://schemas.xmlsoap.org/soap/envelope/%22%3E)
<soapenv:Body>
<NS1:getAccountResponse xmlns:NS1="urn://grupoaval.com/accounts/v1/">
<v1:AcctInqRs xmlns:v1="urn://grupoaval.com/accounts/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
<ifx:Status>
<ifx:StatusCode>0</ifx:StatusCode>
<ifx:Severity>Info</ifx:Severity>
<ifx:StatusDesc>Transaccion Exitosa</ifx:StatusDesc>
<ifx:AdditionalStatus>
<ifx:StatusCode>23</ifx:StatusCode>
<ifx:StatusDesc>ST-SAVE-023::El registro se ha recuperado correctamente</ifx:StatusDesc>
</ifx:AdditionalStatus>
</ifx:Status>
<ifx:RqUID>1686813104690</ifx:RqUID>
<NS3:MsgRqHdr xmlns:NS3="urn://grupoaval.com/xsd/ifx/">
<NS3:ClientApp>
<NS3:Org>BPOP</NS3:Org>
<NS3:Name>Canales</NS3:Name>
<NS3:Version>1</NS3:Version>
</NS3:ClientApp>
<NS4:Channel xmlns:NS4="urn://grupoaval.com/xsd/ifx/v2/">Canales</NS4:Channel>
<NS3:BankInfo>
<NS3:BankIdType>1</NS3:BankIdType>
<NS3:BankId>0002</NS3:BankId>
<NS3:RefInfo>
<NS3:RefType/>
<NS3:RefId/>
</NS3:RefInfo>
<NS3:Name>BPOP</NS3:Name>
<NS3:BranchId>080</NS3:BranchId>
</NS3:BankInfo>
<NS5:ClientDt xmlns:NS5="urn://grupoaval.com/xsd/ifx/v2/">2014-12-16T08:41:56-05:00</NS5:ClientDt>
<NS6:IPAddr xmlns:NS6="urn://grupoaval.com/xsd/ifx/v2/">10.0.0.1</NS6:IPAddr>
<NS3:UserId>
<NS3:GovIssueIdent>
<NS3:GovIssueIdentType>1</NS3:GovIssueIdentType>
<NS3:IdentSerialNum>53214658</NS3:IdentSerialNum>
</NS3:GovIssueIdent>
</NS3:UserId>
<NS7:KeyAcctId xmlns:NS7="urn://grupoaval.com/xsd/ifx/v2/">1</NS7:KeyAcctId>
<NS8:Reverse xmlns:NS8="urn://grupoaval.com/xsd/ifx/v2/">false</NS8:Reverse>
<NS9:Language xmlns:NS9="urn://grupoaval.com/xsd/ifx/v2/">es_CO</NS9:Language>
<NS10:NextDay xmlns:NS10="urn://grupoaval.com/xsd/ifx/v2/">2023-06-15T02:11:45.485173-05:00</NS10:NextDay>
</NS3:MsgRqHdr>
<ifx:MsgRsHdr>
<ifx:TxCostAmt>
<ifx:CurAmt>
<ifx:Amt>0</ifx:Amt>
<ifx:CurCode>COP</ifx:CurCode>
</ifx:CurAmt>
</ifx:TxCostAmt>
<ifx:EffDt>2023-06-15T02:11:45.485173-05:00</ifx:EffDt>
<ifx:RemainRec>false</ifx:RemainRec>
</ifx:MsgRsHdr>
<NS11:CustId xmlns:NS11="urn://grupoaval.com/xsd/ifx/">
<NS11:GovIssueIdent>
<NS11:GovIssueIdentType>1</NS11:GovIssueIdentType>
<NS11:IdentSerialNum>1026270978</NS11:IdentSerialNum>
</NS11:GovIssueIdent>
</NS11:CustId>
<ifx:BranchId>001</ifx:BranchId>
<ifx:ProductId[]>
<ifx:AccountNumber>500800067142</ifx:AccountNumber>
<ifx:AcctType>AHORRO</ifx:AcctType>
<ifx:AccountName>Test Account for Customer 1026270978</ifx:AccountName>
<ifx:Name>Joh 1026270978 TEST 1026270978 ORA</ifx:Name>
<ifx:Amt>31321500.5</ifx:Amt>
<ifx:AvailableAmt>165813.06</ifx:AvailableAmt>
<ifx:Desc>INACTIVA</ifx:Desc>
<ifx:IssDt>2021-03-15</ifx:IssDt>
<ifx:StartDt>2019-02-04</ifx:StartDt>
<ifx:BranchId>025</ifx:BranchId>
<ifx:AccountClass>581</ifx:AccountClass>
<ifx:Category>Cuenta Nómina</ifx:Category>
</ifx:ProductId[]>
<ifx:ProductId[]>
<ifx:AccountNumber>500800396527</ifx:AccountNumber>
<ifx:AcctType>AHORRO</ifx:AcctType>
<ifx:AccountName>SERGIO LUIS CORONADO PONSON</ifx:AccountName>
<ifx:Name>Joh 1026270978 TEST 1026270978 ORA</ifx:Name>
<ifx:Amt>142262.88</ifx:Amt>
<ifx:AvailableAmt>2262.88</ifx:AvailableAmt>
<ifx:Desc>INACTIVA</ifx:Desc>
<ifx:IssDt>2021-05-10</ifx:IssDt>
<ifx:StartDt>2020-09-28</ifx:StartDt>
<ifx:BranchId>480</ifx:BranchId>
<ifx:AccountClass>538</ifx:AccountClass>
<ifx:Category>Cuenta Ahorro Pyme</ifx:Category>
</ifx:ProductId[]>
<ifx:ProductId[]>
<ifx:AccountNumber>500800396563</ifx:AccountNumber>
<ifx:AcctType>AHORRO</ifx:AcctType>
<ifx:AccountName>VICTOR DAVID ALARCON CAMELO</ifx:AccountName>
<ifx:Name>Joh 1026270978 TEST 1026270978 ORA</ifx:Name>
<ifx:Amt>2262.88</ifx:Amt>
<ifx:AvailableAmt>2262.88</ifx:AvailableAmt>
<ifx:Desc>INACTIVA</ifx:Desc>
<ifx:IssDt>2021-05-10</ifx:IssDt>
<ifx:StartDt>2020-09-28</ifx:StartDt>
<ifx:BranchId>480</ifx:BranchId>
<ifx:AccountClass>538</ifx:AccountClass>
<ifx:Category>Cuenta Ahorro Pyme</ifx:Category>
</ifx:ProductId[]>
<ifx:ProductId[]>
<ifx:AccountNumber>500800396518</ifx:AccountNumber>
<ifx:AcctType>AHORRO</ifx:AcctType>
<ifx:AccountName>SERGIO LUIS CORONADO PONSON</ifx:AccountName>
<ifx:Name>Joh 1026270978 TEST 1026270978 ORA</ifx:Name>
<ifx:Amt>2262.88</ifx:Amt>
<ifx:AvailableAmt>2262.88</ifx:AvailableAmt>
<ifx:Desc>INACTIVA</ifx:Desc>
<ifx:IssDt>2021-05-10</ifx:IssDt>
<ifx:StartDt>2020-09-28</ifx:StartDt>
<ifx:BranchId>480</ifx:BranchId>
<ifx:AccountClass>538</ifx:AccountClass>
<ifx:Category>Cuenta Ahorro Pyme</ifx:Category>
</ifx:ProductId[]>
<ifx:ProductId[]>
<ifx:AccountNumber>500800977873</ifx:AccountNumber>
<ifx:AcctType>AHORRO</ifx:AcctType>
<ifx:AccountName>Carmelo Hudson Debbra Harris</ifx:AccountName>
<ifx:Name>Joh 1026270978 TEST 1026270978 ORA</ifx:Name>
<ifx:Amt>0</ifx:Amt>
<ifx:AvailableAmt>0</ifx:AvailableAmt>
<ifx:Desc>ACTIVA</ifx:Desc>
<ifx:StartDt>2022-11-01</ifx:StartDt>
<ifx:BranchId>040</ifx:BranchId>
<ifx:AccountClass>581</ifx:AccountClass>
<ifx:Category>Cuenta Nómina</ifx:Category>
</ifx:ProductId[]>
<ifx:ProductId[]>
<ifx:AccountNumber>210013001508</ifx:AccountNumber>
<ifx:AcctType>AHORRO</ifx:AcctType>
<ifx:AccountName>ALARCON ROMARIO</ifx:AccountName>
<ifx:Name>Joh 1026270978 TEST 1026270978 ORA</ifx:Name>
<ifx:Amt>265459.4</ifx:Amt>
<ifx:AvailableAmt>265459.4</ifx:AvailableAmt>
<ifx:Desc>INACTIVA</ifx:Desc>
<ifx:IssDt>2021-03-03</ifx:IssDt>
<ifx:StartDt>2018-06-12</ifx:StartDt>
<ifx:BranchId>013</ifx:BranchId>
<ifx:AccountClass>584</ifx:AccountClass>
<ifx:Category>Cuenta Expres Oficina</ifx:Category>
</ifx:ProductId[]>
</v1:AcctInqRs>
</NS1:getAccountResponse>
</soapenv:Body></soapenv:Envelope>

```

### Ejemplo Mensaje de Respuesta Error de Negocio

```xml
<soapenv:Envelope xmlns:soapenv="[http://schemas.xmlsoap.org/soap/envelope/">](http://schemas.xmlsoap.org/soap/envelope/%22%3E)
<soapenv:Body>
<NS1:getAccountResponse xmlns:NS1="urn://grupoaval.com/accounts/v1/">
<v1:AcctInqRs xmlns:v1="urn://grupoaval.com/accounts/v1/" xmlns:ifx="urn://grupoaval.com/xsd/ifx/" xmlns:v2="urn://grupoaval.com/xsd/ifx/v2/">
<ifx:Status>
<ifx:StatusCode>6231</ifx:StatusCode>
<ifx:Severity>Error</ifx:Severity>
<ifx:StatusDesc>Cliente no existe</ifx:StatusDesc>
<ifx:AdditionalStatus>
<ifx:StatusCode>02</ifx:StatusCode>
<ifx:StatusDesc>ST-VALS-002::Registro para Tipo de ID-1:ID Valor-010020134 no encontrado</ifx:StatusDesc>
</ifx:AdditionalStatus>
</ifx:Status>
<ifx:RqUID>1770407566301</ifx:RqUID>
<NS3:MsgRqHdr xmlns:NS3="urn://grupoaval.com/xsd/ifx/">
<NS3:ClientApp>
<NS3:Org>BPOP</NS3:Org>
<NS3:Name>Canales</NS3:Name>
<NS3:Version>1</NS3:Version>
</NS3:ClientApp>
<NS4:Channel xmlns:NS4="urn://grupoaval.com/xsd/ifx/v2/">Canales</NS4:Channel>
<NS3:BankInfo>
<NS3:BankIdType>1</NS3:BankIdType>
<NS3:BankId>0002</NS3:BankId>
<NS3:RefInfo>
<NS3:RefType/>
<NS3:RefId/>
</NS3:RefInfo>
<NS3:Name>BPOP</NS3:Name>
<NS3:BranchId>080</NS3:BranchId>
</NS3:BankInfo>
<NS5:ClientDt xmlns:NS5="urn://grupoaval.com/xsd/ifx/v2/">2014-12-16T08:41:56-05:00</NS5:ClientDt>
<NS6:IPAddr xmlns:NS6="urn://grupoaval.com/xsd/ifx/v2/">10.0.0.1</NS6:IPAddr>
<NS3:UserId>
<NS3:GovIssueIdent>
<NS3:GovIssueIdentType>1</NS3:GovIssueIdentType>
<NS3:IdentSerialNum>53214658</NS3:IdentSerialNum>
</NS3:GovIssueIdent>
</NS3:UserId>
<NS7:KeyAcctId xmlns:NS7="urn://grupoaval.com/xsd/ifx/v2/">1</NS7:KeyAcctId>
<NS8:Reverse xmlns:NS8="urn://grupoaval.com/xsd/ifx/v2/">false</NS8:Reverse>
<NS9:Language xmlns:NS9="urn://grupoaval.com/xsd/ifx/v2/">es_CO</NS9:Language>
<NS10:NextDay xmlns:NS10="urn://grupoaval.com/xsd/ifx/v2/">2026-02-06T14:52:46.638878-05:00</NS10:NextDay>
</NS3:MsgRqHdr>
<ifx:MsgRsHdr>
<ifx:TxCostAmt>
<ifx:CurAmt>
<ifx:Amt>0</ifx:Amt>
<ifx:CurCode>COP</ifx:CurCode>
</ifx:CurAmt>
</ifx:TxCostAmt>
<ifx:EffDt>2026-02-06T14:52:46.638878-05:00</ifx:EffDt>
<ifx:RemainRec>false</ifx:RemainRec>
</ifx:MsgRsHdr>
<NS11:CustId xmlns:NS11="urn://grupoaval.com/xsd/ifx/">
<NS11:GovIssueIdent>
<NS11:GovIssueIdentType>1</NS11:GovIssueIdentType>
<NS11:IdentSerialNum>010020134</NS11:IdentSerialNum>
</NS11:GovIssueIdent>
</NS11:CustId>
</v1:AcctInqRs>
</NS1:getAccountResponse>
</soapenv:Body>
</soapenv:Envelope>

```

### Codigos IFX de respuesta y error

| Código  | Severidad | Descripción  | 

|:-------------:|:-------------:|-------------|

| 0     | info     | Transacción Exitosa |

| 100      | error     | No es posible procesar la transacción. Comuniquese con la entidad |

| 6230     | error     | ST-VALS-002::Registro para Tipo de ID-1:ID Valor-010020134 no encontrado |

### Codigos HTTP de respuesta

| Código  | Descripción  | 

|:-------------:|-------------|

| 200     | Transacción Exitosa |

| 500 	  | Error interno en el servidor |# Tabla de Contenido
 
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
| ifx:RqUID | long | X |  | Identificador único de la transacción |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Org | string |  | X | Nombre de la Organizacion |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Name | string |  | X | Nombre del Cliente |
| ifx:MsgRqHdr/ifx:ClientApp/ifx:Version | long |  | X | Versión del aplicativo |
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
| ifx:Status/ifx:StatusCode | string | X |  | Código de respuesta de transacción |
| ifx:Status/ifx:Severity | string |  | X | Severidad del error |
| ifx:Status/ifx:StatusDesc | string |  | X | Descripción del estado de la consulta, si fue exitosa u ocurrió algún error |
| ifx:Status/ifx:AdditionalStatus/ifx:StatusCode | string | X |  | Código de respuesta de la transacción en el BackEnd |
| ifx:Status/ifx:AdditionalStatus/ifx:StatusDesc | string |  | X | Descripción de respuesta de la transacción en el BackEnd|
| ifx:RqUID | long | X |  | Numero de la transaccion |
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