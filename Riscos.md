# Riscos do Projeto

Este documento contém os Riscos levantados no projeto.

## Histórico de Revisões
| Data | Versão | Descrição | Autores |
|:----:|:------:|:---------:|:-------:|
| 30/03/2017 | 0.1 | Criação dos Riscos | Arthur Temporim / Artur Bersan / Matheus Miranda/ Marcelo Herton |
| 02/04/2017 | 1.0 | SWOT e EAR adicionados | Arthur Temporim |
| 04/04/2017 | 2.0 | Interpretação dos Riscos adicionado | Arthur Temporim |
| 14/04/2017 | 2.1 | Atualização do documento | Arthur Temporim |
| 15/04/2017 | 2.2 | Atualização do documento | Arthur Temporim |
| 15/04/2017 | 3.0 | Colocando o tempo gasto por risco negativo | Arthur Temporim |

## 1. Riscos Negativos

### 1.1. Documentação dos Riscos

| ID | Se | por conta | o impacto será | Categoria EAR |
|:--:|:--:|:---------:|:--------------:|:-------------:|
| RN01 | o cliente não aprovar a qualidade | da inexperiência da equipe de desenvolvimento | a não aprovação do sistema. | 2.3.Cliente |
| RN02 | a equipe finalizar o software antes do tempo previsto | da rápida absorção de conhecimento | perda de dinheiro do cliente. | 4.1.Estimativa |
| RN03 | o prazo do projeto for reduzido | de definição da disciplina | o replanejamento do projeto.  | 4.3.planejamento |
| RN04 | houver problemas na comunicação da equipe | da equipe ser numerosa | dificuldade no gerênciamento. | 4.4.Comunicação |
| RN05 | o escopo for muito pequeno | da equipe ser numerosa | terminar o projeto antes do prazo. | 1.4.Desempenhos e Confiabilidade |
| RN06 | um membro da equipe desistir da disciplina | de motivos diversos | enfraquecimento do desempenho da equipe. | 3.2.Recursos |
| RN07 | um membro da equipe ficar ausente | de motivos diversos | enfraquecimento temporário do desempenho da equipe. |  3.2.Recursos |
| RN08 | o cliente mudar o escopo | de definição da disciplina | replanejamento do projeto. | 4.4.Comunicação |
| RN09 | as atividades não forem feitas| da falta de integração da equipe de desenvolvimento | atraso no cronograma. | 4.1 Estimativas |
| RN10 | a equipe de gerência não tiver domínio do código | da falta de experiência com a tecnologia | baixa produtividade. |  4.3.Controle |
| RN11 | a equipe não conseguir desenvolver a arquitetura | da complexidade da solução arquitetural | o produto não será entregue em conformidade com o planejamento. | 4.3.planejamento |
| RN12 | houver perda de equipamentos | da falta de segurança do campus | aumento do custo do projeto. | 2.4.Segurança |

### 1.2 Interpretação

