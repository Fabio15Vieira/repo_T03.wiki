# Visão do projeto 

Este documento descreve o projeto para as empresas de construção e habitação entenderem melhor o que deve ser incluído em cada parte do projeto.

Este documento ajuda também a entender os objetivos e benefícios do projeto. E define os pontos cruciais para o sucesso do projeto, bem como definir claramente o processo de negócios.

## Descrição do problema

As empresas de manutenção e habitação precisam de organizar os horários e os orçamentos. Algumas vezes o cliente tem dificuldade em encontrar profissionais da área, em entender os detalhes técnicos e qual serviço é mais adequado.

Isto causa alguns problemas:
* A empresa tem dificuldade em manter os horários, o material e os orçamentos organizados.
* Por vezes os clientes sentem se perdidos sem ajuda de um profissional da área.

Através de uma plataforma Web, este sistema vai permitir que a empresa organize os orçamentos, e forneça ao cliente uma opinião de um profissional da área.
## Benefícios e objetivos de negócio
* Notificações sobre o serviço.
* Atualização dos pedidos e orçamentos.
* Serviço de apoio com a opinião de um profissional.
* Pesquisa por categoria e detalhes dos serviços.  

## Stakeholders descrição 
Para desenvolver um sistema de pedidos de manutenção nos precisamos de envolver:
* Empresa de construção e manutenção.
* Empresa de habitação.
* Os inquilinos.
* Profissionais na área (eletricistas, picheleiro, pintor …)

## Diagrama de contexto

O diagrama de contexto, a figura a seguir, mostra quem vai usar o sistema o os seus componentes principais


![Use Case Diagram1](https://github.com/Fabio15Vieira/repo_T03/assets/120483424/aad9735a-0924-46c3-a6e3-fd314e986b3d)

## Atores
* **Utilizador** - representa os inquilinos, que podem pedir por serviços de manutenção e solicitar um orçamento. Ele pode comprar e cancelar o serviço de forma fácil e tem o apoio de um profissional da área para o ajudar. 
* **Funcionário** - O funcionário verifica se o pedido de manutenção é necessário. Ele também é responsável por fazer orçamento.
* **Profissional** - O profissional da área valida e sugere alterações no orçamento e marca a hora para a manutenção. Ele tem acesso a várias informações de stock de material para poder fazer o melhor gerenciamento. 
* **LDAP** — *external system* utilizado pela empresa de manutenção como um repositório de informação para os profissionais e como serviço de autenticação.

## Recursos de alto nível por componente
* **Registo de pedido**- Oferece ao utilizador um menu para registar o pedido de manutenção. É possível ver o orçamento, receber notificação sobre o progresso da manutenção, também é possível cancelar o pedido, e ver histórico de pagamentos e pagamentos pendentes.
* **Sistema de pagamento** – O sistema de pagamento regista os novos pagamentos. 
* **Reporte de pedidos** - O profissional tem acesso informação dos orçamentos e ao material em stock, também pode fazer pedido de compra de novos materiais e tem acesso a estatísticas de reparos anteriores.

A implementação do software deve ter em consideração as seguintes condições:
* Os inquilinos podem fazer o pedido de manutenção a qualquer momento.
* É necessário um sistema de pagamentos online.
* O projeto deve ser terminado 3 messes apos ser aprovado.
