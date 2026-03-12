## CP01 - EXITOSO

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th rowspan="2">ID<br>CasoPrueba</th>
      <th colspan="3">Caso de Prueba – Exitoso</th>
      <th colspan="2">Fecha de Ejecución : 06/03/2026</th>
    </tr>
    <tr>
      <td colspan="3">
        URL de prueba:
        <a href="#">https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact</a>
      </td>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">1</td>
      <td rowspan="2">
      <details>
        Mensaje inyectado por SoapUI:<br/>
        <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;"><code class="language-http">

POST https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact HTTP/1.1
Accept-Encoding: gzip,deflate
X-RqUID: 1772809807574
X-Channel: BM
X-CompanyId: 0002
X-IdentSerialNum: 1029309203
X-IPAddr: 10.2.3.4
X-BankId: 0002
X-BankIdType: 1
X-BranchId: 001
X-ClientDt: 2026-03-06T16:19:00
X-NextDay: 2026-03-06T16:19:00
X-Reverse: false
X-Language: es_CO
Content-Type: application/json
Content-Length: 435
Host: 10.200.157.5:7859
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)


{
  "ContactInfo": {
    "ContactId": 54,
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
        </code></pre>
        </details>
      </td>
      <td>Mensaje de Respuesta</td>
      <td>
      <details>
      Mensaje de Respuesta por SOAPUI: <br/>
      <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;"><code class="language-http">

HTTP/1.1 201 Created
X-Original-HTTP-Status-Code: 201
X-IBM-ACE-Message-Id: (0001ABB6-69AAEE50-00000003)
X-RqUID: 1772809807574
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Fri, 06 Mar 2026 15:10:08 GMT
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
      "EndDt": "2026-03-06 10:10:08.424516"
   }},
   "ContactInfo":    {
      "ContactId": 54,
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
</code></pre>
</details>
</td>
      <td rowspan="2">Funciona</td>
      <td rowspan="2">Resultado esperado</td>
    </tr>
    <tr>
      <td>Trazabilidad</td>
      <td>
 <details>
        <summary>Detalles</summary>
		Traza del Servicio:
<table border="1" style="width:100%;"><tr><th>Log</th><th>IDE_EVT_TX</th><th>IDE_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>DATE_EVT_TX</th><th>VAL_NAM_NODE_MSG_TX</th><th>COD_TYPE_EVT_TX</th><th>TRX_TYPE_INVOCATION</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>VAL_MSG_EVT_TX</th><th>VAL_DESC_EVT_TX</th></tr>


<tr><td>1</td><td>3609269110</td><td>1772809807574</td><td>BM</td><td>IBUS</td><td>20260306101007601</td><td>1</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;ContactInfo&quot;:{&quot;ContactId&quot;:54,&quot;ContactName&quot;:&quot;Alexander&quot;,&quot;NickName&quot;:&quot;AlexG&quot;,&quot;GovIssueIdent&quot;:{&quot;GovIssueIdentType&quot;:&quot;CC&quot;,&quot;IdentSerialNum&quot;:&quot;******5986&quot;},&quot;DepAcctIdTo&quot;:{&quot;DepAcctId&quot;:{&quot;AcctId&quot;:&quot;********8555&quot;,&quot;AcctType&quot;:&quot;AHO&quot;,&quot;BankInfo&quot;:{&quot;BankId&quot;:&quot;2&quot;,&quot;Name&quot;:&quot;BANCO POPULAR&quot;}}},&quot;Favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>2</td><td>3609269111</td><td>1772809807574</td><td>BM</td><td>AST</td><td>20260306101007611</td><td>2</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;contact&quot;:{&quot;contact_info&quot;:{&quot;id_type&quot;:&quot;CC&quot;,&quot;id_number&quot;:&quot;******5986&quot;,&quot;name&quot;:&quot;Alexander&quot;,&quot;nickname&quot;:&quot;AlexG&quot;},&quot;bank&quot;:{&quot;bank_code&quot;:&quot;2&quot;,&quot;bank_name&quot;:&quot;BANCO POPULAR&quot;},&quot;account&quot;:{&quot;account_type&quot;:&quot;AHO&quot;,&quot;account_number&quot;:&quot;********8555&quot;},&quot;favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>3</td><td>3609269112</td><td>1772809807574</td><td>BM</td><td>AST</td><td>20260306101008424</td><td>3</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;contact_id&quot;:54,&quot;contact&quot;:{&quot;contact_info&quot;:{&quot;id_type&quot;:&quot;CC&quot;,&quot;id_number&quot;:&quot;******5986&quot;,&quot;name&quot;:&quot;Alexander&quot;,&quot;nickname&quot;:&quot;AlexG&quot;},&quot;bank&quot;:{&quot;bank_code&quot;:&quot;2&quot;,&quot;bank_name&quot;:&quot;BANCO POPULAR&quot;},&quot;account&quot;:{&quot;account_type&quot;:&quot;AHO&quot;,&quot;account_number&quot;:&quot;********8555&quot;},&quot;favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>4</td><td>3609269113</td><td>1772809807574</td><td>BM</td><td>IBUS</td><td>20260306101008428</td><td>4</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;MsgRsHdr&quot;:{&quot;Status&quot;:{&quot;StatusCode&quot;:&quot;0&quot;,&quot;ServerStatusCode&quot;:&quot;0&quot;,&quot;Severity&quot;:&quot;Info&quot;,&quot;StatusDesc&quot;:&quot;Transaccion Exitosa&quot;,&quot;AdditionalStatus&quot;:{&quot;StatusCode&quot;:&quot;0&quot;,&quot;ServerStatusCode&quot;:&quot;0&quot;,&quot;Severity&quot;:&quot;Info&quot;,&quot;StatusDesc&quot;:&quot;Transaccion Exitosa&quot;},&quot;EndDt&quot;:&quot;2026-03-06 10:10:08.424516&quot;}},&quot;ContactInfo&quot;:{&quot;ContactId&quot;:54,&quot;ContactName&quot;:&quot;Alexander&quot;,&quot;NickName&quot;:&quot;AlexG&quot;,&quot;GovIssueIdent&quot;:{&quot;GovIssueIdentType&quot;:&quot;CC&quot;,&quot;IdentSerialNum&quot;:&quot;******5986&quot;},&quot;DepAcctIdTo&quot;:{&quot;DepAcctId&quot;:{&quot;AcctId&quot;:&quot;********8555&quot;,&quot;AcctType&quot;:&quot;AHO&quot;,&quot;BankInfo&quot;:{&quot;BankId&quot;:&quot;2&quot;,&quot;Name&quot;:&quot;BANCO POPULAR&quot;}}},&quot;Favorite&quot;:true}}</pre></details></td><td>Transaccion Exitosa</td></tr>


</table>
      </details>
      </td>
    </tr>
  </tbody>
</table>


## CP02 - ERROR NEGOCIO

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th rowspan="2">ID<br>CasoPrueba</th>
      <th colspan="3">Caso de Prueba – Error de Negocio</th>
      <th colspan="2">Fecha de Ejecución : 06/03/2026</th>
    </tr>
    <tr>
      <td colspan="3">
        URL de prueba:
        <a href="#">https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact</a>
      </td>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">1</td>
      <td rowspan="2">
      <details>
        Mensaje inyectado por SoapUI: <br/>
        <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">
        <code class="language-http">

POST https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact HTTP/1.1
Accept-Encoding: gzip,deflate
X-RqUID: 1772810098191
X-Channel: BM
X-CompanyId: 0002
X-IdentSerialNum: 1029309203
X-IPAddr: 10.2.3.4
X-BankId: 0002
X-BankIdType: 1
X-BranchId: 001
X-ClientDt: 2026-03-06T16:19:00
X-NextDay: 2026-03-06T16:19:00
X-Reverse: false
X-Language: es_CO
Content-Type: application/json
Content-Length: 435
Host: 10.200.157.5:7859
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)


{
  "ContactInfo": {
    "ContactId": 12,
    "ContactName": "Alexander",
    "NickName": "AlexG",	
    "GovIssueIdent": {
      "GovIssueIdentType": "CC",
      "IdentSerialNum": "1040735986"
    },
    "DepAcctIdTo": {
      "DepAcctId": {
        "AcctId": "500217098554",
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


</code></pre>
        </details>
      </td>
      <td>Mensaje de Respuesta</td>
      <td>
      <details>
      Mensaje de Respuesta por SOAPUI: <br/>
      <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">
<code class="language-http">

HTTP/1.1 206 Partial Content
X-Original-HTTP-Status-Code: 206
X-IBM-ACE-Message-Id: (0001ABB6-69AAEF72-00000004)
X-RqUID: 1772810098191
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Fri, 06 Mar 2026 15:14:58 GMT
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
   "EndDt": "2026-03-06 10:14:58.474884"
}}}

</code>
</details>
</td>
      <td rowspan="2">Funciona</td>
      <td rowspan="2">Se envia un contacto inexistente</td>
    </tr>
    <tr>
      <td>Trazabilidad</td>
      <td>
 <details>
        <summary>Detalles</summary>
		Traza del Servicio:
<table border="1" style="width:100%;"><tr><th>Log</th><th>IDE_EVT_TX</th><th>IDE_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>DATE_EVT_TX</th><th>VAL_NAM_NODE_MSG_TX</th><th>COD_TYPE_EVT_TX</th><th>TRX_TYPE_INVOCATION</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>VAL_MSG_EVT_TX</th><th>VAL_DESC_EVT_TX</th></tr>


<tr><td>1</td><td>3609269135</td><td>1772810098191</td><td>BM</td><td>IBUS</td><td>20260306101458330</td><td>1</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;ContactInfo&quot;:{&quot;ContactId&quot;:12,&quot;ContactName&quot;:&quot;Alexander&quot;,&quot;NickName&quot;:&quot;AlexG&quot;,&quot;GovIssueIdent&quot;:{&quot;GovIssueIdentType&quot;:&quot;CC&quot;,&quot;IdentSerialNum&quot;:&quot;******5986&quot;},&quot;DepAcctIdTo&quot;:{&quot;DepAcctId&quot;:{&quot;AcctId&quot;:&quot;********8554&quot;,&quot;AcctType&quot;:&quot;AHO&quot;,&quot;BankInfo&quot;:{&quot;BankId&quot;:&quot;2&quot;,&quot;Name&quot;:&quot;BANCO POPULAR&quot;}}},&quot;Favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>2</td><td>3609269136</td><td>1772810098191</td><td>BM</td><td>AST</td><td>20260306101458340</td><td>2</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;contact&quot;:{&quot;contact_info&quot;:{&quot;id_type&quot;:&quot;CC&quot;,&quot;id_number&quot;:&quot;******5986&quot;,&quot;name&quot;:&quot;Alexander&quot;,&quot;nickname&quot;:&quot;AlexG&quot;},&quot;bank&quot;:{&quot;bank_code&quot;:&quot;2&quot;,&quot;bank_name&quot;:&quot;BANCO POPULAR&quot;},&quot;account&quot;:{&quot;account_type&quot;:&quot;AHO&quot;,&quot;account_number&quot;:&quot;********8554&quot;},&quot;favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>3</td><td>3609269137</td><td>1772810098191</td><td>BM</td><td>AST</td><td>20260306101458474</td><td>3</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;timestamp&quot;:&quot;2026-03-06T10:14:58&quot;,&quot;status&quot;:404,&quot;error&quot;:&quot;Not Found&quot;,&quot;message&quot;:&quot;El contacto con id: 12 no fue encontrado&quot;,&quot;path&quot;:&quot;\/cad\/api\/v1\/contact\/12&quot;}</pre></details></td><td></td></tr>
<tr><td>4</td><td>3609269138</td><td>1772810098191</td><td>BM</td><td>IBUS</td><td>20260306101458491</td><td>4</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;MsgRsHdr&quot;:{&quot;Status&quot;:{&quot;StatusCode&quot;:&quot;100&quot;,&quot;ServerStatusCode&quot;:&quot;404&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;No es posible procesar la transacción. Comuníquese con la Entidad.&quot;,&quot;AdditionalStatus&quot;:{&quot;StatusCode&quot;:&quot;100&quot;,&quot;ServerStatusCode&quot;:&quot;404&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;El contacto con id: 12 no fue encontrado&quot;},&quot;EndDt&quot;:&quot;2026-03-06 10:14:58.474884&quot;}}}</pre></details></td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td></tr>

</table>
      </details>
      </td>
    </tr>
  </tbody>
</table>

## CP03 - ERROR VALIDACION ESTRUCTURA

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th rowspan="2">ID<br>CasoPrueba</th>
      <th colspan="3">Caso de Prueba – Error Validacion De Estructura</th>
      <th colspan="2">Fecha de Ejecución : 06/03/2026</th>
    </tr>
    <tr>
      <td colspan="3">
        URL de prueba:
        <a href="#">https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact</a>
      </td>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">1</td>
      <td rowspan="2">
      <details>
        Mensaje inyectado por SoapUI:<br/>
        <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">
<code>

POST https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact HTTP/1.1
Accept-Encoding: gzip,deflate
X-RqUID: 1772810457256
X-Channel: BM
X-CompanyId: 0002
X-IdentSerialNum: 1029309203
X-IPAddr: 10.2.3.4
X-BankId: 0002
X-BankIdType: 1
X-BranchId: 001
X-ClientDt: 2026-03-06T16:19:00
X-NextDay: 2026-03-06T16:19:00
X-Reverse: false
X-Language: es_CO
Content-Type: application/json
Content-Length: 436
Host: 10.200.157.5:7859
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)

{
  "ContactInfo": {
    "ContactId": 12,,
    "ContactName": "Alexander",
    "NickName": "AlexG",	
    "GovIssueIdent": {
      "GovIssueIdentType": "CC",
      "IdentSerialNum": "1040735986"
    },
    "DepAcctIdTo": {
      "DepAcctId": {
        "AcctId": "500217098554",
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

</code>
        </pre>
        </details>
      </td>
      <td>Mensaje de Respuesta</td>
      <td>
      <details>
      Mensaje de Respuesta por SOAPUI:<br/>
      <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">
<code>

HTTP/1.1 500 Internal Server Error
X-Original-HTTP-Status-Code: 500
X-IBM-ACE-Message-Id: (0001AAB5-69AAF0D9-00000005)
X-RqUID: 1772810457256
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Fri, 06 Mar 2026 15:20:57 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 712


{"MsgRsHdr": {"Status": {
   "StatusCode": "100",
   "Severity": "Error",
   "StatusDesc": "No es posible procesar la transacción. Comuníquese con la Entidad.",
   "AdditionalStatus":    {
      "ServerStatusCode": "5701",
      "Severity": "Error",
      "StatusDesc": "A JSON parsing error has occurred whilst parsing the JSON document :  - bancopopular.service.fcd.UpdateContactAccountASTFcd_REQ.ReceiveMsg -  - Error detected, rethrowing -  - co.com.bancopopular.common.modules.FacadeProcessMsgReqREST.Main -  - 21.3 -  - SET refOutputRoot = refInputMsg; -  - JSON parsing errors have occurred -  - JSON parsing errors have occurred -  - 3 -  - 17 -  - 0x0000002C -  - 0x00000010 -  - \"key\" -  - #/ContactInfo - "
   },
   "EndDt": "2026-03-06T10:20:57.3540"
}}}

</code>
  </details>
  </td>
      <td rowspan="2">Funciona pero no deja trazabilidad
      </td>
      <td rowspan="2">La responsabilidad de validación de estructura recae sobre el Datapower
    </tr>
    <tr>
      <td>Trazabilidad</td>
      <td>
      <details>
      Traza del Servicio:<br/>
      <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">
      &lt;Sin Traza&gt;
      </details>
      </td>
    </tr>
  </tbody>
</table>

## CP04 - ERROR TIMEOUT BACKEND

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th rowspan="2">ID<br>CasoPrueba</th>
      <th colspan="3">Caso de Prueba – Error Timeout Backend</th>
      <th colspan="2">Fecha de Ejecución : 06/03/2026</th>
    </tr>
    <tr>
      <td colspan="3">
        URL de prueba:
        <a href="#">https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact
        </a>
      </td>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">1</td>
      <td rowspan="2">
      <details>
        Mensaje inyectado por SoapUI:<br/>
        <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">
<code>

POST https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact HTTP/1.1
Accept-Encoding: gzip,deflate
X-RqUID: 1772810577005
X-Channel: BM
X-CompanyId: 0002
X-IdentSerialNum: 1029309203
X-IPAddr: 10.2.3.4
X-BankId: 0002
X-BankIdType: 1
X-BranchId: 001
X-ClientDt: 2026-03-06T16:19:00
X-NextDay: 2026-03-06T16:19:00
X-Reverse: false
X-Language: es_CO
Content-Type: application/json
Content-Length: 435
Host: 10.200.157.5:7859
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)

{
  "ContactInfo": {
    "ContactId": 54,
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

</code>
        </pre>
        </details>
      </td>
      <td>Mensaje de Respuesta</td>
      <td>
      <details>
      Mensaje de Respuesta por SOAPUI: <br/>
      <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">
<code>

HTTP/1.1 500 Internal Server Error
X-Original-HTTP-Status-Code: 500
X-IBM-ACE-Message-Id: (0001ABB6-69AAF167-00000005)
X-RqUID: 1772810577005
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Fri, 06 Mar 2026 15:23:19 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 877


{"MsgRsHdr": {"Status": {
   "StatusCode": "100",
   "Severity": "Error",
   "StatusDesc": "No es posible procesar la transacción. Comuníquese con la Entidad.",
   "AdditionalStatus":    {
      "ServerStatusCode": "3166",
      "Severity": "Error",
      "StatusDesc": "A timeout error occurred whilst performing an SSL socket operation :  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - Caught exception and rethrowing -  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - updateContact -  - A Web Service request has detected a SOCKET error whilst invoking a web service located at host &1, on port &2, on path &3. -  - 10.213.42.75 -  - 7003 -  - /cad/api/v1/contact/54 -  - A timeout error occurred whilst performing an SSL socket operation -  - connect -  - 3000 -  - java.net.SocketTimeoutException: Read timed out - "
   },
   "EndDt": "2026-03-06T10:23:19.7160"
}}}

</code>
  </details>
  </td>
      <td rowspan="2">Funciona</td>
      <td rowspan="2"> Se simula un timeout en debug
      </td>
    </tr>
    <tr>
      <td>Trazabilidad</td>
      <td>
 <details>
        <summary>Detalles</summary>
		Traza del Servicio:
<table border="1" style="width:100%;"><tr><th>Log</th><th>IDE_EVT_TX</th><th>IDE_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>DATE_EVT_TX</th><th>VAL_NAM_NODE_MSG_TX</th><th>COD_TYPE_EVT_TX</th><th>TRX_TYPE_INVOCATION</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>VAL_MSG_EVT_TX</th><th>VAL_DESC_EVT_TX</th></tr>

<tr><td>1</td><td>3609269193</td><td>1772810577005</td><td>BM</td><td>IBUS</td><td>20260306102257068</td><td>1</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;ContactInfo&quot;:{&quot;ContactId&quot;:54,&quot;ContactName&quot;:&quot;Alexander&quot;,&quot;NickName&quot;:&quot;AlexG&quot;,&quot;GovIssueIdent&quot;:{&quot;GovIssueIdentType&quot;:&quot;CC&quot;,&quot;IdentSerialNum&quot;:&quot;******5986&quot;},&quot;DepAcctIdTo&quot;:{&quot;DepAcctId&quot;:{&quot;AcctId&quot;:&quot;********8555&quot;,&quot;AcctType&quot;:&quot;AHO&quot;,&quot;BankInfo&quot;:{&quot;BankId&quot;:&quot;2&quot;,&quot;Name&quot;:&quot;BANCO POPULAR&quot;}}},&quot;Favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>2</td><td>3609269194</td><td>1772810577005</td><td>BM</td><td>AST</td><td>20260306102257085</td><td>2</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;contact&quot;:{&quot;contact_info&quot;:{&quot;id_type&quot;:&quot;CC&quot;,&quot;id_number&quot;:&quot;******5986&quot;,&quot;name&quot;:&quot;Alexander&quot;,&quot;nickname&quot;:&quot;AlexG&quot;},&quot;bank&quot;:{&quot;bank_code&quot;:&quot;2&quot;,&quot;bank_name&quot;:&quot;BANCO POPULAR&quot;},&quot;account&quot;:{&quot;account_type&quot;:&quot;AHO&quot;,&quot;account_number&quot;:&quot;********8555&quot;},&quot;favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>3</td><td>3609269176</td><td>1772810577005</td><td>BM</td><td>IBUS</td><td>20260306102319736</td><td>4</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;MsgRsHdr&quot;:{&quot;Status&quot;:{&quot;StatusCode&quot;:&quot;100&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;No es posible procesar la transacción. Comuníquese con la Entidad.&quot;,&quot;AdditionalStatus&quot;:{&quot;ServerStatusCode&quot;:&quot;3166&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;A timeout error occurred whilst performing an SSL socket operation :  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - Caught exception and rethrowing -  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - updateContact -  - A Web Service request has detected a SOCKET error whilst invoking a web service located at host &1, on port &2, on path &3. -  - 10.213.42.75 -  - 7003 -  - \/cad\/api\/v1\/contact\/54 -  - A timeout error occurred whilst performing an SSL socket operation -  - connect -  - 3000 -  - java.net.SocketTimeoutException: Read timed out - &quot;},&quot;EndDt&quot;:&quot;2026-03-06T10:23:19.7160&quot;}}}</pre></details></td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td></tr>
<tr><td>4</td><td>3609269195</td><td>1772810577005</td><td>BM</td><td>IBUS</td><td>20260306102320758</td><td>2</td><td></td><td>SMTP</td><td>Email</td><td>SrvUpdateContactAccountAST</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;&lt;emailReq&gt;&lt;transactionInfoRq&gt;&lt;consumerName&gt;Exception&lt;/consumerName&gt;&lt;/transactionInfoRq&gt;&lt;emailInfo&gt;&lt;to&gt;notificationesb@bancopopular.com.co&lt;/to&gt;&lt;cc&gt;notificationesb@bancopopular.com.co&lt;/cc&gt;&lt;subject&gt;Notificacion por error en servicio SrvUpdateContactAccountAST - Modificación contacto en AST&lt;/subject&gt;&lt;body&gt;&lt;h2&gt;Error en Transaccion SrvUpdateContactAccountAST&lt;/h2&gt;&lt;br&gt;&lt;b&gt;Applicacion&lt;/b&gt;	: SrvUpdateContactAccountASTFcdRest&lt;/br&gt;&lt;br&gt;&lt;b&gt;Servicio&lt;/b&gt;		: SrvUpdateContactAccountAST&lt;/br&gt;&lt;br&gt;&lt;b&gt;MsgID&lt;/b&gt;		: 1772810577005&lt;/br&gt;&lt;br&gt;&lt;b&gt;IdLog&lt;/b&gt;		: 1&lt;/br&gt;&lt;br&gt;&lt;b&gt;Code Error&lt;/b&gt;	: 3166&lt;/br&gt;&lt;br&gt;&lt;b&gt;Desc Error&lt;/b&gt;	: A timeout error occurred whilst performing an SSL socket operation :  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - Caught exception and rethrowing -  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - updateContact -  - A Web Service request has detected a SOCKET error whilst invoking a web service located at host &amp;1, on port &amp;2, on path &amp;3. -  - 10.213.42.75 -  - 7003 -  - /cad/api/v1/contact/54 -  - A timeout error occurred whilst performing an SSL socket operation -  - connect -  - 3000 -  - java.net.SocketTimeoutException: Read timed out - &lt;/br&gt;&lt;/body&gt;&lt;numPerHours&gt;1&lt;/numPerHours&gt;&lt;numEmailSend&gt;0&lt;/numEmailSend&gt;&lt;/emailInfo&gt;&lt;/emailReq&gt;&lt;/XMLNSC&gt;</pre></details></td><td></td></tr>

</table>
      </details>
      </td>
    </tr>
  </tbody>
</table>

## CP05 - ERROR CONEXION

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th rowspan="2">ID<br>CasoPrueba</th>
      <th colspan="3">Caso de Prueba – Error de Conexion</th>
      <th colspan="2">Fecha de Ejecución : 06/03/2026</th>
    </tr>
    <tr>
      <td colspan="3">
        URL de prueba:
        <a href="#">https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact
        </a>
      </td>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">1</td>
      <td rowspan="2">
      <details>
        Mensaje inyectado por SoapUI:<br/>
        <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">
<code>

POST https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact HTTP/1.1
Accept-Encoding: gzip,deflate
X-RqUID: 1772810835337
X-Channel: BM
X-CompanyId: 0002
X-IdentSerialNum: 1029309203
X-IPAddr: 10.2.3.4
X-BankId: 0002
X-BankIdType: 1
X-BranchId: 001
X-ClientDt: 2026-03-06T16:19:00
X-NextDay: 2026-03-06T16:19:00
X-Reverse: false
X-Language: es_CO
Content-Type: application/json
Content-Length: 435
Host: 10.200.157.5:7859
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)

{
  "ContactInfo": {
    "ContactId": 54,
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

</code>
        </pre>
        </details>
      </td>
      <td>Mensaje de Respuesta</td>
      <td>
      <details>
      Mensaje de Respuesta por SOAPUI: <br/>
      <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">
<code>

HTTP/1.1 500 Internal Server Error
X-Original-HTTP-Status-Code: 500
X-IBM-ACE-Message-Id: (0001ABB6-69AAF264-00000006)
X-RqUID: 1772810835337
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Fri, 06 Mar 2026 15:27:32 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 909

{"MsgRsHdr": {"Status": {
   "StatusCode": "100",
   "Severity": "Error",
   "StatusDesc": "No es posible procesar la transacción. Comuníquese con la Entidad.",
   "AdditionalStatus":    {
      "ServerStatusCode": "3165",
      "Severity": "Error",
      "StatusDesc": "An error occurred whilst performing an SSL socket operation :  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - Caught exception and rethrowing -  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - updateContact -  - A Web Service request has detected a SOCKET error whilst invoking a web service located at host &1, on port &2, on path &3. -  - 10.213.130.26 -  - 55687 -  - /cad/api/v1/contact/54 -  - An error occurred whilst performing an SSL socket operation -  - connect -  - java.net.ConnectException: A remote host refused an attempted connect operation. (Connection refused) - "
   },
   "EndDt": "2026-03-06T10:27:32.7022"
}}}

</code>
  </details>
  </td>
      <td rowspan="2">Funciona</td>
      <td rowspan="2"> Resultado esperado cambiando la ip en debugger
      </td>
    </tr>
    <tr>
      <td>Trazabilidad</td>
      <td>
 <details>
        <summary>Detalles</summary>
		Traza del Servicio:
<table border="1" style="width:100%;"><tr><th>Log</th><th>IDE_EVT_TX</th><th>IDE_TX</th><th>IDE_EMS</th><th>IDE_PROVIDER</th><th>DATE_EVT_TX</th><th>VAL_NAM_NODE_MSG_TX</th><th>COD_TYPE_EVT_TX</th><th>TRX_TYPE_INVOCATION</th><th>IDE_SERVICE</th><th>OPERATION_NAME</th><th>VAL_MSG_EVT_TX</th><th>VAL_DESC_EVT_TX</th></tr>

<tr><td>1</td><td>3609269207</td><td>1772810835337</td><td>BM</td><td>IBUS</td><td>20260306102715410</td><td>1</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;ContactInfo&quot;:{&quot;ContactId&quot;:54,&quot;ContactName&quot;:&quot;Alexander&quot;,&quot;NickName&quot;:&quot;AlexG&quot;,&quot;GovIssueIdent&quot;:{&quot;GovIssueIdentType&quot;:&quot;CC&quot;,&quot;IdentSerialNum&quot;:&quot;******5986&quot;},&quot;DepAcctIdTo&quot;:{&quot;DepAcctId&quot;:{&quot;AcctId&quot;:&quot;********8555&quot;,&quot;AcctType&quot;:&quot;AHO&quot;,&quot;BankInfo&quot;:{&quot;BankId&quot;:&quot;2&quot;,&quot;Name&quot;:&quot;BANCO POPULAR&quot;}}},&quot;Favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>2</td><td>3609269202</td><td>1772810835337</td><td>BM</td><td>AST</td><td>20260306102715419</td><td>2</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;contact&quot;:{&quot;contact_info&quot;:{&quot;id_type&quot;:&quot;CC&quot;,&quot;id_number&quot;:&quot;******5986&quot;,&quot;name&quot;:&quot;Alexander&quot;,&quot;nickname&quot;:&quot;AlexG&quot;},&quot;bank&quot;:{&quot;bank_code&quot;:&quot;2&quot;,&quot;bank_name&quot;:&quot;BANCO POPULAR&quot;},&quot;account&quot;:{&quot;account_type&quot;:&quot;AHO&quot;,&quot;account_number&quot;:&quot;********8555&quot;},&quot;favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>3</td><td>3609269208</td><td>1772810835337</td><td>BM</td><td>IBUS</td><td>20260306102732709</td><td>4</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;MsgRsHdr&quot;:{&quot;Status&quot;:{&quot;StatusCode&quot;:&quot;100&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;No es posible procesar la transacción. Comuníquese con la Entidad.&quot;,&quot;AdditionalStatus&quot;:{&quot;ServerStatusCode&quot;:&quot;3165&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;An error occurred whilst performing an SSL socket operation :  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - Caught exception and rethrowing -  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - updateContact -  - A Web Service request has detected a SOCKET error whilst invoking a web service located at host &1, on port &2, on path &3. -  - 10.213.130.26 -  - 55687 -  - \/cad\/api\/v1\/contact\/54 -  - An error occurred whilst performing an SSL socket operation -  - connect -  - java.net.ConnectException: A remote host refused an attempted connect operation. (Connection refused) - &quot;},&quot;EndDt&quot;:&quot;2026-03-06T10:27:32.7022&quot;}}}</pre></details></td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td></tr>
<tr><td>4</td><td>3609269206</td><td>1772810835337</td><td>BM</td><td>IBUS</td><td>20260306102733337</td><td>2</td><td></td><td>SMTP</td><td>Email</td><td>SrvUpdateContactAccountAST</td><td><details><summary>Ver Traza</summary><pre>&lt;XMLNSC&gt;&lt;emailReq&gt;&lt;transactionInfoRq&gt;&lt;consumerName&gt;Exception&lt;/consumerName&gt;&lt;/transactionInfoRq&gt;&lt;emailInfo&gt;&lt;to&gt;notificationesb@bancopopular.com.co&lt;/to&gt;&lt;cc&gt;notificationesb@bancopopular.com.co&lt;/cc&gt;&lt;subject&gt;Notificacion por error en servicio SrvUpdateContactAccountAST - Modificación contacto en AST&lt;/subject&gt;&lt;body&gt;&lt;h2&gt;Error en Transaccion SrvUpdateContactAccountAST&lt;/h2&gt;&lt;br&gt;&lt;b&gt;Applicacion&lt;/b&gt;	: SrvUpdateContactAccountASTFcdRest&lt;/br&gt;&lt;br&gt;&lt;b&gt;Servicio&lt;/b&gt;		: SrvUpdateContactAccountAST&lt;/br&gt;&lt;br&gt;&lt;b&gt;MsgID&lt;/b&gt;		: 1772810835337&lt;/br&gt;&lt;br&gt;&lt;b&gt;IdLog&lt;/b&gt;		: 1&lt;/br&gt;&lt;br&gt;&lt;b&gt;Code Error&lt;/b&gt;	: 3165&lt;/br&gt;&lt;br&gt;&lt;b&gt;Desc Error&lt;/b&gt;	: An error occurred whilst performing an SSL socket operation :  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - Caught exception and rethrowing -  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - updateContact -  - A Web Service request has detected a SOCKET error whilst invoking a web service located at host &amp;1, on port &amp;2, on path &amp;3. -  - 10.213.130.26 -  - 55687 -  - /cad/api/v1/contact/54 -  - An error occurred whilst performing an SSL socket operation -  - connect -  - java.net.ConnectException: A remote host refused an attempted connect operation. (Connection refused) - &lt;/br&gt;&lt;/body&gt;&lt;numPerHours&gt;1&lt;/numPerHours&gt;&lt;numEmailSend&gt;0&lt;/numEmailSend&gt;&lt;/emailInfo&gt;&lt;/emailReq&gt;&lt;/XMLNSC&gt;</pre></details></td><td></td></tr>

</table>
      </details>
      </td>
    </tr>
  </tbody>
</table>

## CP06 - ERROR APLICACION

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th rowspan="2">ID<br>CasoPrueba</th>
      <th colspan="3">Caso de Prueba – Error Aplicacion</th>
      <th colspan="2">Fecha de Ejecución : 06/03/2026</th>
    </tr>
    <tr>
      <td colspan="3">
        URL de prueba:
        <a href="#">https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact
        </a>
      </td>
      <th>ESTADO PRUEBA</th>
      <th>OBSERVACIONES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">1</td>
      <td rowspan="2">
      <details>
        Mensaje inyectado por SoapUI:<br />
        <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">
<code>

POST https://10.200.157.5:7859/customerManagement/v1/Affiliation/UpdateContact HTTP/1.1
Accept-Encoding: gzip,deflate
X-RqUID: 1772811083919
X-Channel: BM
X-CompanyId: 0002
X-IdentSerialNum: 1029309203
X-IPAddr: 10.2.3.4
X-BankId: 0002
X-BankIdType: 1
X-BranchId: 001
X-ClientDt: 2026-03-06T16:19:00
X-NextDay: 2026-03-06T16:19:00
X-Reverse: false
X-Language: es_CO
Content-Type: application/json
Content-Length: 435
Host: 10.200.157.5:7859
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)


{
  "ContactInfo": {
    "ContactId": 54,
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

</code>
        </pre>
        </details>
      </td>
      <td>Mensaje de Respuesta</td>
      <td>
      <details>
      Mensaje de Respuesta por SOAPUI: <br/>
      <pre style="white-space: pre-wrap; word-wrap: break-word; font-size: 11px;">     
<code>

HTTP/1.1 501 Not Implemented
X-Original-HTTP-Status-Code: 501
X-IBM-ACE-Message-Id: (0001AAB5-69AAF34B-00000008)
X-RqUID: 1772811083919
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Fri, 06 Mar 2026 15:31:38 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 537


{"MsgRsHdr": {"Status": {
   "StatusCode": "300",
   "Severity": "Error",
   "StatusDesc": "No es posible procesar la transaccion - Problemas tecnicos. Por favor intente mas tarde.",
   "AdditionalStatus":    {
      "ServerStatusCode": "3",
      "Severity": "Error",
      "StatusDesc": "User exception thrown by throw node :  - bancopopular.service.fcd.UpdateContactAccountASTFcd_REQ.RLGetConfigParams -  - User exception thrown by throw node -  - No hay archivo de configuración en WSRR para aplicación SrvUpdateContactAccountASTFcdRest. - "
   },
   "EndDt": "2026-03-06T10:31:38.9302"
}}}


</code>
</details>
</td>
      <td rowspan="2">Funciona</td>
      <td rowspan="2">Resultado esperado cambiando el nombre del archivo de WSRR
      </td>
    </tr>
    <tr>
      <td>Trazabilidad</td>
      <td>
      <details>
        <summary>Detalles</summary>
		Traza del Servicio:
<table border="1" style="width:100%;"><tr><th>Log</th><th>ID_EXCEPTION</th><th>ID_TRANSACTION</th><th>DATE_REGISTER</th><th>SERVICE_NAME</th><th>OPERATION_NAME</th><th>ID_LOG</th><th>MESSAGE_EXCEPTION</th><th>NUMBER_EMAILS_SENDING</th><th>DATE_LAST_EMAIL_SEND</th><th>MESSAGE_TRX</th></tr>

<tr><td>1</td><td>122345277</td><td>1772811083919</td><td>06/03/26 10:31:38,935124000 AM</td><td>SrvUpdateContactAccountASTFcdRest</td><td>SrvUpdateContactAccountASTFcdRest</td><td>1</td><td>3: User exception thrown by throw node :  - bancopopular.service.fcd.UpdateContactAccountASTFcd_REQ.RLGetConfigParams -  - User exception thrown by throw node -  - No hay archivo de configuración en WSRR para aplicación SrvUpdateContactAccountASTFcdRest. - </td><td>0</td><td></td><td></td></tr>

</table>
      </details>
      </td>
    </tr>
  </tbody>
</table>
