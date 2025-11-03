### 🧪 Caso de Teste #1: Validar que o usuário consegue realizar o registro de todas as notas e moedas

| **ID** | 1 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN2 |
| **Pré-Condições** | - Usuário Cadastrado<br>- Token gerado |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Enviar uma requisição POST para /cash/denomination com token, type e quantity válidos. | O cadastro das notas e moedas deve ser realizado. |

#### Pós-Condições

* Retornar 201 Created
* Mensagem “Usuário cadastrado com sucesso”

### 🧪 Caso de Teste #2: Validar que se o usuário informar type inválida não consegue realizar o registro das notas e moedas

| **ID** | 2 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN2 |
| **Pré-Condições** | - Usuário Cadastrado<br>- Token de autenticação válido |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Enviar uma requisição POST para /cash/denomination com type inválida | O cadastro não deve ser realizado. |

#### Pós-Condições

* Retornar 400 Bad Request
* Mensagem “Denominação ou quantidade inválida”

### 🧪 Caso de Teste #3: Validar que se o usuário informar quantity inválida ou vazia não consegue realizar o registro das notas e moedas

| **ID** | 3 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | - |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Enviar uma requisição POST para /cash/denomination com quantity inválida ou vazia | Cadastro não deve ser realizado. |

#### Pós-Condições

* Retornar 400 Bad Request
* Mensagem “Denominação ou quantidade inválida”
### 🧪 Caso de Teste #4: Validar que o total de saldo em caixa está sendo calculado corretamente

| **ID** | 4 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | - Usuário Cadastrado<br>- Token Válido |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Enviar uma requisição POST para /cash/denomination com type: “R$ 200” e quantity: 5 | O cadastro deve ser realizado |
| **Passo 2** | Enviar uma requisição POST para /cash/denomination com type: “R$ 100” e quantity: 2 | O cadastro deve ser realizado |
| **Passo 3** | Enviar uma requisição POST para /cash/denomination com type: “R$ 5” e quantity: 4 | O cadastro deve ser realizado |
| **Passo 4** | Enviar uma requisição POST para /cash/denomination com type: “R$ 1” e quantity: 10 | O cadastro deve ser realizado |
| **Passo 5** | Enviar uma requisição GET para /cash/result | Exibir uma lista com o valor total de R$ 1.230 |

#### Pós-Condições

* Retornar 200
* Retornar Lista com todas as notas e moedas, independentemente da quantidade
* Retornar valor total correto