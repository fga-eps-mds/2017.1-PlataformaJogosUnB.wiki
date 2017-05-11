----------
## Histórico de Revisões
| Data | Versão | Descrição | Autores |
|:----:|:------:|:---------:|:-------:|
| 17/04/2017 | 1.0 | Primeira versão do documento | Leticia |
| 17/04/2017 | 1.2 | Inserção das imagens dos testes UC03 | Thiago |
| 18/04/2017 | 1.3 | UC013 | Thiago |
| 18/04/2017 | 1.4 | UC012 | Thiago |
| 18/04/2017 | 1.5 | UC001 | Varley |
| 27/04/2017 | 1.6 | Adição das tabelas de testes | Varley |

### 1. Execução do Teste: UC03 Logar no Sistema

#### 1.1 TC01 - Todos os campos válidos

- **Descrição:** Este caso de teste autoriza o login de usuários administradores.
- **Pré-condição:** Usuário informou seu nome de usuário e senha válidos e está cadastrado no banco de dados.
- **Pós-condição:** Usuário fez login no sistema.
- **Dados:** Nome de usuário e senha.

![TC 01 - UC 03](release1/imagem/tc01uc03.png)

#### 1.2 TC02 - Usuário informou dados válidos, mas não está cadastrado no sistema

- **Descrição:** Este caso de teste impossibilita o login de usuários administradores não cadastrados no sistema.
- **Pré-condição:** Usuário informou nome de usuário e senha válidos e não está cadastrado no banco de dados.
- **Pós-condição:** Mensagem de erro informando que os dados não constam no banco de dados.
- **Dados:** Nome de usuário e senha.

![TC 02 - UC 03](release1/imagem/tc02uc03.png)

#### 1.3 TC03 - Campo "Nome de usuário" em branco

- **Descrição:** Este caso de teste impossibilita o login de usuários caso o campo 'Nome de usuário' esteja em branco.
- **Pré-condição:** Campo 'Nome de usuário' está em branco.
- **Pós-condição:** Mensagem de erro informando que o campo está em branco.
- **Dados:** Nome de usuário.

![TC 03 - UC 03](release1/imagem/tc03uc03.png)

#### 1.4 TC04 - Campo "Nome de usuário" inválido

- **Descrição:** Este caso de teste impossibilita o login de usuários caso o campo 'Nome de usuário' esteja em formato inválido.
- **Pré-condição:** Campo 'Nome de usuário' está com formato diferente dos padrões estabelecidos pelo sistema.
- **Pós-condição:** Mensagem de erro informando que o campo ‘Nome de usuário’ está em formato inválido.
- **Dados:** Nome de usuário.

![TC 04 - UC 03](release1/imagem/tc04uc03.png)

#### 1.5 TC05 - Campo "senha" em branco

- **Descrição:** Este caso de teste impossibilita o login de usuários caso o campo 'senha' esteja em branco.
- **Pré-condição:** Campo 'senha' está em branco.
- **Pós-condição:** Mensagem de erro informando que o campo está em branco.
- **Dados:** Senha.

![TC 05 - UC 03](release1/imagem/tc05uc03.png)

#### 1.6 TC06 - Nome de usuário cadastrado no sistema, porém a senha está errada

- **Descrição:** Este caso de teste impossibilita o login de usuário caso o campo ‘senha’ seja preenchido de maneira errada.
- **Pré-condição:** Usuário informou um nome de usuário cadastrado no banco de dados e digitou uma senha incorreta.
- **Pós-condição:** Mensagem de erro informando que a senha está errada.
- **Dados:** Nome de usuário e senha.

![TC 06 - UC 03](release1/imagem/tc06uc03.png)

-------------------------------------------------------------

### 2. Execução de Teste: UC012 Manter Pacote

#### 2.1 TC01 - Campo 'Package' vazio

- **Descrição:** Este caso de teste verifica se o campo ‘Package’ foi preenchido pelo usuário.
- **Pré-condições:** O campo ‘Package’ está vazio e alguma ação foi solicitada.
- **Pós-condições:** O sistema apresentará uma mensagem de erro informando que nenhum pacote foi adicionado no campo 'Package' e a ação não será realizada.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 01 - UC 12](release1/imagem/tc01uc12.png)

#### 2.2 TC02 - Campo 'Platforms' vazio

