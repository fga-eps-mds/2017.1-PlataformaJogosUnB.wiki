### 1 - Descrição 
<p align="justify">
Esse caso de uso é destinado ao usuário administrador que quer adicionar, visualizar, remover e atualizar as mídias de um jogo do sistema. 
</p>

### 2 - Atores 
Administrador.

### 3 - Condições

#### 3.1 - Pré-Condições
O usuário deve estar cadastrado no sistema e também deve ter feito o login.
#### 3.2 - Pós-Condições
<p align="justify">
Ao final desse caso de uso, a mídia deverá ter sido devidamente adicionada, visualizada, removida ou atualizada.
</p>


### 4 - Fluxo de Eventos 
#### 4.1 - Fluxo Principal
<p align="justify">
O fluxo principal inicia quando o usuário acessa a opção para manter a mídia, por linha de comando ou pela plataforma.
</p>

1. O caso de uso UC03 Logar no sistema é incluído.
2. O sistema carrega as mídias registradas.
3. O usuário seleciona adicionar uma mídia. [FA01][FA02][FA03]
4. O usuário preenche todos os campos. [RN01]
5. O usuário clica no botão salvar.
6. O sistema valida os dados.[FE01][FE02]
7. O sistema retorna uma mensagem de sucesso para o usuário.
8. O caso de uso é encerrado.

#### 4.2 - Fluxos Alternativos

##### [FA01] - Atualizar mídia
1. O usuário seleciona a opção para editar a mídia.
2. O sistema abre o formulário da mídia com os campos preenchidos. 
3. O usuário altera os dados da mídia. [RN01]
4. O usuário seleciona a opção para salvar as informações. [FA04]
5. O sistema valida as informações inseridas. [FE01][FE02]
6. O usuário recebe uma mensagem de confirmação.
7. O usuário aceita os termos.
8. O caso de uso é encerrado.

##### [FA02] - Remover mídia
1. Usuário seleciona a mídia que irá remover.
2. O usuário seleciona a opção de remover mídia.
3. O usuário recebe uma mensagem de confirmação.
4. O usuário aceita os termos.
5. O caso de uso é encerrado.

##### [FA03] - Visualizar mídia
1. Usuário seleciona a mídia.
2. O sistema redireciona o usuário para a página da mídia mostrando suas informações.
3. O caso de uso é encerrado.

##### [FA04] - Cancelar atualização
1. O usuário seleciona a opção para cancelar a edição da mídia.
2. O caso de uso é encerrado.

#### 4.3 - Fluxo de Exceção

##### [FE01] - Campo em branco.
<p align="justify">
No passo 6 do fluxo principal e 5 do [FA01], o usuário não preenche os campos obrigatórios. O sistema retorna ao passo 4 do respectivo fluxo.
</p>

##### [FE02] - Campo inválido.
<p align="justify">
No passo 6 do fluxo principal e 5 do [FA01], o usuário preenche os campos requisitados de maneira inválida. O sistema retorna ao passo 4 do respectivo fluxo.
</p>

### 5 - Regras de Negócio
##### [RN01] - Dados da mídia


| Nome do campo                | Formato                                    | Obrigatoriedade |   
|:----------------------------:|:------------------------------------------:|:---------------:|
| Imagens para download        | 											| Não             |
| Vídeos para download         |                                            | Não             |
| Trilha sonora para download  |                                            | Não             |
| Imagens                      |                                            | Sim             |
| Vídeos                       |                                            | Sim             |
