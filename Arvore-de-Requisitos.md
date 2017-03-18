Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 16/03/2017 | 0.1    | Estruturando o documento     | Artur Bersan  |
| 16/03/2017 | 0.2    | Problema | Artur Bersan  |
| 17/03/2017 | 0.3    | Necessidade     | Artur Bersan  |
| 18/03/2017 | 0.4    | Característica     | Artur Bersan  |


## Sumário

1. [Problema]
2. [Necessidade]
3. [Característica]
4. [Caso de Uso]
5. [Matriz de rastreabilidade (Necessidades X Características)]
6. [Matriz de rastreabilidade (Característica X Casos de uso)]
7. [Diagrama de Rastreabilidade]

## 1. Problema

| ID  | O Problema é                                                                                              | Afeta             | Cujo Impacto é                                                                                                                                                                              | Uma boa Solução seria                                                |
|-----|-----------------------------------------------------------------------------------------------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| PB 01 | A pouca visibilidade dos jogos produzidos pelos alunos da Universidade de Brasília em disciplinas disponibilizadas pela universidade.  | Os desenvolvedores dos jogos, seus possíveis clientes ou jogadores e futuros contribuintes para os softwares em questão. | O não reconhecimento pelos trabalhos realizados nessas disciplinas, a não utilização e conhecimento dos jogos produzidos e o difícil acesso para futuros contribuidores para a continuidade dos softwares. | Uma plataforma de disponibilização dos jogos |


## 2. Necessidades

| ID  | Necessidade                                                            | Solução atual                                                                    | Solução proposta                                                   |
|-----|------------------------------------------------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------|
| NE 01 | Disponibilizar os jogos desenvolvidos pelos alunos da UnB para uso do público geral.| O possível cliente deve procurar pelo repositório do jogo, fazer o download e compilar o código, e caso haja dependências, ele deve resolvê-las. | Empacotar os jogos para as mais diversas plataformas (windows, .rpm, .deb e etc) e disponibilizar esses jogos em uma plataforma. |
| NE 02 | Recuperar os jogos desenvolvidos pelos alunos da UnB e fornecé-los como base de estudos ou projetos para contribuição. | O possível aluno/contribuidor raramente sabe da existência desses projetos. | Disponibilizar os jogos com um fácil acesso ao repositório e contato com o desenvolvedor. |
| NE 03 | Divulgar os jogos desenvolvidos pelos alunos da UnB.  | Não existe divulgação.  | Disponibilizar uma breve descrição dos jogos e um vídeo na plataforma.
| NE 04 | Reportar novos bugs encontrados pelos usuários.  | O usuário entra em contato com o e-mail do desenvolvedor e reporta o bug encontrado.  | O usuário reportaria o bug na plataforma e já seria mapeado como issue.

## 3. Características 

| ID  | Característica                                                                                                                     |
|-----|------------------------------------------------------------------------------------------------------------------------------------|
| C01 | O sistema deve disponibilizar os jogos empacotados para as mais diversas plataformas com um padrão de empacotamento entre todos os jogos da plataforma  |
| C02 | O sistema deve disponibilizar os jogos em um portfólio |
| C03 | O sistema deve disponibilizar uma página por jogo |
| C04 | O sistema deve disponibilizar uma série de screen shots do jogo |
| C05 | O sistema deve disponibilizar uma breve descrição do jogo com link pro repositório e contato com os desenvolvedores |
| C06 | O sistema deve disponibilizar um vídeo de exposição do jogo |
| C07 | O sistema deve disponibilizar estatística dos jogos |
| C08 | O sistema deve disponibilizar uma área para gerenciamento do site
| C09 | O sistema deve disponibilizar uma área de post e blog
| C10 | O sistema deve ser responsivo 

## Imagem da Matriz de Requisitos
![EAPV1.0](imagem/matriz_de_requisitos.png)