- **Descrição:** Este caso de teste verifica se o campo ‘Platforms’ foi preenchido pelo usuário.
- **Pré-condições:** O campo ‘Platforms’ está vazio e alguma ação foi solicitada.
- **Pós-condições:** O sistema apresentará uma mensagem de erro informando que nenhuma plataforma foi criada no campo 'Platforms' e a ação não será realizada.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 02 - UC 12](release1/imagem/tc02uc12.png)

#### 2.3 TC03 - Campo 'Platform name' vazio

- **Descrição:** Este caso de teste verifica se o campo ‘Platform name’ foi preenchido pelo usuário.
- **Pré-condições:** O campo ‘Platform name’ está vazio e alguma ação foi solicitada.
- **Pós-condições:** O sistema apresentará uma mensagem de erro informando que nenhum nome foi adicionado no campo 'Platform name' e a ação não será realizada.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 03 - UC 12](release1/imagem/tc03uc12.png)

#### 2.4 TC04 - Campo 'Platform icon' vazio

- **Descrição:** Este caso de teste verifica se o campo 'Platform icon' foi preenchido pelo usuário.
- **Pré-condições:** O campo ‘Platform icon’ está vazio e alguma ação foi solicitada.
- **Pós-condições:** O sistema apresentará uma mensagem de erro informando que nenhum ícone foi adicionado no campo 'Platform icon' e a ação não será realizada.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.


![TC 04 - UC 12](release1/imagem/tc04uc12.png)

#### 2.5 TC05 - Adicionar outro(a) Package

- **Descrição:** Este caso de teste autoriza a inserção de outra imagem.
- **Pré-condições:** O campo ‘Package’ está com uma quantidade de submissões insuficiente ao administrador.
- **Pós-condições:** O sistema apresentará uma nova submissão de 'Package' seguida da anterior.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 05 - UC 12](release1/imagem/tc05uc12.png)

-------------------------------------------------------------

### 3. Execução de Teste: UC013 Gerenciar Mídia

#### 3.1 TC01 - Campo 'image' vazio

- **Descrição:** Este caso de teste verifica se o campo ‘image’ foi preenchido pelo usuário.
- **Pré-condições:** O campo ‘image’ está vazio e alguma ação foi solicitada.
- **Pós-condições:** O sistema apresentará uma mensagem de erro informando que nenhuma imagem foi adicionada no campo 'image' e a ação não será realizada.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 01 - UC 13](release1/imagem/tc01uc13.png)

#### 3.2 TC02 - Adicionar outro(a) imagem

- **Descrição:** Este caso de teste autoriza a inserção de outra imagem.
- **Pré-condições:** O campo ‘image’ está com uma quantidade de submissões insuficiente ao administrador.
- **Pós-condições:** O sistema apresentará uma nova submissão de imagem seguida da anterior.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 02 - UC 13](release1/imagem/tc02uc13.png)

#### 3.3 TC03 - Adicionar outro(a) video

- **Descrição:** Este caso de teste autoriza a inserção de outro video.
- **Pré-condições:** O campo ‘video’ está com uma quantidade de submissões insuficiente ao administrador.
- **Pós-condições:** O sistema apresentará uma nova submissão de video seguida da anterior.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 03 - UC 13](release1/imagem/tc03uc13.png)

#### 3.4 TC04 - Adicionar outro(a) soundtrack

- **Descrição:** Este caso de teste autoriza a inserção de outro soundtrack.
- **Pré-condições:** O campo ‘soundtracks’ está com uma quantidade de submissões insuficiente ao administrador.
- **Pós-condições:** O sistema apresentará uma nova submissão de soundtrack seguida da anterior.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 04 - UC 13](release1/imagem/tc04uc13.png)

#### 3.5 TC06 - Nome de usuário cadastrado no sistema, porém a senha está errada
![TC 05 - UC 13](release1/imagem/tc01uc03.png)

-------------------------------------------------------------

### 4. Execução do Teste: UC12 Manter Pacote

#### 4.1 TC01 - Todos os campos válidos

- **Descrição:** Este caso de teste verifica se o campo ‘Package’ foi preenchido pelo usuário.
- **Pré-condições:** O campo ‘Package’ está vazio e alguma ação foi solicitada.
- **Pós-condições:** O sistema apresentará uma mensagem de erro informando que nenhum pacote foi adicionado no campo 'Package' e a ação não será realizada.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 01 - UC 12](release1/imagem/tc01uc12.png)

