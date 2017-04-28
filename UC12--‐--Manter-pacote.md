### 1 - Descrição
<p align="justify">
Esse caso de uso é destinado ao administrador que quer adicionar, visualizar, remover ou atualizar os pacotes de um jogo no sistema.
</p>

### 2 - Atores

Administrador.

### 3 - Condições

#### 3.1 - Pré-Condições

O administrador deve estar logado no sistema.

#### 3.2 - Pós-Condições
<p align="justify">
O pacote é devidamente adicionado, visualizado, atualizado ou deletado.
</p>


### 4 - Fluxo de Eventos
#### 4.1 - Fluxo Principal
<p align="justify">
O fluxo principal inicia quando o administrador acessa a opção 'Packages'.
</p>

1. O caso de uso UC03 é incluído.
2. O sistema carrega os pacotes registrados.
3. O administrador seleciona adicionar um pacote. [FA01][FA02][FA03]
4. O administrador preenche todos os campos. [[RN03](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Regras_de_Negocio)]
5. O administrador clica no botão salvar.
6. O sistema valida os dados.[FE01][FE02]
7. O sistema retorna uma mensagem de sucesso para o administrador.
8. O caso de uso é encerrado.

#### 4.2 - Fluxos Alternativos

##### [FA01] - Adicionar plataforma
1. O sistema carrega as plataformas registradas.
2. O administrador seleciona adicionar uma plataforma.
3. O administrador preenche todos os campos. [[RN05](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Regras_de_Negocio)]
4. O administrador clica no botão salvar.
5. O sistema valida os dados.[FE01][FE02]
6. O sistema retorna uma mensagem de sucesso para o administrador.
7. O caso de uso é encerrado.

##### [FA02] - Remover pacote
1. Usuário seleciona o pacote que irá remover.
2. O administrador seleciona a opção de remover o pacote.
3. O administrador recebe uma mensagem de confirmação.
4. O administrador clica no botao 'sim, tenho certeza'.
5. O caso de uso é encerrado.

##### [FA03] - Atualizar pacote
1. O administrador seleciona o pacote que irá atualizar.
2. O sistema abre o formulário do pacote com os campos preenchidos.
3. O administrador altera os dados do pacote. [[RN03](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Regras_de_Negocio)]
4. O administrador seleciona a opção para salvar as informações. [FA04]
5. O sistema valida as informações inseridas. [FE01][FE02]
6. O administrador recebe uma mensagem de confirmação.
7. O administrador clica no botao 'sim, tenho certeza'.
8. O caso de uso é encerrado.

##### [FA04] - Cancelar atualização
1. O administrador seleciona a opção para cancelar a edição da categoria.
2. O caso de uso é encerrado.

#### 4.3 - Fluxo de Exceção

##### [FE01] - Campo em branco.
<p align="justify">
No passo 6 do fluxo principal, 5 dos [FA01], [FA03], o administrador não preenche os campos obrigatórios requisistados pelo sistema. O sistema retorna ao passo 4 do respectivo fluxo.
</p>

##### [FE02] - Campo inválido.
<p align="justify">
No passo 6 do fluxo principal, 5 dos [FA01], [FA03], o administrador preenche os campos requisitados de maneira inválida. O sistema retorna ao passo 4 do respectivo fluxo.
</p>
