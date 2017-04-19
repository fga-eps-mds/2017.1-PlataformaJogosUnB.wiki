## Release Features

### Features Marketing
A UniGames será a plataforma de jogos oficial da Universidade de Brasília. Nesta primeira versão serão apresentados os primeiros recursos da plataforma. Eles foram escolhidos e desenvolvidos com foco nos pontos que garantem o funcionamento do site e uma experiência inicial de usuário.

### 1 - Gerência da Plataforma

A gerência da plataforma foi pensada de forma que um usuário administrador consiga cadastrar os jogos adicionando todas as informações, mídias e pacotes pertinentes e eles já serão integrados de forma automática em todas as páginas necessárias, tornando a gerência fácil de ser realizada.

### 2 - API de comunicação 

A plataforma disponibilizará uma API para versatilizar o modo como a gerência será realizada. Nesta primeira versão foram implementadas as serializações das requisições, possibilitando utilizar da linha de comando para alguns tipos de atividade, desde que seja utilizado algum software que manipule tais requisições.


## Problemas conhecidos
### 1 - Falta de restrição do papel da imagem obrigatória

Uma imagem é obrigatória para o cadastro do jogo. Essa foto deverá ser a imagem de capa, porém, essa verficação ainda não é feita.

### 2 - Falta de validação do formato

As imagens, vídeos e pacotes adicionados na plataforma ainda não estão tendo seus formatos validados.

### 3 - Adição de uma mídia por seleção

O administrador atualmente pode selecionar uma mídia por vez para adição ao jogo.

### 4 - A deleção de uma mídia não apaga a mídia do banco

Ao apagar uma mídia ela não está sendo apagada do banco, só seu objeto deixa de existir.

### 5 - Redução do tamanho da imagem para adaptação ao contexto da mesma

Ao adicionar uma imagem, ela está sendo atribuida para a sua posição com as dimensões originais, o que pode distorcer a apresentação de certos elementos.

### 6 - Tamanho não limitado do pacote
Atualmente não há restrições estipuladas pela aplicação para o tamanho do pacote.

### 7 - Falta de verificações sobre o pacote

Os pacotes não estão sendo verificados com relação à integridade dos arquivos e busca por vírus.

### 9 - Sem exibição de miniaturas de vídeos e trilhas sonoras

Nos sliders os vídeos são adicionados mas não aparecem miniaturas deles