<table>
  <tr>
    <th>ID</th>
    <th>Impacto</th>
    <th>Probabilidade</th>
    <th>Prioridade</th>
    <th>Estratégia</th>
    <th>Responsável</th>
    <th>Hora estimada</th>
  </tr>

  <tr>
    <td>RN01</td>
    <td>Muito Alto</td>
    <td>Média</td>
    <td>Alta</td>
    <td>Prevenir</td>
    <td>Matheus</td>
    <td>253,5 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      A coleta de métricas de qualidade de código deve ser feita. De acordo com seu resultado, medidas para melhorar o código ou resolver problemas devem ser tomadas.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
      Dar treinamento e coletar métricas para garantir que o nível de qualidade é statisfatório.
    </td>
  </tr>

  <tr>
    <td>RN02</td>
    <td>Baixo</td>
    <td>Muito Baixa</td>
    <td>Baixa</td>
    <td>Mitigar</td>
    <td>Eduardo</td>
    <td>0 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Verificar se as atividades são feitas antes do previsto.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
    GPP deve agir para diminuir ao máximo erros de planejamento.
    </td>
  </tr>

  <tr>
    <td>RN03</td>
    <td>Alto</td>
    <td>Média</td>
    <td>Média</td>
    <td>Aceitar</td>
    <td>Artur</td>
    <td>82 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Verificar com a professora se ocorreram ou vão ocorrer mudanças no calendário da disciplina.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
    A equipe deve estar pronta para agir, aplicando o plano de mudanças. Porém não tem como eliminar esse risco.
    </td>
  </tr>

  <tr>
    <td>RN04</td>
    <td>Médio</td>
    <td>Muito Alta</td>
    <td>Alta</td>
    <td>Prevenir</td>
    <td>Marcelo</td>
    <td>169 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Assegurar que todos os integrantes estão nos canais de comunicação.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
    GPP deve planejar e gerênciar a comunicação ao longo de todo o projeto.
    </td>
  </tr>

  <tr>
    <td>RN05</td>
    <td>Baixo</td>
    <td>Alta</td>
    <td>Baixa</td>
    <td>Prevenir</td>
    <td>Arthur</td>
    <td>0 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Verificar se os UCs dividos entre as iterações foram entregues. Caso a entrega seja finalizada antes do previsto, é um indicativo que a equipe pode suportar mais casos de uso por iteração e assim finalizar o projeto antes do prazo.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
		O planejamento do projeto deve levantar features do sistema que podem ser acrescentadas de acordo com a necessidade, assim aumentando o escopo de acordo com o necessário. Também deve alocar o esforço da equipe de acordo com o planejamento.
    </td>
  </tr>

  <tr>
    <td>RN06</td>
    <td>Alto</td>
    <td>Alta</td>
    <td>Alta</td>
    <td>Mitigar</td>
    <td>Marcelo</td>
    <td>169 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Todos os integrantes foram informardos para avisar caso desistam da disciplina. O monitoramento será a verificação se algum membro informa a sua desistência.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
		  Rotacionar o conhecimento dos integrantes de forma a minimizar o impacto da perda de um integrante.
    </td>
  </tr>

  <tr>
    <td>RN07</td>
    <td>Médio</td>
    <td>Muito Alta</td>
    <td>Alta</td>
    <td>Mitigar</td>
    <td>Arthur</td>
    <td>100 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Todos os mebros foram avisados para informar com a maior antecedência possível se tiverem viagens, problemas de saúde ou qualquer outro impedimento que não permita a contribuição temporária ao projeto. O monitoramento será acompanhar o aviso de ausência dos integrantes.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
		Deve-se acompanhar os membros de forma que seja avisado com a maior antecedência possível sua ausência.
    </td>
  </tr>

  <tr>
    <td>RN08</td>
    <td>Muito Alto</td>
    <td>Média</td>
    <td>Média</td>
    <td>Aceitar</td>
    <td>Artur</td>
    <td>338 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Confirmar o escopo atual do projeto em todas as reuniões com cliente, afim de verificar se existem mudanças que podem impactar o projeto.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
		Não existem atitudes para eliminar esse risco, tendo em vista que as definições do cliente deve ser acatadas. Porém todo o planejamento de mudanças deve ser aplicado para diminuir ao máximo o impacto do risco.
    </td>
  </tr>

  <tr>
    <td>RN09</td>
    <td>Alto</td>
    <td>Alta</td>
    <td>Alta</td>
    <td>Prevenir</td>
    <td>Matheus</td>
    <td>169 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Verificar se as atividades estão sendo entregues dentro do prazo determidado no cronograma.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
		  Reorganizar cronograma caso alguma atividade seja finalizada antes ou depois do prazo. Porém os deadlines das disciplinas devem ser levados em conta.
    </td>
  </tr>

  <tr>
    <td>RN10</td>
    <td>Alto</td>
    <td>Alta</td>
    <td>Média</td>
    <td>Mitigar</td>
    <td>Matheus</td>
    <td>200 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Verficar se as atividades de implementação em que envolvem integrantes de GPP são entregues no prazo.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
		  Rotacionar conhecimento entre os integrantes de forma que os mais experiêntes possam ajudar os menos experiêntes.
    </td>
  </tr>

  <tr>
    <td>RN11</td>
    <td>Muito Alto</td>
    <td>Média</td>
    <td>Alta</td>
    <td>Prevenir</td>
    <td>Eduardo</td>
    <td>507 horas</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Verificar se o software está de acordo com a arquitetura planejada e documentada acessando classes, pastas e organização do framework.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
		Treinamentos e aulas devem ser fornecidas aos desenvolvedores visando garantir a total compreensão da arquitetura.
    </td>
  </tr>

  <tr>
    <td>RN12</td>
    <td>Alto</td>
    <td>Média</td>
    <td>Média</td>
    <td>Prevenir</td>
    <td>Artur</td>
    <td>R$ 1.999,00</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=6>
      Os integrantes que tiverem seus equipamentos de desenvolvimento roubados ou estraviados devem informar a equipe de GPP.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=6>
		Caronas e Reuniões diárias devem ser priorizadas para garantir a segurança dos integrantes. Reuniões noturnas devem ser evitadas.
    </td>
  </tr>
</table>

## 2. Riscos Positivos

