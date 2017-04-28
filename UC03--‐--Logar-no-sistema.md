### 1 - Descrição
<p align="justify">
Este caso de uso é destinado ao administrador que quer logar no sistema. Permite ao usuário gerenciar seu perfil e também ter acesso ao caso de uso “Gerenciar jogo”.
</p>

### 2 - Atores

Este caso de uso é destinado ao usuário administrador que quer logar no sistema. Permite ao usuário gerenciar seu perfil e também ter acesso ao caso de uso “Gerenciar jogo”.
</p>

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
2. Na tela de login, serão requisitados o nome de usuário e senha do usuário.
3. O usuário preenche todos os campos. [[RN02](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Regras_de_Negocio)][FA01]
4. O usuário clica o botão de entrar. [FE01][FE02]
5. O sistema redireciona o usuário para a página de gestão da plataforma.[FA02]
6. O caso de uso é encerrado.

#### 4.2 - Fluxos Alternativos
##### [FA01] - Recuperar senha

1. Usuário clica no botão de recuperar senha.
2. O administrador recebe um link em seu e-mail para a página de recadastramento de senha.
3. O administrador clica no link e é redirecionado para a página de recuperação de senha.
4. O administrador preenche todos os campos. [FE01]
5. O sistema redireciona o administrador para a tela de login.
6. O caso de uso é encerrado.

##### [FA02] - Cancelar login.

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
