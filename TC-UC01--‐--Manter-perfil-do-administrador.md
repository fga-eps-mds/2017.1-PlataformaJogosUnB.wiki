### Suíte de teste de Validação de dados


#### TC01 - Botão 'Adicionar' Usuários

 - **Descrição:** Esse caso de teste verifica se o botão ‘Adicionar’ esta direcionando para a página de criação de usuários (Administradores).
 - **Pré-condições:** Ter o superusuário criado e ter logado na pagina de administração.
 - **Pós-condições:** O sistema irá redirecionar o usuário para a página de login.
 - **Dados necessários:** Login e senha do usuário(administrador).

----------

#### TC02 - Campo 'Usuário' vazio

- **Descrição:** Esse caso de teste verifica se o campo 'Usuário' foi preenchido pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e clicar no botão 'Salvar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo esta vázio.
- **Dados necessários:** Não se aplica.

----------

### TC03 - Campo 'Usuário' inválido

- **Descrição:** Esse caso de teste verifica se o campo 'Usuário' foi preenchido corretamente pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar, preencher o campo com caracteres inválidos e clicar no botão 'Salvar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo 'Usuário' contém caracteres inválidos e a ação não será realizada.
- **Dados necessários:** Caracteres especiais.

----------

### TC04 - Campo 'Senha' vazio

- **Descrição:** Esse caso de teste verifica se o campo 'Senha' foi preenchido pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de 'Adicionar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo esta vázio.
- **Dados necessários:** Caracteres especiais.

----------

### TC04 - Campo 'Senha' inválido

- **Descrição:** Esse caso de teste verifica se o campo 'Senha' foi preenchido corretamente pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar, preenchido o campo senha com senha parecida com as informações pessoais ou ter menos de oito caracteres ou ser só numeros a senha, repetir essa mesma senha no 'Confirmação de Senha' e clicar no botão de 'Salvar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo esta preenchido com uma senha relacionada aos dados pessoais ou com menos de 8 caracteres ou com só com numeros.
- **Dados necessários:** Uma senha relacionada com as informações pessoais ou com menos de 8 caracteres ou só com números e preencher o campo 'Confirmação de senha' com a mesma senha do campo em questão.

----------

### TC05 - Campo 'Confirmação de senha' vazio

- **Descrição:** Esse caso de teste verifica se o campo 'Confirmação de senha' foi preenchido pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de 'Salvar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo esta vázio.
- **Dados necessários:** Não se aplica.

----------

### TC06 - Campo 'Confirmação de senha' inválido

- **Descrição:** Esse caso de teste verifica se o campo 'Confirmação de senha' foi preenchido corretamente pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar, preenchido o campo senha e inserir uma senha diferente do campo 'Senha' clicar no botão de 'Salvar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo esta preenchido com uma senha diferente do campo 'Senha'.
- **Dados necessários:** Uma senha diferente do campo 'Senha' e a senha do campo 'Senha'.

----------

### TC07 - Botão 'Salvar' usuários

- **Descrição:** Esse caso de teste verifica se o botão ‘Salvar’ esta salvando e indo para página de editar usuários.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar, preenchido o campo senha e inserir uma senha igual do campo 'Senha' no campo 'Confirmação de senha'.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de editar usuário e retornar uma mensagem de que o usuário foi criado com sucesso.
- **Dados necessários:** Login e senha do usuário do administrador e senha do usuário que esta sendo criado.


----------

### TC08 - Campo 'Primeiro Nome' do usuário

- **Descrição:** Esse caso de teste verifica se o campo 'Primeiro Nome' esta guardando o que foi inserido.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários'.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário com o 'Primeiro nome' inserido.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC09 - Campo 'Ultimo nome' do usuário

- **Descrição:** Esse caso de teste verifica se o campo 'Ultimo nome' esta guardando o que foi inserido.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários'.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário com o 'Ultimo nome' inserido.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC10 - Campo 'Endereço de email atual' do usuário

- **Descrição:** Esse caso de teste verifica se o campo 'Endereço de email atual' esta guardando o que foi inserido.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários'.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário com o 'Endereço de email atual' inserido.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC11 - Campo 'Endereço de email atual' do usuário

- **Descrição:** Esse caso de teste verifica se o campo 'Endereço de email atual' esta guardando o que foi inserido.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários'.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário com o 'Endereço de email atual' inserido.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC12 - Checkbox 'Ativo'

- **Descrição:** Esse caso de teste verifica se o checkbox 'Ativo' altera o valor para o usuário dentro do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários' e clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário em 'Não ativo' quando se clica nesse filtro.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC13 - Checkbox 'Membro da equipe'

- **Descrição:** Esse caso de teste verifica se o checkbox 'Membro da equipe' altera o valor para o usuário dentro do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários' e clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá no Usuário uma checkbox verde na coluna "Membro da equipe".
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC14 - Checkbox 'Status de superusuário'

- **Descrição:** Esse caso de teste verifica se o checkbox 'Status de superusuário' altera o valor para o usuário dentro do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários' e clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário em 'Não ativo' quando se clica nesse filtro.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC15 - Campo 'Grupos'

- **Descrição:** Esse caso de teste verifica se o campo 'Grupos' altera o valor para o usuário dentro do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários' e clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário no grupo selecionado na parte do filtro 'Por grupos' quando se clica nesse filtro.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC16 - Campo 'Permissões do usuário'

- **Descrição:** Esse caso de teste verifica se o campo 'Permissões do usuário' altera o valor para o usuário dentro do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários' e clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e poderá fazer as edições no sistema de acordo as opções selecionadas.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC17 - Campo 'Datas importantes'

- **Descrição:** Esse caso de teste verifica se o campo 'Datas importantes' altera o valor para o usuário dentro do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários' e clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e armazenará no banco os dados de horário.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC18 - Botão 'Apagar'

- **Descrição:** Esse caso de teste verifica se o botão 'Apagar' apaga o usuário do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários', clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para página de confirmar exclusão.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC19 - Botão 'Sim, tenho certeza'

- **Descrição:** Esse caso de teste verifica se o botão 'Sim, tenho certeza' apaga o usuário do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários', clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para página de listar usuários e o usuário terá sido apagado.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC20 - Botão 'Não, me leve de volta'

- **Descrição:** Esse caso de teste verifica se o botão 'Não, me leve de volta' redireciona para a pagina de editar.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários', clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para página de editar usuários.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

----------

### TC21 - Botão 'Modificar'

- **Descrição:** Esse caso de teste verifica se o botão 'Modifica' redireciona a página para a lista de editar usuários.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários', clicar em Modificar.
- **Pós-condições:** O sistema irá redirecionar o usuário para página de editar usuários.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.
