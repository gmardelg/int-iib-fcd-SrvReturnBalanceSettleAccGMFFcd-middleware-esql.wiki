# Tabla de Contenido

- [Introducción](#introducción)
  - [Información General](#información-general)

- [Descripción del Servicio](#descripción-del-servicio)
  - [Diagrama de Secuencia](#diagrama-de-secuencia)
  - [Diagrama de Componentes](#diagrama-de-componentes)
  - [Descripción del Diagrama de Interacción de Componentes](#descripción-del-diagrama-de-interacción-de-componentes)

- [Especificación Detallada del Servicio](#especificación-detallada-del-servicio)
  - [Descripción Mensaje de Entrada](#descripción-mensaje-de-entrada)
  - [Ejemplo Mensaje de Entrada](#ejemplo-mensaje-de-entrada)
  - [Descripción Mensaje de Salida](#descripción-mensaje-de-salida)
  - [Ejemplo Mensaje de Respuesta Exitosa](#ejemplo-mensaje-de-respuesta-exitosa)
  - [Ejemplo Mensaje de Respuesta Error de Negocio](#ejemplo-mensaje-de-respuesta-error-de-negocio)
  - [Códigos IFX de Respuesta y Error](#códigos-ifx-de-respuesta-y-error)
  - [Códigos HTTP de Respuesta](#códigos-http-de-respuesta)

---

## Introducción

### Información General

| Campo | Valor |
|:------|:------|
| **Nombre Servicio** | SrvUpdateContactAccountAST |
| **Nombre Técnico** | SrvUpdateContactAccountAST<br>SrvUpdateContactAccountASTFcdRest|
| **Operaciones del Servicio** | postUpdateContactAccount |
| **Contexto del Servicio** | /customerManagement/v1/Affiliation/UpdateContact |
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

El servicio **SrvUpdateContactAccountAST** es una API **REST** que permite la modificación de un contacto en la agenda de AST para posteriormente poder realizar transferencias con y sin inscripción.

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
    participant flexcube
    
    ADL->>DP_EXT: Modificar contacto
    DP_EXT->>BUS: Servicio: SrvUpdateContactAccountAST <br/>Operación: postUpdateContactAccount
    BUS->>DP_INT: updateContact
    DP_INT->>flexcube: updateContact
    flexcube-->>DP_INT: return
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
    Fcd[«Fcd»<br/>SrvUpdateContactAccountASTFcdRest]
    Atm[«Atm»<br/>SrvUpdateContactAccountAST]
    AST[«Proveedor»<br/>AST]
    DP_Int[«Datapower»<br/>Interno]
    
    Canal <-->|HTTPS/REST| DP_Ext
    DP_Ext <-->|Petición/Respuesta| Fcd
    Fcd <-->|MQ| Atm
    Atm <-->|REST / Put| DP_Int
    DP_Int <-->|Petición/Respuesta| AST
    
    subgraph ESB
        Fcd
        Atm
    end
```
---

### Descripción del Diagrama de Interacción de Componentes

| Tipo | Nombre | Descripción |
|:-----|:-------|:-------------|
| **Fachada** | SrvUpdateContactAccountASTFcdRest | Aplicación que expone la funcionalidad del servicio REST para la modificación de un contacto en la agenda de AST. Gestiona la recepción de la solicitud desde los canales PB, BM y la comunicación con el servicio atómico. |
| **Atómico (específico)** | SrvUpdateContactAccountAST | Componente responsable de realizar la integración con el sistema backend AST. Ejecuta la lógica de negocio para la modificación del contacto en la agenda de AST. |


## Especificación Detallada del Servicio

### Descripción Mensaje de Entrada

Realizar validación con el Swagger.

---

### Ejemplo Mensaje de Entrada
```json
POST https://10.200.157.5:7943/customerManagement/v1/Affiliation/UpdateContact HTTP/1.1
X-RqUID: 1769714479074
X-Channel: BM
X-CompanyId: 0002
X-IPAddr: 10.2.3.4

{
  "ContactInfo": {
    "ContactId": 10,
    "ContactName": "Alexander",
    "NickName": "AlexG",	
    "GovIssueIdent": {
      "GovIssueIdentType": "CC",
      "IdentSerialNum": "1040735986"
    },
    "DepAcctIdTo": {
      "DepAcctId": {
        "AcctId": "500217098555",
        "AcctType": "AHO",
        "BankInfo": {
          "BankId": "2",
          "Name": "BANCO POPULAR"
        }
      }
    },
    "Favorite": true
  }
}
```
---

### Descripción Mensaje de Salida

Realizar validación con el Swagger.

---

### Ejemplo Mensaje de Respuesta Exitosa
```json
HTTP/1.1 201 Created
X-Original-HTTP-Status-Code: 201
X-IBM-ACE-Message-Id: (00018AED-697BB32F-00000005)
X-RqUID: 1769714479074
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Thu, 29 Jan 2026 19:21:19 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 554

{
   "MsgRsHdr": {"Status":    {
      "StatusCode": "0",
      "ServerStatusCode": "0",
      "Severity": "Info",
      "StatusDesc": "Transaccion Exitosa",
      "AdditionalStatus":       {
         "StatusCode": "0",
         "ServerStatusCode": "0",
         "Severity": "Info",
         "StatusDesc": "Transaccion Exitosa"
      },
      "EndDt": "2026-01-29 14:21:19.065410"
   }},
   "ContactInfo":    {
      "ContactId": 10,
      "ContactName": "Alexander",
      "NickName": "AlexG",
      "GovIssueIdent":       {
         "GovIssueIdentType": "CC",
         "IdentSerialNum": "1040735986"
      },
      "DepAcctIdTo": {"DepAcctId":       {
         "AcctId": "500217098555",
         "AcctType": "AHO",
         "BankInfo":          {
            "BankId": "2",
            "Name": "BANCO POPULAR"
         }
      }},
      "Favorite": true
   }
}
```
---

### Ejemplo Mensaje de Respuesta Error de Negocio

```json
HTTP/1.1 206 Partial Content
X-Original-HTTP-Status-Code: 206
X-IBM-ACE-Message-Id: (00018AED-697BB111-00000001)
X-RqUID: 1769713930119
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Thu, 29 Jan 2026 19:12:17 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 349

{"MsgRsHdr": {"Status": {
   "StatusCode": "100",
   "ServerStatusCode": "404",
   "Severity": "Error",
   "StatusDesc": "No es posible procesar la transacción. Comuníquese con la Entidad.",
   "AdditionalStatus":    {
      "StatusCode": "100",
      "ServerStatusCode": "404",
      "Severity": "Error",
      "StatusDesc": "El contacto con id: 12 no fue encontrado"
   },
   "EndDt": "2026-01-29 14:12:17.488969"
}}}
```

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

