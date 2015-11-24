### Interpretare un WSDL

* `wsdl:definitions`
  * `wsdl:service` <- quello con soap:address
    * `wsdl:port`
      * `soap:address/@location` <- URL da chiamare
  * `wsdl:binding` <- quello col nome del `wsdl:port`
    * `wsdl:operation` <- quello col nome metodo che si intende chiamare
      * `soap:operation/@soapAction` <- SOAPAction da impostare
  * `wsdl:portType` <- quello col nome del `wsdl:binding/@type`
    * `wsdl:operation` <- quello col nome metodo che si intende chiamare
      * `wsdl:input`
      * `wsdl:output`
  * `wsdl:message` <- quello col nome del `wsdl:input`
    * `wsdl:part` <- l'elemento specificato rappresenta il formato della request da cercare in `wsdl:types`
  * `wsdl:message` <- quello col nome del `wsdl:output`
    * `wsdl:part` <- l'elemento specificato rappresenta il formato della response da cercare in wsdl:types