#### 4.2 TC02 - Usuário informou dados válidos, mas não está cadastrado no sistema

- **Descrição:** Este caso de teste verifica se o campo ‘Platforms’ foi preenchido pelo usuário.
- **Pré-condições:** O campo ‘Platforms’ está vazio e alguma ação foi solicitada.
- **Pós-condições:** O sistema apresentará uma mensagem de erro informando que nenhuma plataforma foi criada no campo 'Platforms' e a ação não será realizada.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 02 - UC 12](release1/imagem/tc02uc12.png)

#### 4.3 TC03 - Campo "Nome de usuário" em branco

- **Descrição:** Este caso de teste verifica se o campo ‘Platform name’ foi preenchido pelo usuário.
- **Pré-condições:** O campo ‘Platform name’ está vazio e alguma ação foi solicitada.
- **Pós-condições:** O sistema apresentará uma mensagem de erro informando que nenhum nome foi adicionado no campo 'Platform name' e a ação não será realizada.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.


![TC 03 - UC 12](release1/imagem/tc03uc12.png)

#### 4.4 TC04 - Campo "Nome de usuário" inválido

- **Descrição:** Este caso de teste verifica se o campo 'Platform icon' foi preenchido pelo usuário.
- **Pré-condições:** O campo ‘Platform icon’ está vazio e alguma ação foi solicitada.
- **Pós-condições:** O sistema apresentará uma mensagem de erro informando que nenhum ícone foi adicionado no campo 'Platform icon' e a ação não será realizada.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 04 - UC 12](release1/imagem/tc04uc12.png)

#### 4.5 TC05 - Campo "senha" em branco

- **Descrição:** Este caso de teste autoriza a inserção de outra imagem.
- **Pré-condições:** O campo ‘Package’ está com uma quantidade de submissões insuficiente ao administrador.
- **Pós-condições:** O sistema apresentará uma nova submissão de 'Package' seguida da anterior.
- **Dados necessários:** Não se aplica.
- **Resultados:** Não se aplica.

![TC 05 - UC 12](release1/imagem/tc01uc12.png)

#### 4.6 TC06 - Nome de usuário cadastrado no sistema, porém a senha está errada
![TC 06 - UC 12](release1/imagem/tc01uc12.png)

-------------------------------------------------------------

### 5. Execução do Teste: UC01 Manter Perfil do administrador

#### 5.1 TC01 - Botão 'Adicionar' Usuários

- **Descrição:** Esse caso de teste verifica se o botão ‘Adicionar’ esta direcionando para a página de criação de usuários (Administradores).
- **Pré-condições:** Ter o superusuário criado e ter logado na pagina de administração.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de adicionar o usuário.
- **Dados necessários:** Login e senha do usuário(administrador).

![TC 01 - UC 01](release1/imagem/tc-uc01/tc01.png)

#### 5.2 TC02 - Campo 'Usuário' vazio

- **Descrição:** Esse caso de teste verifica se o campo 'Usuário' foi preenchido pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e clicar no botão 'Salvar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo esta vázio.
- **Dados necessários:** Não se aplica.

![TC 02 - UC 01](release1/imagem/tc-uc01/tc02.png)

#### 5.3 TC03 - Campo 'Usuário' inválido

- **Descrição:** Esse caso de teste verifica se o campo 'Usuário' foi preenchido corretamente pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar, preencher o campo com caracteres inválidos e clicar no botão 'Salvar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo 'Usuário' contém caracteres inválidos e a ação não será realizada.
- **Dados necessários:** Caracteres especiais.

![TC 03 - UC 01](release1/imagem/tc-uc01/tc03.png)

#### 5.4 TC04 - Campo 'Senha' vazio

- **Descrição:** Esse caso de teste verifica se o campo 'Senha' foi preenchido pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de 'Adicionar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo esta vázio.
- **Dados necessários:** Caracteres especiais.

![TC 04 - UC 01](release1/imagem/tc-uc01/tc04.png)

#### 5.5 TC05 - Campo 'Senha' inválido

