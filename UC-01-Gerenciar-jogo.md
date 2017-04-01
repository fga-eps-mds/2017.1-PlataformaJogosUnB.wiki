##UC - 01 Gerenciar Jogo


### 1 - Descrição
<p align="justify"> 
Este caso de uso é destinado ao usuário administrador que quer gerenciar os jogos da plataforma. Permite o usuário administrador cadastrar, atualizar e excluir jogos da plataforma.  
</p>
### 2 - Atores 
Administrador. 

### 3 - Condições

#### 3.1 - Pré-condições
<p align="justify">
Caso o usuário queira atualizar, adicionar ou excluir um jogo, é necessário que o administrador esteja cadastrado na plataforma.
</p>
#### 3.2 - Pós-condições

Ao final desse caso de uso, o jogo deverá ter sido devidamente inserido, atualizado ou deletado da plataforma.

### 4 - Fluxo de Eventos 
#### 4.1 - Fluxo Principal
<p align="justify">
O fluxo principal inicia quando o usuário administrador seleciona a opção de gerenciar jogo.
</p>

1. O caso de uso não é incluído.
2. O sistema carrega os jogos registrados.
3. O usuário seleciona adicionar um jogo. [FA01, FA02]
4. O usuário preenche todos os campos. [RN01]
5. O usuário clicar no botão salvar.
6. O sistema valida os dados. [FE01][FE02]
6. O sistema retorna mensagem de sucesso ao usuário.
7. Usuário é redirecionado para visualização do jogo.
8. O caso de uso se encerra.

#### 4.2 - Fluxos Alternativos
#####[FA01] - Excluir jogo.
1. O usuário seleciona o jogo que irá excluir.
2. O sistema abre a página do jogo.
3. Usuário seleciona a opção de excluir o jogo.
4. O usuário recebe uma mensagem de confirmação.
5. O usuário aceita os termos.
6. O caso de uso é encerrado.

#####[FA02] - Atualizar jogo.
1. O Usuário seleciona o jogo que irá editar.
2. O sistema abre a página do jogo com os campos preenchidos.
3. O Usuário seleciona a opção de atualizar o jogo.
4. O usuário altera os dados dos jogos. [RN01]
5. O sistema valida as informações inseridas. [FE01][FE02]
6. O usuário recebe uma mensagem de confirmação.
7. O usuário aceita os termos.
8. O caso de uso é encerrado.

#### 4.3 - Fluxo de Exceção

#####[FE01] - Campo em branco
<p aling="justify">
No passo 8 do fluxo principal ou no passo 6 do [FA02], o usuário preenche os campos requisitados. O sistema retorna ao passo de entrada dos dados do respectivo fluxo.

</p>

#####[FE02] - Dados inválidos

<p aling="justify">
No passo 8 do fluxo principal ou no passo 6 do [FA02], o usuário preenche os campos requisitados de maneira inválida. O sistema retorna ao passo de entrada dos dados do respectivo fluxo.

</p>

<<<<<<< 92af4c4af1f4825761a6c72a7834112072873c54
### 6. Regras de Negócio
#####[RN01] - Dados de cadastro/atualização do jogo
=======

### 5 - Regras de Negócio

##### [RN01] - Dados de cadastro/atualização do jogo

>>>>>>> [update] UC 01 specification (markdown)


| Nome do campo                   | Formato                                | Obrigatoriedade      |   
|:-------------------------------:|:--------------------------------------:|:--------------------:|
| Nome                            | Texto com no máximo 100 caracteres     | Sim                  |
| Descrição                       | Texto com no máximo 1000 caracteres    | Sim                  |
| Ano de lançamento               | Data selecionada através de calendário | Sim                  |
| Categoria                       | Texto com no máximo 20 caracteres      | Sim                  |
| Imagens para download           |                                        | Não                  |
| Vídeos para download            |                                        | Não                  |
| Trilha sonora para download     |                                        | Não                  |
| Imagens                         |                                        | Sim                  |
| Vídeos                          |                                        | Sim                  |
| Pacote com instaladores Linux   |                                        | Sim                  |
| Pacote com instaladores Windows |                                        | Sim                  |
| Pacote com instaladores MacOS   |                                        | Sim                  |
| Equipe de desenvolvedores       | Texto com no máximo 1000 caracteres    | Sim                  |
| Link para o repositório GitHub  | Texto com no máximo 256 caracteres     | Não                  |


