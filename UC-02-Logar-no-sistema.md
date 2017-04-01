## UC - 02 Logar no sistema

### 1 - Descrição 
<p align="justify">
Este caso de uso é destinado ao usuário administrador que quer logar no sistema. Permite ao usuário gerenciar seu perfil e também ter acesso ao caso de uso “Gerenciar jogo”. 
</p>

### 2 - Atores 
Administrador.

### 3 - Condições

#### 3.1 - Pré-Condições
O usuário deve estar cadastrado no sistema.
#### 3.2 - Pós-Condições
O usuário estará logado, possui acesso a todas as áreas do sistema.



### 4 - Fluxo de Eventos 
#### 4.1 - Fluxo Principal
<p align="justify">
O fluxo principal inicia quando o usuário administrador abre a página do site.
</p>


1. Usuário clica no botão que o redireciona para a tela de login.
2. Na tela de login, serão requisitados o _e-mail_ e senha do usuário.
3. O usuário preenche todos os campos. [RN01][FA01]
4. O usuário clica o botão de entrar. [FE01]
5. O sistema redireciona o usuário para a página de gestão da plataforma.[FA02]
6. O caso de uso é encerrado.

#### 4.2 - Fluxos Alternativos
##### [FA01] - Recuperar senha
1. Usuário clica no botão de recuperar senha.
2. O usuário recebe um link em seu e-mail para a página de recadastramento de senha. 
3. O usuário clica no link e é redirecionado para a página de recuperação de senha.
4. O usuário preenche todos os campos. [FE01]
5. O sistema redireciona o usuário para a tela de login.
6. O caso de uso é encerrado.

##### [FA02] - Voltar para a tela inicial.
1. Usuário clica no botão de cancelar ou na logo da plataforma.
2. O usuário é redirecionado para a tela principal.
3. O caso de uso é encerrado.

#### 4.3 - Fluxo de Exceção

##### [FE01] - Validação de dados.
<p align="justify">
No passo 4 do fluxo principal, o usuário preenche os campos requisitados de maneira inválida. O sistema retorna ao passo 3.
</p>

### 5 - Regras de Negócio
##### [RN01] - Dados de login


| Nome do campo                   | Formato                                           | Obrigatoriedade      |   
|:-------------------------------:|:-------------------------------------------------:|:--------------------:|
| Nome de usuário                 | Texto com no máximo 30 caracteres                 | Sim                  |
| Senha                           | Texto com no mínimo 8 e no máximo 12 caracteres   | Sim                  |