- **Descrição:** Esse caso de teste verifica se o campo 'Senha' foi preenchido corretamente pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar, preenchido o campo senha com senha parecida com as informações pessoais ou ter menos de oito caracteres ou ser só numeros a senha, repetir essa mesma senha no 'Confirmação de Senha' e clicar no botão de 'Salvar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo esta preenchido com uma senha relacionada aos dados pessoais ou com menos de 8 caracteres ou com só com numeros.
- **Dados necessários:** Uma senha relacionada com as informações pessoais ou com menos de 8 caracteres ou só com números e preencher o campo 'Confirmação de senha' com a mesma senha do campo em questão.

![TC 05 - UC 01](release1/imagem/tc-uc01/tc05.png)</br>
![TC 05_2 - UC 01](release1/imagem/tc-uc01/tc05-2.png)

#### 5.6 TC06 - Campo 'Confirmação de senha' vazio

- **Descrição:** Esse caso de teste verifica se o campo 'Confirmação de senha' foi preenchido pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de 'Salvar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo esta vázio.
- **Dados necessários:** Não se aplica.

![TC 06 - UC 01](release1/imagem/tc-uc01/tc06.png)

#### 5.7 TC07 - Campo 'Confirmação de senha' inválido

- **Descrição:** Esse caso de teste verifica se o campo 'Confirmação de senha' foi preenchido corretamente pelo usuário.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar, preenchido o campo senha e inserir uma senha diferente do campo 'Senha' clicar no botão de 'Salvar'.
- **Pós-condições:** O sistema apresentará uma mensagem de que o campo esta preenchido com uma senha diferente do campo 'Senha'.
- **Dados necessários:** Uma senha diferente do campo 'Senha' e a senha do campo 'Senha'.

![TC 07 - UC 01](release1/imagem/tc-uc01/tc06.png)

#### 5.8 TC08 - Botão 'Salvar' usuários

- **Descrição:** Esse caso de teste verifica se o botão ‘Salvar’ esta salvando e indo para página de editar usuários.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar, preenchido o campo senha e inserir uma senha igual do campo 'Senha' no campo 'Confirmação de senha'.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de editar usuário e retornar uma mensagem de que o usuário foi criado com sucesso.
- **Dados necessários:** Login e senha do usuário do administrador e senha do usuário que esta sendo criado.

![TC 08 - UC 01](release1/imagem/tc-uc01/tc08.png)

#### 5.9 TC09 - Campo 'Primeiro Nome' do usuário

- **Descrição:** Esse caso de teste verifica se o campo 'Primeiro Nome' esta guardando o que foi inserido.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários'.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário com o 'Primeiro nome' inserido.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

![TC 09 - UC 01](release1/imagem/tc-uc01/tc09.png)

#### 5.10 TC10 - Campo 'Ultimo nome' do usuário & TC11 - Campo 'Endereço de email atual' do usuário

 - TC10

 - **Descrição:** Esse caso de teste verifica se o campo 'Ultimo nome' esta guardando o que foi inserido.
 - **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários'.
 - **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário com o 'Ultimo nome' inserido.
 - **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

- TC11

- **Descrição:** Esse caso de teste verifica se o campo 'Endereço de email atual' esta guardando o que foi inserido.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários'.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário com o 'Endereço de email atual' inserido.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

![TC 10 & 11 - UC 01](release1/imagem/tc-uc01/tc10-11.png)

#### 5.11 TC12 - Campo 'Grupos' atrela o tipo de grupo que usuário seleciona

- **Descrição:** Esse caso de teste verifica se o campo 'Grupos' altera o valor para o usuário dentro do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários' e clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e aparecerá o Usuário no grupo selecionado na parte do filtro 'Por grupos' quando se clica nesse filtro.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

![TC 12 - UC 01](release1/imagem/tc-uc01/tc15.png)

#### 5.12 TC13 - Campo 'Permissões do usuário' atrela a atribuição ao usuário

- **Descrição:** Esse caso de teste verifica se o campo 'Permissões do usuário' altera o valor para o usuário dentro do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários' e clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para a página de listar 'Usuários' e poderá fazer as edições no sistema de acordo as opções selecionadas.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

![TC 13 - UC 01](release1/imagem/tc-uc01/tc16.png)

