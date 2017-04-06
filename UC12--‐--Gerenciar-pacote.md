### 1 - Descrição 
<p align="justify">
Esse caso de uso é destinado ao usuário administrador que quer adicionar, remover e atualizar os pacotes de um jogo do sistema. 
</p>

### 2 - Atores 
Administrador.

### 3 - Condições

#### 3.1 - Pré-Condições
O usuário deve estar cadastrado no sistema e também deve ter feito o login.
#### 3.2 - Pós-Condições
<p align="justify">
Ao final desse caso de uso, o pacote deverá ter sido devidamente adicionado, removido ou atualizado.
</p>


### 4 - Fluxo de Eventos 
#### 4.1 - Fluxo Principal
<p align="justify">
O fluxo principal inicia quando o usuário acessa a opção para manter o pacote, por linha de comando ou pela plataforma.
</p>

1. O caso de uso UC03 Logar no sistema é incluído.
2. O sistema carrega os pacotes registrados.
3. O usuário seleciona adicionar um pacote. [FA01][FA02][FA03]
4. O usuário preenche todos os campos. [RN01]
5. O usuário clica no botão salvar.
6. O sistema valida os dados.[FE01][FE02]
7. O sistema retorna uma mensagem de sucesso para o usuário.
8. O caso de uso é encerrado.

#### 4.2 - Fluxos Alternativos

##### [FA01] - Adicionar plataforma
1. O sistema carrega as plataformas registradas.
2. O usuário seleciona adicionar uma plataforma.
3. O usuário preenche todos os campos. [RN02]
4. O usuário clica no botão salvar.
5. O sistema valida os dados.[FE01][FE02]
6. O sistema retorna uma mensagem de sucesso para o usuário.
7. O caso de uso é encerrado.

##### [FA02] - Remover pacote
1. Usuário seleciona o pacote que irá remover.
2. O usuário seleciona a opção de remover o pacote.
3. O usuário recebe uma mensagem de confirmação.
4. O usuário aceita os termos.
5. O caso de uso é encerrado.

##### [FA03] - Atualizar pacote
1. O usuário seleciona a opção para editar o pacote.
2. O sistema abre o formulário do pacote com os campos preenchidos. 
3. O usuário altera os dados do pacote. [RN01]
4. O usuário seleciona a opção para salvar as informações. [FA04]
5. O sistema valida as informações inseridas. [FE01][FE02]
6. O usuário recebe uma mensagem de confirmação.
7. O usuário aceita os termos.
8. O caso de uso é encerrado.

##### [FA04] - Cancelar atualização
1. O usuário seleciona a opção para cancelar a edição da categoria.
2. O caso de uso é encerrado.

#### 4.3 - Fluxo de Exceção

##### [FE01] - Campo em branco.
<p align="justify">
No passo 6 do fluxo principal, 5 dos [FA01], [FA03] e [FA05], o usuário não preenche os campos obrigatórios requisistados pelo sistema. O sistema retorna ao passo 4 do respectivo fluxo.
</p>

##### [FE02] - Campo inválido.
<p align="justify">
No passo 6 do fluxo principal, 5 dos [FA01], [FA03] e [FA05], o usuário preenche os campos requisitados de maneira inválida. O sistema retorna ao passo 4 do respectivo fluxo.
</p>

### 5 - Regras de Negócio
##### [RN01] - Dados do pacote


| Nome do campo          | Formato                                 | Obrigatoriedade |   
|:----------------------:|:---------------------------------------:|:---------------:|
| Pacote com instalador  | Extensão do arquivo (Ex.: ".exe")       | Sim             |

##### [RN02] - Dados da plataforma


| Nome do campo| Formato                                 | Obrigatoriedade |   
|:------------:|:---------------------------------------:|:---------------:|
| Nome         | Texto com no máximo 20 caracteres       | Sim             |