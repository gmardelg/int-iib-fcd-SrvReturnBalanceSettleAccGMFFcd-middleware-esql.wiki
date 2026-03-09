# Tabla de Contenido

- [Introduccion](#introduccion)
  - [Informacion General](#informacion-general)

- [Descripcion del Servicio](#descripcion-del-servicio)
  - [Diagrama de Arquitectura](#diagrama-de-arquitectura)
  - [Diagrama de Secuencia](#diagrama-de-secuencia)
  - [Diagrama de Componentes](#diagrama-de-componentes)
  - [Descripcion del Diagrama de Interaccion de Componentes](#descripcion-del-diagrama-de-interaccion-de-componentes)

- [Especificacion Detallada del Servicio](#especificacion-detallada-del-servicio)
  - [Descripcion Mensaje de Entrada](#descripcion-mensaje-de-entrada)
  - [Ejemplo Mensaje de Entrada](#ejemplo-mensaje-de-entrada)
  - [Descripcion Mensaje de Salida](#descripcion-mensaje-de-salida)
  - [Ejemplo Mensaje de Respuesta Exitosa](#ejemplo-mensaje-de-respuesta-exitosa)
  - [Ejemplo Mensaje de Respuesta Error de Negocio](#ejemplo-mensaje-de-respuesta-error-de-negocio)
  - [Códigos IFX de Respuesta y Error](#códigos-ifx-de-respuesta-y-error)
  - [Códigos HTTP de Respuesta](#códigos-http-de-respuesta)

---

## Introduccion

### Informacion General

| Campo | Valor |
|:------|:------|
| **Nombre Servicio** | SrvFundsTransferSPIOnUs|
| **Nombre Técnico** | SrvFundsTransferSPIOnUsFlexcube<br>SrvFundsTransferSPIOnUsOrch<br>SrvFundsTransferSPIOnUsMonitor<br>SrvFundsTransferSPIOnUsFlexcubeRev<br>SrvFundsTransferSPIOnUsFcdRest|
| **Operaciones del Servicio** | postTransfersSPIOnUs |
| **Contexto del Servicio** | /transfersManagement/v1/Xfer/TransfersSPIOnUs/AddFundTransfer |
| **Protocolo** | HTTPS |
| **Proyecto** | Sistema de Pagos Inmediatos - SPI|
| **Consumidor (Frontend)** | ADL (PB y BM) |
| **Proveedor (Backend)** | Flexcube, Monitor,RDM  |
| **Contiene Reverso Manual** | No |
| **Contiene Reverso Automático** | Si |
| **Contiene Orquestaciones** | Si |
| **Tiene más de un componente simple** | Si |

---

## Descripcion del Servicio

El servicio **SrvFundsTransferSPIOnUs** es una API **REST** que expone un método `POST`, el cual permite realizar transferencias internas On-Us para el Sistema de Pagos de Bajo Valor Inmediatos (SPBVI) o también conocido como Sistema de Pagos Inmediatos (SPI).

---

### Diagrama de Arquitectura

```mermaid
architecture-beta

    group canal(cloud)[Canal]
    group avc(cloud)[AVC]
    group banco_popular(cloud)[BANCO POPULAR]
    group avc_on_premise(cloud)[AVC ON PREMISE] in avc
    group aws(cloud)[AWS] in avc
    group integracion(server)[Integracion y Auditoria] in banco_popular
    group backends(server)[Backends] in banco_popular
    group seguridad_front_banpop(server)[Seguridad Front] in banco_popular
    service dp_front(internet)[Datapower Externo] in seguridad_front_banpop
    service canal1(server)[ADL] in canal
    service api_connect(server)[API Connect] in aws
    service core_rieles(server)[Core Rieles] in aws
    service dir_aval(server)[Directorio AVAL] in aws
    service integration_front(internet)[Capa de Integracion] in avc_on_premise
    service bus(server)[ESB] in integracion
    service auditoria(database)[BD Auditoria] in integracion
    service wsrr(disk)[WSRR] in integracion
    service rdm_back(database)[RDM] in backends
    service fc_back(server)[Flexcube] in backends
    service mon_back(server)[Monitor] in backends
    service ast_back(server)[AST] in backends
    
    
    canal1:R <--> L:api_connect 
    api_connect:B <--> T:dir_aval
    api_connect:R <--> L:core_rieles
    core_rieles:R <--> L:integration_front
    integration_front:R <--> L:dp_front
    dp_front:B <--> T:bus
    bus:B --> T:auditoria
    bus:B --> T:wsrr
    bus:R <--> L:rdm_back
    bus:R <--> L:fc_back
    bus:R <--> L:mon_back
    bus:R <--> L:ast_back
```
---

### Diagrama de Secuencia

```mermaid 
sequenceDiagram
    participant CANAL as ADL
    participant DPE_BPOP as DATAPOWER EXTERNO
    participant BUS as BUS BPOP
    participant FLEXCUBE
    participant MONITOR
    participant RDM 

    CANAL->>DPE_BPOP: Servicio: SrvFundsTransferSPIOnUs <br> Operación: postTransfersSPIOnUs <br><br> Inicio Transacción 
    DPE_BPOP->>BUS: Servicio: SrvFundsTransferSPIOnUs <br> Operación: postTransfersSPIOnUs
    BUS->>RDM: Consulta Homologaciones si no están en Caché 
    RDM-->>BUS: Respuesta  a Homologaciones si no están en Caché    
    BUS->>FLEXCUBE: Servicio: FCUBSRTService<br/>Operación: CreateTransaction
    FLEXCUBE-->>BUS: Si Tx es Success
    BUS-->>DPE_BPOP: Respuesta hacia el canal
    DPE_BPOP-->>CANAL: Respuesta hacia el canal
    BUS->>MONITOR: Reporte a Monitor

    alt Tx es != Success
        FLEXCUBE-->>BUS: Si Tx es != Success
        BUS-->>DPE_BPOP: Respuesta hacia el canal
        DPE_BPOP-->>CANAL: Respuesta hacia el canal
        BUS->>MONITOR: Reporte a Monitor        
    end 
    
    alt Tx es Time Out
        FLEXCUBE-->>BUS: Si Tx es TimeOut
        BUS-->>FLEXCUBE: ReverseTransaction
        FLEXCUBE-->>BUS: Respuesta ReverseTransaction
        BUS-->>DPE_BPOP: Respuesta hacia el canal
        DPE_BPOP-->>CANAL: Respuesta hacia el canal
        BUS->>MONITOR: Reporte a Monitor        
    end
```

### Diagrama de Componentes

```mermaid
graph LR
    Canal[«Canales»<br/>ADL]
    DP_Ext[«Datapower»<br/>Externo]
    Adp[«Fcd»<br/>SrvFundsTransferSPIOnUsFcdRest]
    Orq[«Orq»<br/>SrvFundsTransferSPIOnUsOrch]
    Atm[«Atm»<br/>SrvFundsTransferSPIOnUsFlexcube]
    Rev[«Atm»<br/>SrvFundsTransferSPIOnUsFlexcubeRev]
    Mon[«Atm»<br/>SrvFundsTransferSPIOnUsMonitor]
    Adp2[«Adp»<br/>FlexcubeAdapter]
    Adp3[«Adp»<br/>MonitorAdapter]
    FC[«Proveedor»<br/>FLEXCUBE]
    MONIT[«Proveedor»<br/>Monitor]
    RDM[«Proveedor»<br/>RDM]
    
    Canal <-->|Petición/Respuesta| DP_Ext
    DP_Ext <-->|Petición/Respuesta| Adp
    Adp  <-->|MQ| Orq
    Orq <-->|MQ| Mon
    Orq <-->|MQ| Atm & Rev <-->|MQ| Adp2
    Atm <-->|ODBC| RDM
    Rev <-->|ODBC| RDM
    Adp2 <-->|Petición/Respuesta| FC
    Mon <-->|MQ| Adp3
    Adp3 <-->|MQ| MONIT
    
    subgraph ESB
        Adp
        Adp2
        Adp3
        Orq
        Atm
        Mon
        Rev
    end
```
---

### Descripcion del Diagrama de Interaccion de Componentes

| Tipo | Nombre | Descripción |
|:-----|:-------|:-------------|
| **Fachada** | SrvFundsTransferSPIOnUsFcdRest |Expone el servicio de Transferencias Internas OnUs para el Sistema de Pagos Inmediatos -  SPI. |
| **Orquestador** | SrvFundsTransferSPIOnUsOrch | Realiza la orquestación para la funcionalidad de Transferencias Internas OnUs para SPI. |
| **Atómico (específico1)** | SrvFundsTransferSPIOnUsFlexcube | Realiza el mapeo para enviar a Flexcube la Transferencia Interna OnUs para SPI. |
| **Atómico (específico2)** | SrvFundsTransferSPIOnUsFlexcubeRev | Realiza el mapeo para enviar a Flexcube el reverso de la Transferencia Interna OnUs para SPI. |
| **Atómico (específico3)** | SrvFundsTransferSPIOnUsMonitor | Realiza el mapeo para enviar a Monitor la notificación del resultado de la Transferencia Interna OnUs para SPI. |


## Especificacion Detallada del Servicio

### Descripcion Mensaje de Entrada

Realizar validación con el Swagger.

---

### Ejemplo Mensaje de Entrada
```json
POST https://10.200.157.5:7859/transfersManagement/v1/Xfer/TransfersSPIOnUs/AddFundTransfer HTTP/1.1
Accept-Encoding: gzip,deflate
X-RqUID: 1768334674595
X-Channel: MB
X-CompanyId: 0002
X-IdentSerialNum: 19122111
X-GovIssueIdentType: CC
X-IPAddr: 10.130.2.13
X-Language: es_CO
X-ClientDt: 2025-08-21T16:19:000
X-CustIdentType: CC
X-CustIdentNum: 19122111
Content-Type: application/json
Content-Length: 1081
Host: 10.200.157.5:7859
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)

{
  "DepAcctIdFrom": {
    "DepAcctId": {
      "AcctId": "500800941411",
      "AcctType": "SDA",
      "BankInfo": {
        "BankId": "0002"
      }
    }
  },
  "PersonInfoFrom": {
    "GovIssueIdent": {
      "GovIssueIdentType": "CC",
      "IdentSerialNum": "19122111"
    },
    "FullName": "HERNESTO MORENO GAMEZ",
    "PersonType": "PN"
  },
  "DepAcctIdTo": {
    "DepAcctId": {
      "AcctId": "500800471302",
      "AcctType": "SDA",
      "BankInfo": {
        "BankId": "0002"
      },
      "KeyInfo": {
        "DestinationKey": "@prueba1",
        "Type": "4"
      }
    }
  },
  "PersonInfoTo": {
    "GovIssueIdent": {
      "GovIssueIdentType": "CC",
      "IdentSerialNum": "87878787"
    },
    "FullName": "JAVIER PALACIO HERNANDEZ",
    "PersonType": "PN"
  },
  "CurAmt": {
    "Amt": 1250,
    "CurCode": "COP",
    "TipAmount": 5,
    "TaxAmount": 20
  },
  "PmtInfo": {
    "Category": "2",
    "TransactionType": "P2P",
    "PaymentReference": "10000002586",
    "EntryMethod": "Llave"
  },
  "DueDt": "2025-08-21T19:26:17.928Z",
  "Note": "Prueba"
}
```
---

### Descripcion Mensaje de Salida

Realizar validación con el Swagger.

---

### Ejemplo Mensaje de Respuesta Exitosa
```json
HTTP/1.1 201 Created
X-Original-HTTP-Status-Code: 201
X-IBM-ACE-Message-Id: (00011D24-6966A55C-00000003)
X-RqUID: 1768334674595
X-ApprovalId: 630N451P0C042001
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Tue, 13 Jan 2026 20:04:44 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 269

{
   "MsgRsHdr" : {
      "Status" : {
         "StatusCode" : "0",
         "ServerStatusCode" : "0",
         "Severity" : "Info",
         "StatusDesc" : "Transaccion Exitosa",
         "AdditionalStatus" : {
            "StatusCode" : "0",
            "ServerStatusCode" : "0",
            "Severity" : "Info",
            "StatusDesc" : "Transaccion Exitosa"
         },
         "EndDt" : "2026-01-13 15:04:44.669391"
      }
   }
}
```
---

### Ejemplo Mensaje de Respuesta Error

```json
HTTP/1.1 206 Partial Content
X-Original-HTTP-Status-Code: 206
X-IBM-ACE-Message-Id: (00011D24-6966A9BE-00000004)
X-RqUID: 1768335798175
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Tue, 13 Jan 2026 20:23:26 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 326

{
   "MsgRsHdr" : {
      "Status" : {
         "StatusCode" : "2323",
         "ServerStatusCode" : "ST-ACC-318",
         "Severity" : "Error",
         "StatusDesc" : "Error al validar numero de cuenta.",
         "AdditionalStatus" : {
            "StatusCode" : "2323",
            "ServerStatusCode" : "ST-ACC-318",
            "Severity" : "Error",
            "StatusDesc" : "Error al validar número de cuenta."
         },
         "EndDt" : "2026-01-13 15:23:25.512266"
      }
   }
}
```
---

### Códigos IFX de respuesta y error

| Código | Severidad | Descripción |
|:-------:|:----------:|-------------|
| 0 | Info | Transacción Exitosa |
| 100 | Error | No es posible procesar la transacción – Comuníquese con la entidad. |
| 300 | Error | No es posible procesar la transacción - Problemas técnicos. Por favor intente más tarde. |

---

### Códigos HTTP de respuesta

| Código | Descripción |
|:-------:|-------------|
| 201 | Transacción Exitosa |
| 206 | Se generó un error de negocio |
| 400 | Petición incorrecta |
| 404 | Recurso no existe |
| 408 | Timeout del backend |
| 412 | RqUID es requerido |
| 420 | Error en el backend |
| 500 | Error interno en el servidor |
| 501 | No implementado. |
| 504 | Superó el tiempo de respuesta |