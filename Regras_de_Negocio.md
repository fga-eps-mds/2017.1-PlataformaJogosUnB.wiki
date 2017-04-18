----------
## Histórico  de Revisões

| Data | Versão | Descrição | Autores |
|:----:|:------:|:---------:|:-------:|
| 18/04/2017 | 1.0 | Junção das regras de negócio no mesmo artefato | Arthur Temporim |

Este documento contém, as regras de negócio levantadas.

## [RN01] - Dados de cadastro/atualização do jogo

| Nome do campo                   | Formato                                | Obrigatoriedade      |   
|:-------------------------------:|:--------------------------------------:|:--------------------:|
| Nome                            | Texto com no máximo 100 caracteres     | Sim                  |
| Descrição                       | Texto com no máximo 1000 caracteres    | Sim                  |
| Ano de lançamento               | Data selecionada através de calendário | Sim                  |
| Versão                          | Palavra com no máximo 10 caracteres    | Sim                  |
| Equipe de desenvolvedores       | Texto com no máximo 1000 caracteres    | Sim                  |
| Link para o repositório GitHub  | Texto com no máximo 256 caracteres     | Não                  |

## [RN02] - Dados de login

| Nome do campo  | Formato                | Obrigatoriedade |   
|:--------------:|:---------------------------------------:|:----:|
| Nome de usuário| Texto com no máximo 30 caracteres       | Sim  |
| Senha | Texto com no mínimo 8 caracteres, sequência de caracteres não utilizada usualmente (Ex.: 1234, abcd), deve conter letras e números e não deve ser semelhante a informações pessoais| Sim |

## [RN03] - Dados de login

| Nome do campo                   | Formato         | Obrigatoriedade      |   
|:-------------------------------:|:---------------:|:--------------------:|
| Pacote com instalador Windows   | Extensão ".exe" | Sim                  |
| Pacote com instalador Linux     | Extensão ".deb" | Sim                  |
| Pacote com instalador MacOS     | Extensão ".app" | Sim                  |

## [RN04] - Dados da categoria

| Nome do campo          | Formato                                 | Obrigatoriedade |   
|:----------------------:|:---------------------------------------:|:---------------:|
| Nome da categoria      | Texto com no máximo 20 caracteres       | Sim             |
| Descrição da categoria | Texto com no máximo 50 caracteres       | Não             |

## [RN05] - Dados do pacote

| Nome do campo          | Formato                                 | Obrigatoriedade |   
|:----------------------:|:---------------------------------------:|:---------------:|
| Pacote com instalador  | Extensão do arquivo (Ex.: ".exe")       | Sim             |

## [RN06] - Dados da plataforma

| Nome do campo| Formato                                 | Obrigatoriedade |   
|:------------:|:---------------------------------------:|:---------------:|
| Nome         | Texto com no máximo 20 caracteres       | Sim             |

## [RN07] - Dados da mídia

| Nome do campo                | Formato                                    | Obrigatoriedade |   
|:----------------------------:|:------------------------------------------:|:---------------:|
| Imagens para download        | 											| Não             |
| Vídeos para download         |                                            | Não             |
| Trilha sonora para download  |                                            | Não             |
| Imagens                      |                                            | Sim             |
| Vídeos                       |                                            | Sim             |
