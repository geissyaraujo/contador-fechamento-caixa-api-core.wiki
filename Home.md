Welcome to the contador-fechamento-caixa-api-core wiki!
* [Requisitos Funcionais](Requisitos-Funcionais)
# 📑 Regras de Negócio da Aplicação

## 1. Acesso (Login e Cadastro)

**RN1.1** O acesso à aplicação deve ser **restrito a usuários cadastrados**.

**RN1.2** O usuário deve fornecer **credenciais válidas** (login e senha) para acessar o sistema.

**RN1.3** Deve haver uma funcionalidade para **cadastro de novos usuários**, permitindo que eles criem suas credenciais e acessem o sistema.

---

## 2. Módulo de Contagem de Caixa

**RN2.1** A contagem deve ser realizada **sequencialmente** para todas as denominações de notas e moedas:
* Notas: **R\$ 200, R\$ 100, R\$ 50, R\$ 20, R\$ 10, R\$ 5, R\$ 2**
* Moedas: **R\$ 1, R\$ 0,50, R\$ 0,25, R\$ 0,10, R\$ 0,05**

**RN2.2** O usuário deve informar a **quantidade** de cada nota/moeda.

**RN2.3** O sistema deve calcular o **valor total** (quantidade x Valor da nota/moeda).

**RN2.4** O **valor total** em dinheiro da contagem é a soma dos valores totais de todas as notas/moedas.

---

## 3. Módulo de Resultado da Contagem e Revisão

**RN3.1** Ao concluir a contagem de todas as notas/moedas (ou seja, ao passar por todas as denominações), o sistema deve apresentar um **resultado parcial** (o total em dinheiro calculado até o momento).

**RN3.2** A função **Revisar Contagem** deve permitir a **visualização e edição** das quantidades inseridas para cada nota/moeda.

**RN3.3** Após qualquer **edição** nas quantidades de notas/moedas, o sistema deve **recalcular o Total em dinheiro** e fornecer o **resultado final** da contagem.