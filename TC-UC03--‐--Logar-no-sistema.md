#### TC01 - Todos os campos válidos

 - **Descrição:** Este caso de teste autoriza o login de usuários administradores.
 - **Pré-condição:** Usuário informou seu nome de usuário e senha válidos e está cadastrado no banco de dados.
 - **Pós-condição:** Usuário fez login no sistema.
 - **Dados:** Nome de usuário e senha.

------------------

#### TC02 - Usuário informou dados válidos, mas não está cadastrado no sistema

 - **Descrição:** Este caso de teste impossibilita o login de usuários administradores não cadastrados no sistema.
 - **Pré-condição:** Usuário informou nome de usuário e senha válidos e não está cadastrado no banco de dados.
 - **Pós-condição:** Mensagem de erro informando que os dados não constam no banco de dados.
 - **Dados:** Nome de usuário e senha.

------------------

#### TC03 - Campo 'Nome de usuário' em branco

 - **Descrição:** Este caso de teste impossibilita o login de usuários caso o campo 'Nome de usuário' esteja em branco.
 - **Pré-condição:** Campo 'Nome de usuário' está em branco.
 - **Pós-condição:** Mensagem de erro informando que o campo está em branco.
 - **Dados:** Nome de usuário.

------------------

#### TC04 - Campo 'Nome de usuário' inválido

 - **Descrição:** Este caso de teste impossibilita o login de usuários caso o campo 'Nome de usuário' esteja em formato inválido.
 - **Pré-condição:** Campo 'Nome de usuário' está com formato diferente dos padrões estabelecidos pelo sistema.
 - **Pós-condição:** Mensagem de erro informando que o campo ‘Nome de usuário’ está em formato inválido.
 - **Dados:** Nome de usuário.

-------------------

#### TC05 - Campo 'senha' em branco

 - **Descrição:** Este caso de teste impossibilita o login de usuários caso o campo 'senha' esteja em branco.
 - **Pré-condição:** Campo 'senha' está em branco.
 - **Pós-condição:** Mensagem de erro informando que o campo está em branco.
 - **Dados:** Senha.

--------------------

#### TC06 - Nome de usuário cadastrado no sistema, porém a senha está errada

 - **Descrição:** Este caso de teste impossibilita o login de usuário caso o campo ‘senha’ seja preenchido de maneira errada.
 - **Pré-condição:** Usuário informou um nome de usuário cadastrado no banco de dados e digitou uma senha incorreta.
 - **Pós-condição:** Mensagem de erro informando que a senha está errada.
 - **Dados:** Nome de usuário e senha.
