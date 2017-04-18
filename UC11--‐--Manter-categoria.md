### 1 - Descrição
<p align="justify">
Esse caso de uso é destinado ao administrador que quer adicionar, visualizar, remover ou atualizar as categorias de um jogo no sistema.
</p>

### 2 - Atores
<p align="justify">
Esse caso de uso é destinado ao administrador administrador que quer adicionar, visualizar, remover e atualizar as categorias de um jogo do sistema.
</p>

### 2 - Atores
>>>>>>> 87bdaad46b2448c0f0e9ec054d3746522cb6bed5
Administrador.

### 3 - Condições

#### 3.1 - Pré-Condições

O administrador deve estar logado no sistema.

#### 3.2 - Pós-Condições
<p align="justify">
A categoria é devidamente adicionada, visualizada, atualizada ou deletada.
</p>

>>>>>>> 87bdaad46b2448c0f0e9ec054d3746522cb6bed5
### 4 - Fluxo de Eventos
#### 4.1 - Fluxo Principal
<p align="justify">
O fluxo principal inicia quando o administrador acessa a opção 'manter categoria'.
</p>

1. O caso de uso UC03 Logar no sistema é incluído.
2. O sistema carrega as categorias registradas.
3. O administrador seleciona adicionar uma categoria. [FA01][FA02][FA03]
4. O administrador preenche todos os campos. [RN04]
5. O administrador clica no botão salvar.
>>>>>>> 87bdaad46b2448c0f0e9ec054d3746522cb6bed5
6. O sistema valida os dados.[FE01][FE02]
7. O sistema retorna uma mensagem de sucesso para o administrador.
8. O caso de uso é encerrado.

#### 4.2 - Fluxos Alternativos

##### [FA01] - Atualizar categoria

1. O administrador seleciona a opção para editar a categoria.
2. O sistema abre o formulário da categoria com os campos preenchidos.
3. O administrador altera os dados da categoria. [RN01]
4. O administrador seleciona a opção para salvar as informações. [FA04]

1. O administrador seleciona a opção para editar a categoria.
2. O sistema abre o formulário da categoria com os campos preenchidos.
3. O administrador altera os dados da categoria. [RN04]
4. O administrador seleciona a opção para salvar as informações. [FA04]
>>>>>>> 87bdaad46b2448c0f0e9ec054d3746522cb6bed5
5. O sistema valida as informações inseridas. [FE01][FE02]
6. O administrador recebe uma mensagem de confirmação.
7. O administrador clica no botao 'sim, tenho certeza'.
8. O caso de uso é encerrado.

##### [FA02] - Remover categoria

1. O administrador seleciona a categoria que irá remover.
2. O administrador seleciona a opção de remover categoria.
3. O administrador recebe uma mensagem de confirmação.
4. O administrador clica no botao 'sim, tenho certeza'.
5. O caso de uso é encerrado.

##### [FA03] - Visualizar categoria

1. O administrador seleciona a categoria.
2. O sistema redireciona o administrador para a página da categoria mostrando suas informações.
3. O caso de uso é encerrado.

#### 4.3 - Fluxo de Exceção

##### [FE01] - Campo em branco.
<p align="justify">
No passo 5 do fluxo principal e 5 do [FA01], o administrador não preenche o campo "Nome da categoria". O sistema retorna ao passo 4 do respectivo fluxo.
</p>

##### [FE02] - Campo inválido.
<p align="justify">
No passo 5 do fluxo principal e 5 do [FA01], o administrador preenche os campos requisitados de maneira inválida. O sistema retorna ao passo 4 do respectivo fluxo.
</p>
