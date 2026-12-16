# agencia-viagens-salesforce

> **Projeto de curso — em andamento.**
> Projeto prático do curso Salesforce (Corporação SF), em andamento. Não é um projeto profissional concluído, não representa experiência de emprego e não indica certificação ADM-201.

## Objetivo do aplicativo

Criar, no Salesforce, um aplicativo de **Agência de Viagens** para organizar viagens, clientes, destinos e reservas, facilitando o cadastro, a consulta e o acompanhamento das viagens oferecidas pela agência.

## Objetos e campos principais

### Viagem / Pacote de Viagem

Objeto para o cadastro das viagens e pacotes oferecidos.

- Nome/título da viagem
- Destino
- Data de início e data de fim
- Preço/valor
- Vagas disponíveis
- Status da viagem

### Cliente

Objeto para o cadastro dos clientes da agência.

- Nome
- Dados de contato
- Status do cliente

### Reserva

Objeto que registra a reserva de uma viagem por um cliente.

- Viagem reservada
- Cliente que fez a reserva
- Data da reserva
- Quantidade de viajantes
- Valor total da reserva
- Status da reserva

### Destino

Objeto de apoio ao cadastro das viagens, quando aplicável no projeto.

- Nome do destino
- Descrição
- Informações relevantes para a viagem

## Relacionamentos

- **Viagem** e **Cliente** se relacionam por meio do objeto **Reserva**.
- A **Reserva** funciona como objeto de junção/ligação entre Viagem e Cliente: cada reserva liga uma viagem a um cliente, permitindo registrar várias reservas de uma mesma viagem e várias reservas de um mesmo cliente.
- Os relacionamentos do projeto são configurados no Salesforce conforme o modelo de dados do curso, com os campos de relacionamento entre Viagem, Cliente, Reserva e Destino.

## List views

List views criadas no projeto para facilitar a consulta e o acompanhamento, por exemplo:

- Viagens disponíveis
- Viagens por destino
- Reservas recentes
- Reservas por status
- Clientes da agência

> As list views exatas e seus filtros seguem o projeto prático do curso e podem ser ajustadas durante o desenvolvimento.

## Layouts

- Page layouts organizados por objeto (Viagem, Cliente, Reserva e Destino), com os campos principais, as listas relacionadas e as informações necessárias para o cadastro e o acompanhamento.
- Layouts pensados para facilitar o registro de reservas e a consulta rápida das viagens e dos destinos.

## Relatórios e painéis

Relatórios e painéis do projeto para acompanhar, por exemplo:

- Viagens e reservas
- Reservas por destino e por período
- Clientes e status das reservas
- Valores das reservas

> Os relatórios e painéis exatos seguem o projeto prático do curso e estão em construção/ajuste durante o andamento do projeto.

## Automações

Automações do projeto no Salesforce (Flows e/ou outras automações do curso), por exemplo:

- Atualização de vagas e de status das viagens conforme as reservas.
- Cálculo/atualização do valor total da reserva.
- Acompanhamento de reservas e de viagens.
- Notificações e controles internos da agência, conforme o projeto do curso.

> As automações exatas seguem o projeto prático do curso e estão em desenvolvimento/ajuste.

## Regras de validação

Regras de validação do projeto para garantir a consistência dos dados, por exemplo:

- Não permitir reserva de viagem sem vagas disponíveis.
- Validar datas e campos obrigatórios da reserva.
- Validar a quantidade de viajantes e o valor da reserva.

> As regras exatas seguem o projeto prático do curso e podem ser ajustadas durante o desenvolvimento.

## Tipos de registro

Tipos de registro configurados no projeto para organizar os registros dos objetos, conforme as necessidades do aplicativo Agência de Viagens do curso.

## Perfis e permissões

- Perfis e permissões configurados conforme o projeto do curso, para controlar quem pode visualizar, criar, editar e excluir registros de viagens, clientes, reservas e destinos.
- O acesso às automações, aos relatórios e aos painéis também segue as permissões definidas no projeto.

## Status do projeto

- **Status:** projeto de curso, em andamento.
- **Curso:** Salesforce (Corporação SF).
- **Certificação ADM-201:** não obtida / não afirmada neste projeto.
- Este repositório documenta o projeto prático em construção; conteúdos, campos, automações, relatórios e permissões podem mudar à medida queo curso avança.
