### 🧪 Caso de Teste #1: Validar que é possível cadastrar um novo usuário com sucesso
| **ID** | 1 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | - |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Enviar uma requisição POST para /auth/register com username e password válidos. | O cadastro deve ser realizado. |

#### Pós-Condições

* Retornar 201 Created
* Mensagem “Usuário cadastrado com sucesso”

### 🧪 Caso de Teste #2: Validar que não é possível cadastrar um usuário já cadastrado

| **ID** | 2 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | - |


#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Enviar uma requisição POST para /auth/register com username já cadastrado.  | O cadastro não deve ser realizado. |

#### Pós-Condições

* Retornar 409 Conflict
* Mensagem “Usuário já existe”

### 🧪 Caso de Teste #3: Validar que o usuário não consegue realizar cadastro sem inserir os campos obrigatórios

| **ID** | 3 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | - |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Tentar realizar cadastro sem preencher os campos username e password. | Cadastro não deve ser realizado. |

#### Pós-Condições

* Retornar 400 Bad Request
* Mensagem “Usuário e senha obrigatórios”

### Evidências