### 2.1. Documentação
| ID | Se | por conta | o impacto será | Categoria EAR |
|:--:|:--:|:---------:|:--------------:|:-------------:|
| RP01 | o design for implementado com boa usabilidade | da experiência em design de um integrante | qualidade na interface de usuário | 1.3.Complexidade e interfaces |
| RP02 | o software for hospedado na infraestrutura do lappis | de haver integrantes com conhecimento de implatação que fazem parte do LAPPIS e possuem a permissão para implantar o sistema | economia de recursos | 2.1.Terceiros |
| RP03 | a equipe de design quiser colaborar com o projeto | de motivos acadêmicos e profissionais | maior qualidade na interface de usuário | 2.1.Terceiros |
| RP04 | terceiros se interessarem com o projeto | da visibilidade da plataforma | financiamento do software | 3.3.Financiamento |

### 2.2 Interpretação

<table>
	<tr>
		<th>ID</th>
		<th>Impacto</th>
		<th>Probabilidade</th>
		<th>Prioridade</th>
		<th>Estratégia</th>
		<th>Responsável</th>
	</tr>

  <tr>
    <td>RP01</td>
    <td>Alto</td>
    <td>Média</td>
    <td>Média</td>
    <td>Explorar</td>
    <td>Eduardo</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=5>
      Verificar se o integrante com mais experiência está com carga de atividades reduzidas para investir mais tempo em auxílio para equipe de desenvolvimento.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=5>
		O integrante com maior conhecimento de design deve gerênciar a implementação da interface do sistema.
    </td>
  </tr>

  <tr>
    <td>RP02</td>
    <td>Alto</td>
    <td>Muito Alta</td>
    <td>Muto Alta</td>
    <td>Explorar</td>
    <td>Matheus</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=5>
      Verificar se a estrutura do LAPPIS e as permissões para implantar o software nos servidores deles ainda existe por meio de comunicação com os reponsáveis pelo laboratório.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=5>
		A comunicação e planejamento da relação entre a equipe e o LAPPIS deve ser feito de forma a garantir que essa oportunidade se torne realidade.
    </td>
  </tr>

  <tr>
    <td>RP03</td>
    <td>Médio</td>
    <td>Muito Alta</td>
    <td>Alta</td>
    <td>Melhorar</td>
    <td>Eduardo</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=5>
      Verificar os artefatos e as mensagens de colaboração de designers com integrantes do projeto.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=5>
		Se a contribuição se concretizar os artefatos de colaboração devem ser usados e evoluidos visando agregar valor ao sistema.
    </td>
  </tr>

  <tr>
    <td>RP04</td>
    <td>Alto</td>
    <td>Baixa</td>
    <td>Baixa</td>
    <td>Compartilhar</td>
    <td>Arthur</td>
  </tr>
  <tr>
    <td><b>Monitoramento</b></td>
    <td colspan=5>
      Checar os meios de comunicação e se mensagens aos integrantes da equipe possuem oportunidades de financiamento.
    </td>    
  </tr>
  <tr>
    <td><b>Resposta</b></td>
    <td colspan=5>
		Deve-se analisar o financiamento e compartilhar o capital com a universidade de acordo com a inteção dos clientes e professores relacionados ao projeto.
    </td>
  </tr>
</table>

## 3. EAR

Segue abaixo a Estrutura Analítica de Riscos definida pela equipe de Gerência.

![EAR](imagem/ear.png)

## 4. SWOT

Após a reunião da equipe de Gerência, os seguintes dados foram identificados:

<table>
  <tr>
    <td>
      <center><h3>FORÇAS</h3></center>
      <p>
      Cliente técnico
      <p>
      Equipe de GCS contribuindo para o projeto
      <p>
      Integração da equipe de GPP
      <p>
      Integrante com grande conhecimento de design
      <p>
      Equipe de desenvolvimento grande
      <p>
      Equipe de desenvolvimento com rápida absorção de conhecimento
      <p>
    </td>
    <td>
      <center><h3>OPORTUNIDADES</h3></center>
      <p>
      Infraestrutura do LAPPIS disponível para implantar o Software
      <p>
      Extensão do software implementada por alunos e terceiros
      <p>
      Relação de várias disciplinas com o software
      <p>
      O software ser financiado
      <p>      
    </td>
  </tr>
  <tr>
    <td>
      <center><h3>FRAQUEZAS</h3></center>
      <p>
      Integração da equipe de desenvolvimento
      <p>
      Pouca experiência com a tecnologia
      <p>
      Comunicação de toda equipe (interna / externa)
      <p>
      Equipe de Gerência sem experiência com gerênciamento
    </td>
    <td>
    <center><h3>AMEAÇAS</h3></center>
    <p>
    Mudança no calendário
    <p>
    Perda de membros na equipe
    <p>
    Mudança do escopo
    <p>
    Atrasos na entrega de atividades
    <p>
    Erro de planejamento da equipe
    <p>
    Produto não atender ao cliente
    <p>
    Perda de equipamentos
    </td>
  </tr>
</table>
