### 🧪 Caso de Teste #1: Validar que o usuário autenticado consegue editar a lista com o registro das notas e moedas cadastradas com type e quantity válidos

| **ID** | 1 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN3 |
| **Pré-Condições** | - Usuário Cadastrado<br>- Token gerado<br>- Notas e Moedas Cadastradas |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Enviar uma requisição PUT para /review/denomination com type: R$ 200, quantity: 1 e token válido. | A lista das notas e moedas cadastradas deve ser atualizada |

#### Pós-Condições

* Retornar 200 OK
* Mostrar o type e quantity ajustados
* Mensagem “Quantidade atualizada”

### 🧪 Caso de Teste #2: Validar que após o usuário autenticado realizar ajuste nas quantidades das notas/moedas o valor em caixa é atualizado

| **ID** | 2 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN3 |
| **Pré-Condições** | - Usuário Cadastrado<br>- Token gerado<br>- Notas e Moedas Cadastradas |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Enviar uma requisição PUT para /review/denomination com type: R$ 200, quantity: 1 e token válido. | A lista das notas e moedas cadastradas deve ser atualizada |
| **Passo 2** | Enviar uma requisição GET para /review com token válido. | Uma lista com todas as notas e moedas deverá ser exibida, bem como o valor total correto (R$ 430). |

#### Pós-Condições

* Retornar 200 OK
* Lista das Notas e Moedas Cadastradas
* Valor Total R$ 430,00