#### 5.13 TC14 - Botão 'Apagar' redireciona para a página de apagar o usuário

- **Descrição:** Esse caso de teste verifica se o botão 'Apagar' apaga o usuário do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários', clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para página de confirmar exclusão.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

![TC 14 - UC 01](release1/imagem/tc-uc01/tc17.png)

#### 5.14 TC15 - Botão 'Sim, tenho certeza' apaga o usuário

- **Descrição:** Esse caso de teste verifica se o botão 'Sim, tenho certeza' apaga o usuário do sistema.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários', clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para página de listar usuários e o usuário terá sido apagado.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

![TC 15 - UC 01](release1/imagem/tc-uc01/tc18.png)

#### 5.15 TC16 - Botão 'Não, me leve de volta' volta para a página do usuário

- **Descrição:** Esse caso de teste verifica se o botão 'Não, me leve de volta' redireciona para a pagina de editar.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários', clicar em editar.
- **Pós-condições:** O sistema irá redirecionar o usuário para página de editar usuários.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

![TC 16 - UC 01](release1/imagem/tc-uc01/tc19.png)

#### 5.16 TC17 - Botão 'Modificar' vai para a página de editar usuários

- **Descrição:** Esse caso de teste verifica se o botão 'Modifica' redireciona a página para a lista de editar usuários.
- **Pré-condições:** Ter o superusuário criado, ter logado na pagina de administração, clicado no botão de adicionar e ter selecionado a opção 'Usuários', clicar em Modificar.
- **Pós-condições:** O sistema irá redirecionar o usuário para página de editar usuários.
- **Dados necessários:** Login, senha do usuário do administrador e usuário cadastrado.

![TC 17 - UC 01](release1/imagem/tc-uc01/tc20.png)

-------------------------------------------------------------

### 6. Execução de Teste: UC05 Visualizar Jogo

#### 6.1 TC01 - Visualizar página principal
![TC 01 - UC 05](release1/imagem/tc-uc05/tc01uc05.png)

#### 6.2 TC02 - Visualizar página principal com resolução inferior.
![TC 02 - UC 05](release1/imagem/tc-uc05/tc02uc05.png)

#### 6.3 TC03 - Visualizar página do jogo através da página principal.
![TC 03 - UC 05](release1/imagem/tc-uc05/tc03uc05.png)

#### 6.4 TC04 - Visualizar página do jogo através da URL.
![TC 04 - UC 05](release1/imagem/tc-uc05/tc04uc05.png)

#### 6.5 TC05 - Visualizar página do jogo através da página com a lista dos jogos.
![TC 05 - UC 05](release1/imagem/tc-uc05/tc05uc05.png)

#### 6.5 TC06 - Visualizar página do jogo com resolução inferior.
![TC 06 - UC 05](release1/imagem/tc-uc05/tc06uc05.png)

#### 6.5 TC07 - Visualizar página com lista dos jogos através de URL.
![TC 07 - UC 05](release1/imagem/tc-uc05/tc07uc05.png)

#### 6.5 TC08 - Visualizar página com lista dos jogos através da página principal.
![TC 08 - UC 05](release1/imagem/tc-uc05/tc08uc05.png)

#### 6.5 TC09 - Visualizar página com lista dos jogos com resolução inferior.
![TC 09 - UC 05](release1/imagem/tc-uc05/tc09uc05.png)

-------------------------------------------------------------

### 7. Execução de Teste: UC05 Baixar Jogo

#### 7.1 TC01 - Clicar no botão de download para o sistema Windows
![TC 01 - UC 09](release1/imagem/tc-uc09/tc01uc09.png)

#### 7.2 TC02 - Clicar no botão de download para o sistema Linux
![TC 02 - UC 09](release1/imagem/tc-uc09/tc02uc09.png)

#### 7.3 TC03 - Clicar no botão de download para o sistema MacOS
![TC 03 - UC 09](release1/imagem/tc-uc09/tc03uc09.png)

#### 7.4 TC04 - Clicar no botão salvar na janela de destino do download
![TC 04 - UC 09](release1/imagem/tc-uc09/tc04uc09.png)

#### 7.5 TC05 - Clicar no botão cancelar na janela de destino do download
![TC 05 - UC 09](release1/imagem/tc-uc09/tc05uc09.png)
-------------------------------------------------------------
