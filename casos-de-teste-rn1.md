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

### 🧪 Caso de Teste #4: Validar que ao inserir credenciais válidas o usuário consegue acessar o sistema

| **ID** | 4 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | Usuário Cadastrado |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Tentar realizar login com username e password válidos | O login deve ser realizado |

#### Pós-Condições

* Usuário Logado
* Retornar 200
* Token gerado

### 🧪 Caso de Teste #5: Validar que ao inserir credenciais incorretas o usuário não consegue acessar o sistema

| **ID** | 5 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | Usuário Cadastrado |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Tentar realizar login com username incorreto | O login não deve ser realizado |

#### Pós-Condições

* Login não-realizado
* Retornar 401 Unauthorized
* Mensagem “Credenciais Inválidas”
* Token não-gerado

### 🧪 Caso de Teste #6: Validar que ao inserir credenciais incorretas o usuário não consegue acessar o sistema

| **ID** | 6 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | Usuário Cadastrado |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Tentar realizar login com password incorreto | O login não deve ser realizado |

#### Pós-Condições

* Login não-realizado
* Retornar 401 Unauthorized
* Mensagem “Credenciais Inválidas”
* Token não-gerado

### 🧪 Caso de Teste #7: Validar que usuário não cadastrado não consegue acessar Registrar Quantidade de Notas/Moedas

| **ID** | 7 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | - |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Tentar acessar a funcionalidade registrar quantidade de notas/moedas sem token | O acesso não deve ser permitido |

#### Pós-Condições

* Acesso não-autorizado
* Retornar 401 Unauthorized
* Mensagem “Token não fornecido”

### 🧪 Caso de Teste #8: Validar que usuário cadastrado não consegue acessar Registrar Quantidade de Notas/Moedas com token inválido

| **ID** | 8 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | - |

#### Passos

| Passos | Ação | Resultados Esperados |
| :---: | :--- | :--- |
| **Passo 1** | Tentar acessar a funcionalidade registrar quantidade de notas/moedas com token inválido | O acesso não deve ser permitido |

#### Pós-Condições

* Acesso não-autorizado
* Retornar 403 Forbidden
* Mensagem “Token inválido”

### Evidências