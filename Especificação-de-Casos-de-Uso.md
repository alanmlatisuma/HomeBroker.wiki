| - | UC-01: Cadastro |
| - | --------------- |
| Função | Permitir cadastro de novos usuários |
| Atores | Usuário |
| Pré-condição | - |
| Pós-condição | Usuário terá seu cadastro no sistema e estará apto para login |
| Fluxo principal | 1. O usuário entra na página de cadastro.<br>2. O usuário preenche o formulário de cadastro, informando nome, e-mail, senha e outros dados.<br>3. Os dados são validados pelo sistema e o cadastro é efetuado.<br>4. Sistema envia e-mail para o email informado pelo usuário para confirmação de cadastro.<br>5. O usuário, por meio do e-mail recebido, confirma sua identidade. |
| Fluxo Alternativo | 2a. Se já houver um cadastro com o e-mail informado pelo usuário, o sistema notifica o usuário que já existe cadastro com esse e-mail. |
| Fluxo Exceção | 3a. Se o banco de dados ou o servidor estiverem fora do ar, o sistema informa o usuário e pede que tente novamente depois. |

| - | UC-02: Login |
| - | --------------- |
| Função | Permitir login dos usuários |
| Atores | Usuário |
| Pré-condição | Usuário possuir um cadastro |
| Pós-condição | Usuário acessará a parte do sistema que exige autenticação |
| Fluxo principal | 1. O usuário entra na página de login.<br>2. O usuário preenche o formulário de login, informando e-mail e senha.<br>3. Os dados são validados pelo sistema e o login é efetuado.<br>4. Sistema redireciona usuário para a página inicial. |
| Fluxo Alternativo | 2a. Se não houver um cadastro com o e-mail informado pelo usuário, o sistema notifica o usuário que não existe cadastro com esse e-mail. |
| Fluxo Exceção | 3a. Se o banco de dados ou o servidor estiverem fora do ar, o sistema informa o usuário e pede que tente novamente depois. |


