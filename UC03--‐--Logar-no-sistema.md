### 1 - Descrição
<p align="justify">
Este caso de uso é destinado ao administrador que quer logar no sistema. Permite ao usuário gerenciar seu perfil e também ter acesso ao caso de uso “Gerenciar jogo”.
</p>

### 2 - Atores

Administrador.

### 3 - Condições

#### 3.1 - Pré-Condições

O administrador deve estar cadastrado no sistema.

#### 3.2 - Pós-Condições

O administrador estará logado, possuirá acesso a todas as áreas do sistema.



### 4 - Fluxo de Eventos
#### 4.1 - Fluxo Principal
<p align="justify">
O fluxo principal inicia quando o administrador abre a página restrita à administradores do site.
</p>

1. Usuário digita a URL correspondente para acessar a tela de Login.
2. Na tela de login, serão requisitados o nome e senha do administrador.
3. O administrador preenche todos os campos. [RN01][FA01]
4. O administrador clica o botão de entrar. [FE01][FE03]
5. O sistema redireciona o administrador para a página de gestão da plataforma.
6. O caso de uso é encerrado.

#### 4.2 - Fluxos Alternativos
##### [FA01] - Recuperar senha

1. Usuário clica no botão de recuperar senha.
2. O administrador recebe um link em seu e-mail para a página de recadastramento de senha.
3. O administrador clica no link e é redirecionado para a página de recuperação de senha.
4. O administrador preenche todos os campos. [FE01]
5. O sistema redireciona o administrador para a tela de login.
6. O caso de uso é encerrado.

##### [FA02] - Voltar para a tela inicial.

1. Usuário clica no botão 'cancelar'.
2. O administrador é redirecionado para a tela principal da aplicacão.
3. O caso de uso é encerrado.

#### 4.3 - Fluxo de Exceção

##### [FE01] - Nome de administrador incorreto.
<p align="justify">
No passo 4 do fluxo principal, o administrador preenche o campo referente ao nome da conta de administrador de forma incorreta. O sistema retorna ao passo 3 do Fluxo Principal.
</p>

##### [FE02] - Nome de usuário nulo.
<p align="justify">
No passo 4 do fluxo principal, o usuário não preenche o campo referente ao nome da conta de usuário. O usuário insere o nome de usuário novamente.
</p>

##### [FE03] - Senha incorreta.
<p align="justify">
No passo 4 do fluxo principal, o usuário preenche o campo referente a senha de usuário de maneira incorreta. O sistema retorna ao passo 3 do Fluxo Principal.
</p>

##### [FE04] - Senha nula.
<p align="justify">
No passo 4 do fluxo principal, o usuário não preenche o campo referente a senha do usuário. O usuário insere a senha novamente.
</p>

##### [FE05] - Não há resposta do servidor.
<p align="justify">
O usuario executa o passo 4 do Fluxo Principal, porém a aplicação não responde conforme o esperado mostrando uma tela de erro.
</p>

### 5 - Regras de Negócio
##### [RN01] - Dados de login


| Nome do campo  | Formato                | Obrigatoriedade |   
|:--------------:|:---------------------------------------:|:----:|
| Nome de usuário| Texto com no máximo 30 caracteres       | Sim  |
| Senha | Texto com no mínimo 8 caracteres, sequência de caracteres não utilizada usualmente (Ex.: 1234, abcd), deve conter letras e números e não deve ser semelhante a informações pessoais| Sim |
