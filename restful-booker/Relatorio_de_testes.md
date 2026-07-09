# Relatório de Testes de API

## 1. Informações Gerais

* Projeto: Restful-booker 
* Tipo de teste: Testes Manuais de API REST
* Data da execução: 09/07/2026
* QA responsável: Dalila Xavier


## 2. Objetivo:

Validar o funcionamento dos principais endpoints da API, verificando códigos de resposta HTTP, estrutura das respostas e comportamento esperado das operações disponibilizadas.


## 3. Ambiente:

* Ferramenta: Postman
* API: REST 
* Formato: JSON
* Documentação da API: https://restful-booker.herokuapp.com/apidoc/index.html


## 4. Cenários executados:

ID | Cenários | Método | Endpoint
* C01 | Buscar reservas | GET | /booking
* C02 | Buscar reservas por ID específico | GET | /booking/:id
* C03 | Criar reserva | POST | /booking
* C04 | Atualizar reserva | PUT | /booking/:id
* C05 | Atualizar parcialmente a reserva |PATCH | /booking/:id
* C06 | Deletar reserva. | DELETE | /booking/1


## 5. Inconsistências encontradas:

ID | Cenário | Descrição | Resultado Esperado | Resultado Obtido |Evidência | 
-|-|-|-|-|-|
B01 | C04: Atualizar reserva | A documentação informa que o Cookie é opcional para a operação, porém a API retorna 403 Forbidden quando o Cookie não é enviado. | Conforme documentação, a operação deveria ser executada com sucesso sem o envio do Cookie. | A API retornou 403 Forbidden. | [Evidência](evidencias/putStatusCode.png)
B02 | C05: Atualizar reserva parcialmente| A documentação informa que o Cookie é opcional para a operação, porém a API retorna 403 Forbidden quando o Cookie não é enviado. | Conforme documentação, a operação deveria ser executada com sucesso sem o envio do Cookie. | A API retornou 403 Forbidden. | [Evidência](evidencias/patchStatusCode.png)
B03 | C06: Deletar reserva | A documentação informa que o Cookie é opcional para a operação, porém a API retorna 403 Forbidden quando o Cookie não é enviado. | Conforme documentação, a operação deveria ser executada com sucesso sem o envio do Cookie. | A API retornou 403 Forbidden. | [Evidência](evidencias/deleteStatusCode.png)


## 6. Resultado da execução:

Métrica | Quantidade |
-|-|
Cenários executados | 6
Cenários sem inconsistências | 3
Cenários com inconsistência | 3


## 7. Conclusão:

Todos os cenários planejados foram executados. Durante a execução foram identificadas inconsistências entre a documentação e o comportamento obervado nas operações PUT, PATCH e DELETE, que retornaram o código **403 forbidden** quando executadas sem o envio do Cookie, embora a documentação indique que seja opcional.

Com base nos testes realizados, recomenda-se a correção da documentação ou da API, para que não haja divergências.

