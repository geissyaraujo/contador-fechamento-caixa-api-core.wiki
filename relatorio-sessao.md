Campo | Detalhe
-- | --
Data e Hora do Início: | 06 de novembro de 2025 00:21 AM]
Nome do Testador: | [Geissy Araujo]
Módulo: | API Controle de Caixa
Tamanho da Sessão: | 50 minutos

**Test Charter:**

_Explore_ a API Controle de Caixa (Auth, Cash, Review) 

_Com foco_ na Heurística VADER.

_Para descobrir_ se todos os endpoints da API (Auth/register, Auth/login, Cash/denomination, Cash/result, Review/denomination, Review/result) funcionem, lidem bem com valores extremos e retornem respostas HTTP corretas.

**Notas da Sessão:**
(Informação) Verifiquei que existem dois arquivos dentro da pasta Service que estão em branco. 
(Risco) A requisição GET /auth/register retornou 404 Not Found, Confunde o cliente da API e frameworks de integração, pois a resposta incorreta (404) sugere que o recurso não existe, quando na verdade ele existe, mas não suporta o método.
(I)	Testei o POST /auth/register utilizando um payload com o campo login contendo apenas caracteres especiais (ex: !@#$%).
(R)	BUG GRAVE DE VALIDAÇÃO: A API retornou 201 Created para o payload inválido. Isso confirma que a validação de segurança do backend falhou, permitindo a persistência de dados incorretos. 

**Defeitos**

1. O endpoint POST /auth/register (e provavelmente outros POST) retorna 404 Not Found quando acessado com o método GET. O comportamento correto esperado, conforme o protocolo HTTP, seria retornar o status 405 Method Not Allowed. Testei o mesmo com os outros endpoints e todos apresentaram o mesmo defeito 

<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/d625dc70-b996-4760-8ed5-5171890b7cb8" />

2. O endpoint POST /auth/register aceita e persiste logins compostos apenas por caracteres especiais. A API deve impor uma validação robusta e retornar 400 Bad Request para inputs que falhem no padrão de segurança (exigir alfanuméricos).

<img width="1087" height="482" alt="image" src="https://github.com/user-attachments/assets/248e3ec8-9b4e-4860-a77e-65224e136cfa" />

**Perguntas**
Qual é a regra esperada para a validação do campo login?

Qual o tamanho máximo permitido para o campo login?