## CP01 - EXITOSO

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th rowspan="2">ID<br>CasoPrueba</th>
      <th colspan="3">Caso de Prueba – Exitoso</th>
      <th colspan="2">Fecha de Ejecución : 29/01/2026</th>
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
X-RqUID: 1769714479074
X-Channel: BM
X-CompanyId: 0002
X-IPAddr: 10.2.3.4
Content-Type: application/json
Content-Length: 435
Host: 10.200.157.5:7943
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)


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


<tr><td>1</td><td>3608454157</td><td>1769714479074</td><td>BM</td><td>IBUS</td><td>20260129142118901</td><td>1</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;ContactInfo&quot;:{&quot;ContactId&quot;:10,&quot;ContactName&quot;:&quot;Alexander&quot;,&quot;NickName&quot;:&quot;AlexG&quot;,&quot;GovIssueIdent&quot;:{&quot;GovIssueIdentType&quot;:&quot;CC&quot;,&quot;IdentSerialNum&quot;:&quot;******5986&quot;},&quot;DepAcctIdTo&quot;:{&quot;DepAcctId&quot;:{&quot;AcctId&quot;:&quot;********8555&quot;,&quot;AcctType&quot;:&quot;AHO&quot;,&quot;BankInfo&quot;:{&quot;BankId&quot;:&quot;2&quot;,&quot;Name&quot;:&quot;BANCO POPULAR&quot;}}},&quot;Favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>2</td><td>3608454145</td><td>1769714479074</td><td>BM</td><td>AST</td><td>20260129142118906</td><td>2</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;contact&quot;:{&quot;contact_info&quot;:{&quot;id_type&quot;:&quot;CC&quot;,&quot;id_number&quot;:&quot;******5986&quot;,&quot;name&quot;:&quot;Alexander&quot;,&quot;nickname&quot;:&quot;AlexG&quot;},&quot;bank&quot;:{&quot;bank_code&quot;:&quot;2&quot;,&quot;bank_name&quot;:&quot;BANCO POPULAR&quot;},&quot;account&quot;:{&quot;account_type&quot;:&quot;AHO&quot;,&quot;account_number&quot;:&quot;********8555&quot;},&quot;favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>3</td><td>3608454159</td><td>1769714479074</td><td>BM</td><td>AST</td><td>20260129142119065</td><td>3</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;contact_id&quot;:10,&quot;contact&quot;:{&quot;contact_info&quot;:{&quot;id_type&quot;:&quot;CC&quot;,&quot;id_number&quot;:&quot;******5986&quot;,&quot;name&quot;:&quot;Alexander&quot;,&quot;nickname&quot;:&quot;AlexG&quot;},&quot;bank&quot;:{&quot;bank_code&quot;:&quot;2&quot;,&quot;bank_name&quot;:&quot;BANCO POPULAR&quot;},&quot;account&quot;:{&quot;account_type&quot;:&quot;AHO&quot;,&quot;account_number&quot;:&quot;********8555&quot;},&quot;favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>4</td><td>3608454146</td><td>1769714479074</td><td>BM</td><td>IBUS</td><td>20260129142119067</td><td>4</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;MsgRsHdr&quot;:{&quot;Status&quot;:{&quot;StatusCode&quot;:&quot;0&quot;,&quot;ServerStatusCode&quot;:&quot;0&quot;,&quot;Severity&quot;:&quot;Info&quot;,&quot;StatusDesc&quot;:&quot;Transaccion Exitosa&quot;,&quot;AdditionalStatus&quot;:{&quot;StatusCode&quot;:&quot;0&quot;,&quot;ServerStatusCode&quot;:&quot;0&quot;,&quot;Severity&quot;:&quot;Info&quot;,&quot;StatusDesc&quot;:&quot;Transaccion Exitosa&quot;},&quot;EndDt&quot;:&quot;2026-01-29 14:21:19.065410&quot;}},&quot;ContactInfo&quot;:{&quot;ContactId&quot;:10,&quot;ContactName&quot;:&quot;Alexander&quot;,&quot;NickName&quot;:&quot;AlexG&quot;,&quot;GovIssueIdent&quot;:{&quot;GovIssueIdentType&quot;:&quot;CC&quot;,&quot;IdentSerialNum&quot;:&quot;******5986&quot;},&quot;DepAcctIdTo&quot;:{&quot;DepAcctId&quot;:{&quot;AcctId&quot;:&quot;********8555&quot;,&quot;AcctType&quot;:&quot;AHO&quot;,&quot;BankInfo&quot;:{&quot;BankId&quot;:&quot;2&quot;,&quot;Name&quot;:&quot;BANCO POPULAR&quot;}}},&quot;Favorite&quot;:true}}</pre></details></td><td>Transaccion Exitosa</td></tr>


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
      <th colspan="2">Fecha de Ejecución : 29/01/2026</th>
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
X-RqUID: 1769713930119
X-Channel: BM
X-CompanyId: 0002
X-IPAddr: 10.2.3.4
Content-Type: application/json
Content-Length: 435
Host: 10.200.157.5:7943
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


<tr><td>1</td><td>3608454033</td><td>1769713930119</td><td>BM</td><td>IBUS</td><td>20260129141214519</td><td>1</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;ContactInfo&quot;:{&quot;ContactId&quot;:12,&quot;ContactName&quot;:&quot;Alexander&quot;,&quot;NickName&quot;:&quot;AlexG&quot;,&quot;GovIssueIdent&quot;:{&quot;GovIssueIdentType&quot;:&quot;CC&quot;,&quot;IdentSerialNum&quot;:&quot;******5986&quot;},&quot;DepAcctIdTo&quot;:{&quot;DepAcctId&quot;:{&quot;AcctId&quot;:&quot;********8554&quot;,&quot;AcctType&quot;:&quot;AHO&quot;,&quot;BankInfo&quot;:{&quot;BankId&quot;:&quot;2&quot;,&quot;Name&quot;:&quot;BANCO POPULAR&quot;}}},&quot;Favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>2</td><td>3608454014</td><td>1769713930119</td><td>BM</td><td>AST</td><td>20260129141216930</td><td>2</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;contact&quot;:{&quot;contact_info&quot;:{&quot;id_type&quot;:&quot;CC&quot;,&quot;id_number&quot;:&quot;******5986&quot;,&quot;name&quot;:&quot;Alexander&quot;,&quot;nickname&quot;:&quot;AlexG&quot;},&quot;bank&quot;:{&quot;bank_code&quot;:&quot;2&quot;,&quot;bank_name&quot;:&quot;BANCO POPULAR&quot;},&quot;account&quot;:{&quot;account_type&quot;:&quot;AHO&quot;,&quot;account_number&quot;:&quot;********8554&quot;},&quot;favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>3</td><td>3608454034</td><td>1769713930119</td><td>BM</td><td>AST</td><td>20260129141217488</td><td>3</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;timestamp&quot;:&quot;2026-01-29T14:12:17&quot;,&quot;status&quot;:404,&quot;error&quot;:&quot;Not Found&quot;,&quot;message&quot;:&quot;El contacto con id: 12 no fue encontrado&quot;,&quot;path&quot;:&quot;\/cad\/api\/v1\/contact\/12&quot;}</pre></details></td><td></td></tr>
<tr><td>4</td><td>3608454015</td><td>1769713930119</td><td>BM</td><td>IBUS</td><td>20260129141217979</td><td>4</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;MsgRsHdr&quot;:{&quot;Status&quot;:{&quot;StatusCode&quot;:&quot;100&quot;,&quot;ServerStatusCode&quot;:&quot;404&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;No es posible procesar la transacción. Comuníquese con la Entidad.&quot;,&quot;AdditionalStatus&quot;:{&quot;StatusCode&quot;:&quot;100&quot;,&quot;ServerStatusCode&quot;:&quot;404&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;El contacto con id: 12 no fue encontrado&quot;},&quot;EndDt&quot;:&quot;2026-01-29 14:12:17.488969&quot;}}}</pre></details></td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td></tr>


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
      <th colspan="2">Fecha de Ejecución : 29/01/2026</th>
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
X-RqUID: 1769714751274
X-Channel: BM
X-CompanyId: 0002
X-IPAddr: 10.2.3.4
Content-Type: application/json
Content-Length: 436
Host: 10.200.157.5:7943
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
X-IBM-ACE-Message-Id: (000189EC-697BB443-00000006)
X-RqUID: 1769714751274
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Thu, 29 Jan 2026 19:25:56 GMT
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
   "EndDt": "2026-01-29T14:25:56.2442"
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
      <th colspan="2">Fecha de Ejecución : 29/01/2026</th>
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
X-RqUID: 1769714959278
X-Channel: BM
X-CompanyId: 0002
X-IPAddr: 10.2.3.4
Content-Type: application/json
Content-Length: 435
Host: 10.200.157.5:7943
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)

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
X-IBM-ACE-Message-Id: (00018AED-697BB529-00000006)
X-RqUID: 1769714959278
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Thu, 29 Jan 2026 19:29:45 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 877


{"MsgRsHdr": {"Status": {
   "StatusCode": "100",
   "Severity": "Error",
   "StatusDesc": "No es posible procesar la transacción. Comuníquese con la Entidad.",
   "AdditionalStatus":    {
      "ServerStatusCode": "3166",
      "Severity": "Error",
      "StatusDesc": "A timeout error occurred whilst performing an SSL socket operation :  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - Caught exception and rethrowing -  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - updateContact -  - A Web Service request has detected a SOCKET error whilst invoking a web service located at host &1, on port &2, on path &3. -  - 10.213.42.75 -  - 7003 -  - /cad/api/v1/contact/10 -  - A timeout error occurred whilst performing an SSL socket operation -  - connect -  - 1001 -  - java.net.SocketTimeoutException: Read timed out - "
   },
   "EndDt": "2026-01-29T14:29:45.0766"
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

<tr><td>1</td><td>3608454273</td><td>1769714959278</td><td>BM</td><td>IBUS</td><td>20260129142923858</td><td>1</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;ContactInfo&quot;:{&quot;ContactId&quot;:10,&quot;ContactName&quot;:&quot;Alexander&quot;,&quot;NickName&quot;:&quot;AlexG&quot;,&quot;GovIssueIdent&quot;:{&quot;GovIssueIdentType&quot;:&quot;CC&quot;,&quot;IdentSerialNum&quot;:&quot;******5986&quot;},&quot;DepAcctIdTo&quot;:{&quot;DepAcctId&quot;:{&quot;AcctId&quot;:&quot;********8555&quot;,&quot;AcctType&quot;:&quot;AHO&quot;,&quot;BankInfo&quot;:{&quot;BankId&quot;:&quot;2&quot;,&quot;Name&quot;:&quot;BANCO POPULAR&quot;}}},&quot;Favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>2</td><td>3608454274</td><td>1769714959278</td><td>BM</td><td>AST</td><td>20260129142923867</td><td>2</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;contact&quot;:{&quot;contact_info&quot;:{&quot;id_type&quot;:&quot;CC&quot;,&quot;id_number&quot;:&quot;******5986&quot;,&quot;name&quot;:&quot;Alexander&quot;,&quot;nickname&quot;:&quot;AlexG&quot;},&quot;bank&quot;:{&quot;bank_code&quot;:&quot;2&quot;,&quot;bank_name&quot;:&quot;BANCO POPULAR&quot;},&quot;account&quot;:{&quot;account_type&quot;:&quot;AHO&quot;,&quot;account_number&quot;:&quot;********8555&quot;},&quot;favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>3</td><td>3608454266</td><td>1769714959278</td><td>BM</td><td>IBUS</td><td>20260129142945088</td><td>4</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;MsgRsHdr&quot;:{&quot;Status&quot;:{&quot;StatusCode&quot;:&quot;100&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;No es posible procesar la transacción. Comuníquese con la Entidad.&quot;,&quot;AdditionalStatus&quot;:{&quot;ServerStatusCode&quot;:&quot;3166&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;A timeout error occurred whilst performing an SSL socket operation :  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - Caught exception and rethrowing -  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - updateContact -  - A Web Service request has detected a SOCKET error whilst invoking a web service located at host &1, on port &2, on path &3. -  - 10.213.42.75 -  - 7003 -  - \/cad\/api\/v1\/contact\/10 -  - A timeout error occurred whilst performing an SSL socket operation -  - connect -  - 1001 -  - java.net.SocketTimeoutException: Read timed out - &quot;},&quot;EndDt&quot;:&quot;2026-01-29T14:29:45.0766&quot;}}}</pre></details></td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td></tr>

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
      <th colspan="2">Fecha de Ejecución : 29/01/2026</th>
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
X-RqUID: 1769715258133
X-Channel: BM
X-CompanyId: 0002
X-IPAddr: 10.2.3.4
Content-Type: application/json
Content-Length: 435
Host: 10.200.157.5:7943
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)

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
X-IBM-ACE-Message-Id: (00018AED-697BB64F-00000008)
X-RqUID: 1769715258133
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Thu, 29 Jan 2026 19:34:39 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 909

{"MsgRsHdr": {"Status": {
   "StatusCode": "100",
   "Severity": "Error",
   "StatusDesc": "No es posible procesar la transacción. Comuníquese con la Entidad.",
   "AdditionalStatus":    {
      "ServerStatusCode": "3165",
      "Severity": "Error",
      "StatusDesc": "An error occurred whilst performing an SSL socket operation :  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - Caught exception and rethrowing -  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - updateContact -  - A Web Service request has detected a SOCKET error whilst invoking a web service located at host &1, on port &2, on path &3. -  - 10.213.130.26 -  - 55687 -  - /cad/api/v1/contact/10 -  - An error occurred whilst performing an SSL socket operation -  - connect -  - java.net.ConnectException: A remote host refused an attempted connect operation. (Connection refused) - "
   },
   "EndDt": "2026-01-29T14:34:39.3652"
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

<tr><td>1</td><td>3608454359</td><td>1769715258133</td><td>BM</td><td>IBUS</td><td>20260129143422823</td><td>1</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;ContactInfo&quot;:{&quot;ContactId&quot;:10,&quot;ContactName&quot;:&quot;Alexander&quot;,&quot;NickName&quot;:&quot;AlexG&quot;,&quot;GovIssueIdent&quot;:{&quot;GovIssueIdentType&quot;:&quot;CC&quot;,&quot;IdentSerialNum&quot;:&quot;******5986&quot;},&quot;DepAcctIdTo&quot;:{&quot;DepAcctId&quot;:{&quot;AcctId&quot;:&quot;********8555&quot;,&quot;AcctType&quot;:&quot;AHO&quot;,&quot;BankInfo&quot;:{&quot;BankId&quot;:&quot;2&quot;,&quot;Name&quot;:&quot;BANCO POPULAR&quot;}}},&quot;Favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>2</td><td>3608454360</td><td>1769715258133</td><td>BM</td><td>AST</td><td>20260129143422833</td><td>2</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountAST</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;contact&quot;:{&quot;contact_info&quot;:{&quot;id_type&quot;:&quot;CC&quot;,&quot;id_number&quot;:&quot;******5986&quot;,&quot;name&quot;:&quot;Alexander&quot;,&quot;nickname&quot;:&quot;AlexG&quot;},&quot;bank&quot;:{&quot;bank_code&quot;:&quot;2&quot;,&quot;bank_name&quot;:&quot;BANCO POPULAR&quot;},&quot;account&quot;:{&quot;account_type&quot;:&quot;AHO&quot;,&quot;account_number&quot;:&quot;********8555&quot;},&quot;favorite&quot;:true}}</pre></details></td><td></td></tr>
<tr><td>3</td><td>3608454344</td><td>1769715258133</td><td>BM</td><td>IBUS</td><td>20260129143439375</td><td>4</td><td></td><td>WS-REST</td><td>SrvUpdateContactAccountASTFcdRest</td><td>postUpdateContactAccount</td><td><details><summary>Ver Traza</summary><pre>{&quot;MsgRsHdr&quot;:{&quot;Status&quot;:{&quot;StatusCode&quot;:&quot;100&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;No es posible procesar la transacción. Comuníquese con la Entidad.&quot;,&quot;AdditionalStatus&quot;:{&quot;ServerStatusCode&quot;:&quot;3165&quot;,&quot;Severity&quot;:&quot;Error&quot;,&quot;StatusDesc&quot;:&quot;An error occurred whilst performing an SSL socket operation :  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - Caught exception and rethrowing -  - bancopopular.service.ast.UpdateContactAccountAST_ReqRes.updateContact -  - updateContact -  - A Web Service request has detected a SOCKET error whilst invoking a web service located at host &1, on port &2, on path &3. -  - 10.213.130.26 -  - 55687 -  - \/cad\/api\/v1\/contact\/10 -  - An error occurred whilst performing an SSL socket operation -  - connect -  - java.net.ConnectException: A remote host refused an attempted connect operation. (Connection refused) - &quot;},&quot;EndDt&quot;:&quot;2026-01-29T14:34:39.3652&quot;}}}</pre></details></td><td>No es posible procesar la transacción. Comuníquese con la Entidad.</td></tr>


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
      <th colspan="2">Fecha de Ejecución : 29/01/2026</th>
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
X-RqUID: 1769716451200
X-Channel: BM
X-CompanyId: 0002
X-IPAddr: 10.2.3.4
Content-Type: application/json
Content-Length: 435
Host: 10.200.157.5:7943
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.5.5 (Java/17.0.12)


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
X-IBM-ACE-Message-Id: (00018998-697BBAE7-00000001)
X-RqUID: 1769716451200
X-ApprovalId: 0
Content-Type: application/json;charset=utf-8
Server: IBM App Connect Enterprise
Date: Thu, 29 Jan 2026 19:54:38 GMT
Strict-Transport-Security: max-age=31536000
Content-Length: 534


{"MsgRsHdr": {"Status": {
   "StatusCode": "300",
   "Severity": "Error",
   "StatusDesc": "No es posible procesar la transaccion - Problemas tecnicos. Por favor intente mas tarde.",
   "AdditionalStatus":    {
      "ServerStatusCode": "3",
      "Severity": "Error",
      "StatusDesc": "User exception thrown by throw node :  - bancopopular.service.fcd.UpdateContactAccountASTFcd_REQ.RLGetConfigParams -  - User exception thrown by throw node -  - No hay archivo de configuración en WSRR para aplicación SrvGetContactAccountASTFcdRest. - "
   },
   "EndDt": "2026-01-29T14:54:38.2581"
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

<tr><td>1</td><td>122308597</td><td>1769716451200</td><td>29/01/26 02:54:38,264192000 PM</td><td>SrvUpdateContactAccountASTFcdRest</td><td>SrvUpdateContactAccountASTFcdRest</td><td>1</td><td>3: User exception thrown by throw node :  - bancopopular.service.fcd.UpdateContactAccountASTFcd_REQ.RLGetConfigParams -  - User exception thrown by throw node -  - No hay archivo de configuración en WSRR para aplicación SrvGetContactAccountASTFcdRest. - </td><td>0</td><td></td><td></td></tr>

</table>
      </details>
      </td>
    </tr>
  </tbody>
</table>
