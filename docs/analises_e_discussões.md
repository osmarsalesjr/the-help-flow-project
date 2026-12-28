# HelpFlow — Documento Oficial de Análise e Discussões

**Projeto:** HelpFlow  
**Disciplina:** Desenvolvimento de Aplicações Web Low-Code  
**Plataforma:** OutSystems 11 (Reactive Web)  
**Ambiente:** Personal Environment — Platform Server 11.42.1  
**Service Studio:** 11.55.102  
**Data de consolidação:** 27/12/2026  
**Status:** Documento consolidado para entrega acadêmica

---

## 1. Problema escolhido, público e solução proposta

### 1.1 Problema

O HelpFlow foi concebido para organizar o atendimento de chamados internos de uma organização. O problema considerado é a dispersão das solicitações em planilhas, mensagens e controles paralelos. Esse cenário dificulta acompanhar quem está responsável por cada demanda, conhecer seu estado, priorizar o atendimento e oferecer aos gestores uma visão consolidada da operação.

A decisão foi tratar o chamado como registro central do processo, reunindo solicitante, grupo responsável, atendente, classificação, prioridade, estado e histórico. Assim, a solução não se limita a registrar solicitações: ela controla o ciclo de atendimento e preserva informações necessárias para acompanhar as mudanças.

### 1.2 Público e perfis

Foram definidos três perfis funcionais:

- **Solicitante:** registra chamados e acompanha solicitações de sua autoria.
- **Atendente:** atua nos chamados dentro do escopo de seus grupos de suporte e executa as etapas de atendimento permitidas.
- **Gestor:** administra grupos e associações de atendentes e possui permissões adicionais de governança, incluindo cancelar e reabrir chamados encerrados.

A separação por perfil foi uma decisão de produto e segurança. As permissões não foram tratadas apenas como elementos da interface: o Core aplica verificações no servidor e as consultas consideram o escopo do usuário.

### 1.3 Solução

O HelpFlow é uma aplicação web para centralizar abertura, classificação, atribuição, acompanhamento, edição e encerramento de chamados. A solução inclui:

- Criação de chamados com validação e cálculo de prioridade;
- Listagem e consulta conforme o perfil;
- Atribuição e reatribuição a atendentes elegíveis;
- Edição controlada e transições de status;
- Histórico de eventos e alterações relevantes;
- Administração de grupos de suporte e associações de atendentes;
- Dashboard com indicadores, filtros e visualização da distribuição dos chamados.

A proposta priorizou regras explícitas e rastreabilidade, evitando que operações críticas dependessem exclusivamente de controles visuais.

---

## 2. Arquitetura da aplicação: Interface, Core e Foundation

A solução foi organizada em três módulos, seguindo a separação de responsabilidades definida para o projeto:

```text
HelpFlow_Interface
        |
        v
    HelpFlow_Core
        |
        v
 HelpFlow_Foundation
```

A Interface não referencia diretamente a Foundation. O Core concentra as regras de negócio e utiliza a Foundation para uma responsabilidade técnica compartilhada.

### 2.1 HelpFlow_Interface

**Responsabilidade:** apresentação e interação com os usuários.

É o módulo Reactive Web que contém a aplicação e suas telas:

- `Dashboard`;
- `TicketList`;
- `TicketDetails`;
- `TicketForm`;
- `TicketEdit`;
- `SupportGroupManagement`;
- Elementos compartilhados de layout, navegação, login e informações do usuário.

A Interface coleta entradas, apresenta resultados e chama ações expostas pelo Core. Também possui validações e verificações para melhorar a experiência, mas elas não substituem as validações de segurança e negócio do servidor.

O módulo utiliza OutSystems UI e componentes de visualização, incluindo `OutSystemsCharts`. A dependência `OutSystemsMaps` também aparece no inventário de dependências; seu uso funcional específico não foi confirmado nas auditorias e, por isso, não é apresentado como funcionalidade homologada.

### 2.2 HelpFlow_Core

**Responsabilidade:** domínio, persistência e regras de negócio.

O Core contém as entidades, os perfis funcionais e as Server Actions que controlam os principais processos. Entre as ações identificadas estão:

- `CreateTicketRecord`;
- `CalculateTicketPriority`;
- `AssignTicket`;
- `SaveTicketEdit`;
- `ValidateStatusTransition`;
- `EvaluateAssigneeEligibility`;
- `GetAssignableUsers`;
- `GetAuthorizedTickets`;
- `GetAuthorizedTicket`;
- `GetAuthorizedTicketHistory`;
- `GetDashboardSummary`;
- `GetDashboardFilterOptions`;
- `ManageUserProfile`;
- `ManageUserSupportGroup`;
- `CreateTicketHistoryRecord`;
- `RecordTicketFieldChanges`.

A criação é disponibilizada por uma Service Action (`CreateTicketRecord`). Ações auxiliares de persistência e histórico, como `UpdateTicketRecord` e `CreateTicketHistoryRecord`, permanecem internas, reduzindo a exposição de operações que não devem ser chamadas diretamente pela Interface.

A autorização de leitura é aplicada no servidor. Em `GetAuthorizedTickets`, o escopo considera o perfil e, para atendentes, as associações ativas com grupos; para solicitantes, limita os resultados aos chamados de sua autoria. Essa decisão evita depender somente de filtros visuais para restringir dados.

### 2.3 HelpFlow_Foundation

**Responsabilidade:** recurso técnico compartilhado, sem regras específicas do domínio de chamados.

O módulo contém a Server Action `Foundation_LogEvent`, com parâmetros como módulo de origem, ação de origem, severidade, mensagem e contexto, retornando um indicador de sucesso (`Logged`).

A ação utiliza o mecanismo de log da plataforma (`Log_Message`). Seu tratamento de exceções foi configurado para que uma falha de logging não interrompa a operação de negócio. A Foundation não contém entidades ou regras de atendimento.

### 2.4 Decisão arquitetural e resultado da auditoria

A auditoria confirmou a direção `Interface → Core → Foundation`, sem referência direta da Interface à Foundation. A separação entre regras do domínio e recurso técnico de logging foi considerada coerente.

Uma decisão com implicações arquiteturais foi identificada: a Interface consome algumas entidades do Core diretamente em consultas de leitura, além de consumir Server Actions e a Service Action. Isso é conveniente para dados de apoio, mas exige atenção para que consultas de chamados não contornem os métodos autorizados do Core. A auditoria confirmou o escopo por perfil em `GetAuthorizedTickets`, mas não verificou exaustivamente todos os aggregates consumidores; portanto, não se declara que toda leitura da Interface foi individualmente auditada.

---

## 3. Modelagem das principais entidades e relacionamentos

O modelo foi organizado em torno da entidade `Ticket`, complementada por entidades de classificação, grupos, associações e histórico. A lista de entidades identificada no Core inclui:

- `Ticket`;
- `Category`;
- `SupportGroup`;
- `UserSupportGroup`;
- `TicketHistory`;
- `TicketHistoryChange`;
- `TicketComment`;
- Entidades estáticas `TicketImpact`, `TicketPriority`, `TicketStatus` e `TicketUrgency`.

Os usuários e seus identificadores são integrados ao mecanismo de usuários da plataforma OutSystems.

### 3.1 Entidade central: Ticket

A entidade `Ticket` concentra os dados necessários para identificar e conduzir uma solicitação. Os atributos inspecionados incluem:

| Grupo | Atributos |
|---|---|
| Identificação e conteúdo | `Id`, `Title`, `Description` |
| Participantes e organização | `RequesterId`, `AssignedToId`, `SupportGroupId` |
| Classificação | `CategoryId`, `ImpactId`, `UrgencyId`, `PriorityId` |
| Estado e datas | `StatusId`, `CreatedOn`, `UpdatedOn`, `ResolvedOn`, `TargetResolutionDate` |
| Concorrência | `Version` |

`RequesterId` identifica quem abriu o chamado; `AssignedToId` identifica o atendente responsável, quando houver; `SupportGroupId` indica o grupo de suporte. Os identificadores de categoria, impacto, urgência, prioridade e status relacionam o chamado às respectivas entidades de classificação.

O atributo `Version` participa do controle otimista de concorrência: as operações comparam a versão esperada com a versão persistida antes de atualizar o registro. A auditoria observou que `Version` é Integer, não autonumérico, não obrigatório no modelo e com valor padrão 0. Em `AssignTicket`, a presença de `ExpectedVersion` é efetivamente exigida pelo fluxo de validação.

### 3.2 Grupos e associações

`SupportGroup` representa os grupos de suporte. `UserSupportGroup` registra a associação entre usuários e grupos, permitindo controlar a participação e sua condição ativa. Essa associação é importante porque a elegibilidade de um atendente depende do vínculo com o grupo do chamado.

A consulta de chamados considera a associação ativa do usuário e a condição ativa do grupo no escopo de atendimento identificado na auditoria de `GetAuthorizedTickets`.

### 3.3 Classificação

As entidades estáticas `TicketStatus`, `TicketPriority`, `TicketImpact` e `TicketUrgency` padronizam os valores utilizados pelo processo. `Category` representa a categoria do chamado.

A prioridade é calculada no Core a partir dos dados de classificação, em vez de depender de um valor livre informado pelo usuário. Isso centraliza a regra e evita que a Interface determine isoladamente a prioridade persistida.

### 3.4 Histórico

`TicketHistory` registra eventos do ciclo de vida do chamado. `TicketHistoryChange` complementa o histórico com informações de alterações de campos, incluindo nome do campo, valor anterior e novo valor (`FieldName`, `PreviousValue`, `NewValue`).

A estrutura foi desenhada para preservar o executor e as mudanças relevantes de status e responsável. A auditoria confirmou a existência dos fluxos de criação de histórico e de registro de alterações, mas alguns detalhes de conversão e persistência de campos não puderam ser verificados integralmente.

`TicketComment` também existe no modelo, mas não foi identificado uso efetivo nas telas e ações inspecionadas. Por isso, é tratado como entidade existente sem uso confirmado, e não como funcionalidade entregue.

### 3.5 Relacionamentos conceituais

A organização funcional do modelo pode ser resumida assim:

```text
User ──< Ticket (RequesterId)
User ──< Ticket (AssignedToId)

SupportGroup ──< Ticket
SupportGroup ──< UserSupportGroup >── User

Category ──< Ticket
TicketStatus ──< Ticket
TicketPriority ──< Ticket
TicketImpact ──< Ticket
TicketUrgency ──< Ticket

Ticket ──< TicketHistory
TicketHistory ──< TicketHistoryChange
```

O diagrama representa os relacionamentos conceituais indicados pelos identificadores e pelo papel das entidades. A auditoria não inspecionou integralmente todos os atributos, tipos, obrigatoriedades e propriedades de chave estrangeira de cada entidade; portanto, o diagrama não deve ser interpretado como especificação física completa do banco.

---

## 4. Principais regras de negócio e workflows

As regras mais importantes foram concentradas no Core. A Interface pode antecipar mensagens e impedir interações inválidas, mas o Core valida novamente perfil, estado, elegibilidade e versão antes de persistir.

### 4.1 Criação e classificação do chamado

O fluxo de criação recebe categoria, impacto, urgência, título e descrição. A ação `CreateTicketRecord` verifica autenticação, perfil permitido e dados de entrada. O contrato não recebe `RequesterId` como parâmetro; a identificação do solicitante é derivada no lado servidor.

Após a validação, `CalculateTicketPriority` calcula a prioridade com base nos dados de classificação. O chamado é persistido e o histórico inicial é preparado e registrado.

**Decisão:** não confiar em um `RequesterId` fornecido livremente pelo cliente e não deixar a prioridade como decisão arbitrária da Interface.

### 4.2 Atribuição de responsável

`AssignTicket` valida o chamado, o responsável solicitado, a elegibilidade e a versão esperada antes de atualizar o registro. O atendente precisa atender aos critérios de perfil e associação ao grupo do chamado.

Foi adotada uma regra explícita de idempotência (decisão F4.7.4):

- Se o chamado já está atribuído ao mesmo responsável e está `IN_PROGRESS`, a operação é considerada sem alteração: retorna sucesso sem nova persistência nem novo histórico;
- Se já está atribuído ao mesmo responsável, mas está em outro status, a operação é bloqueada. Não altera o status e não cria histórico;
- A atribuição/reatribuição válida atualiza o registro, incrementa a versão e gera histórico.

Essa regra evita que uma repetição da mesma solicitação altere silenciosamente o estado do chamado.

### 4.3 Transições de status

A ação `ValidateStatusTransition` centraliza a governança das transições. A matriz implementada e inspecionada inclui:

| Estado atual | Próximos estados permitidos |
|---|---|
| `OPEN` | `CANCELED` |
| `IN_PROGRESS` | `WAITING_REQUESTER`, `RESOLVED`, `CANCELED` |
| `WAITING_REQUESTER` | `IN_PROGRESS`, `RESOLVED`, `CANCELED` |
| `RESOLVED` / `CANCELED` | Somente fluxo específico de reabertura pelo Gestor |

A passagem de `OPEN` para `IN_PROGRESS` ocorre pelo fluxo de atribuição, e não por uma edição comum de status.

Outras regras importantes:

- Somente o Gestor pode cancelar;
- O Atendente pode resolver, mas não cancelar nem reabrir estados finais;
- Alterações em chamados `RESOLVED` ou `CANCELED` exigem a operação específica de reabertura;
- Atribuição em chamado encerrado é bloqueada até a reabertura;
- Um chamado em `IN_PROGRESS` precisa ter responsável;
- Não é permitido alterar status e responsável na mesma operação;
- O novo responsável deve ser elegível no grupo correspondente.

Essas regras foram mantidas no servidor para que uma chamada direta às ações não possa contornar a governança da Interface.

### 4.4 Reabertura de chamados

A reabertura de chamados `RESOLVED` ou `CANCELED` é uma operação exclusiva do Gestor. O Core verifica o responsável persistido e sua elegibilidade para o grupo atual:

- Se o responsável continua ativo e elegível, o chamado retorna para `IN_PROGRESS` e mantém o responsável;
- Se o responsável não atende aos critérios, o chamado retorna para `OPEN` e o vínculo de responsável é removido.

A regra não cria o estado `WAITING_AGENT`/`ESPERANDO_ATENDENTE`. A reabertura gera evento de histórico com a descrição prevista (`Chamado reaberto`, observando-se que uma implementação auditada apresentou a variante com ponto final) e limpa `ResolvedOn` conforme a regra definida. A limpeza de `ResolvedOn` não foi diretamente comprovada por leitura de valor persistido nos testes de runtime, pois esse atributo não estava exposto na interface de homologação.

### 4.5 Edição e histórico

`SaveTicketEdit` valida a versão, as permissões, a elegibilidade do responsável e a transição de status antes de persistir. A operação não aceita mudança de status e responsável simultaneamente; o contrato inclui `RequestedAssignedToId` para que o Core identifique e rejeite essa combinação.

A auditoria identificou que o fluxo atual gera histórico quando há evento de status/responsável e registra alterações de campos nesse caminho. Edições apenas de campos como título, descrição ou classificação, sem evento de status ou responsável, podem seguir pelo caminho `SetSuccessNoHistory`. Essa foi uma decisão de implementação observada, não uma comprovação de que todo campo editado gera evento independente.

### 4.6 Controle de versão e concorrência

`AssignTicket` recebe `ExpectedVersion` e rejeita versão ausente ou divergente antes da persistência. `SaveTicketEdit` também compara a versão apresentada com a versão persistida. As atualizações incrementam `Ticket.Version`.

Na homologação, duas abas trabalhando com uma versão antiga demonstraram que a segunda tentativa foi rejeitada após a primeira atualização, preservando a edição mais recente. Entretanto, a semântica de lock de `GetTicketForUpdate`, a atualização condicional no banco e a concorrência simultânea real não foram comprovadas integralmente. A proteção por versão está implementada; a garantia completa contra toda condição de corrida permanece uma limitação técnica não demonstrada em runtime.

### 4.7 Dashboard e consultas

O Dashboard reúne filtros por período, status, prioridade, categoria e grupo, indicadores e gráfico de distribuição de status. A consulta autorizada considera o perfil do usuário e os filtros aplicados.

Na homologação, os indicadores totalizaram 39 chamados: 20 abertos, 10 em andamento, 3 aguardando solicitante, 4 resolvidos e 2 cancelados. Os filtros traduzidos de status e prioridade foram corrigidos no módulo Interface, preservando os IDs usados no filtro. A publicação da correção foi confirmada no Service Center como versão 91 do `HelpFlow_Interface`, publicada em 27/12/2026 às 21:24 (horário local).

---

## 5. Como IA ou automação foi incorporada

### 5.1 Decisão adotada

O HelpFlow não possui integração de IA generativa ou modelo de aprendizado de máquina identificada nas dependências e ações auditadas. O recurso “AI-Assisted Development” observado no Service Studio é uma funcionalidade da ferramenta de desenvolvimento, não uma funcionalidade de IA embarcada no produto.

A solução incorporou **automação de regras de negócio**, alternativa prevista no enunciado acadêmico, em vez de apresentar como IA algo que não foi implementado.

### 5.2 Automação implementada

A automação principal é o cálculo de prioridade no servidor por meio de `CalculateTicketPriority`, usando os dados de impacto e urgência do chamado. O resultado é atribuído durante o fluxo de criação e integra a classificação operacional do registro.

Também fazem parte da automação do processo:

- Validação centralizada das transições de status;
- Verificação automática de elegibilidade do responsável;
- Rejeição de atualizações com versão obsoleta;
- Criação de eventos de histórico nos fluxos previstos;
- Consolidação automática de indicadores e dados para o Dashboard.

Essas automações reduzem decisões manuais repetitivas e mantêm critérios consistentes entre diferentes telas e perfis.

### 5.3 Limite da solução e transparência acadêmica

A automação implementada atende à alternativa “IA ou automação” descrita no enunciado, mas não deve ser apresentada como inteligência artificial. Caso a avaliação exija especificamente IA, será necessário ampliar o produto com uma integração real — por exemplo, sugestão de categoria ou resumo de chamado — com validação humana, proteção de dados e registro da origem da recomendação. Essa ampliação não faz parte da implementação auditada e não é declarada como entregue.

---

## 6. Decisões sobre acessibilidade, dados e uso responsável

### 6.1 Acessibilidade: decisões e validações

A acessibilidade foi tratada como parte do desenvolvimento e da homologação, não apenas como configuração visual. Foram revisados rótulos de campos, nomes acessíveis, foco, navegação por teclado, estrutura de títulos, landmarks, responsividade e conteúdo do Dashboard.

Entre as decisões e correções realizadas:

- Associação de Labels nativos aos controles em telas com formulários;
- Manutenção de controles de seleção nativos (`select`) para preservar comportamento conhecido de teclado;
- Uso de foco visível e revisão do comportamento global de foco do tema;
- Revisão de nomes acessíveis e remoção de `aria-label` redundantes em wrappers;
- Inclusão de estrutura principal (`role="main"`) e presença de skip link no layout;
- Apresentação de dados textuais junto ao gráfico, para que os indicadores não dependam exclusivamente da visualização;
- Tradução dos filtros de status e prioridade do Dashboard sem alterar os identificadores enviados ao Core.

A homologação final da Interface verificou, entre outras telas, Dashboard, TicketList, TicketForm, TicketEdit e SupportGroupManagement. Foram aprovados os aspectos observados de foco e labels, com ressalvas de cobertura: nem todas as telas tiveram percurso completo de teclado, não foi utilizado leitor de tela real e o zoom ampliado e a visualização mobile completa não foram integralmente verificados.

### 6.2 Limitações de acessibilidade que permanecem

A aplicação não é declarada integralmente conforme a WCAG. Permaneceram limitações conhecidas:

- `lang="en-US"` no documento, apesar do conteúdo principal em português; a configuração depende do ambiente/locale;
- Textos auxiliares gerados pelo Highcharts/OutSystemsCharts ainda aparecem em inglês;
- A validação inline do `TicketForm` não foi resolvida após tentativas anteriores e não foi reaberta sem uma solução técnica nova;
- O destino do skip link existe estruturalmente, mas sua ativação real não foi integralmente comprovada;
- O estado visual anterior ao carregamento dos filtros não foi capturado;
- Navegação por teclado do filtro Prioridade e testes em todos os perfis não foram concluídos.

A homologação do Dashboard aprovou os filtros traduzidos em runtime: opções amigáveis, valores numéricos enviados no payload, contagens coerentes, opção vazia restaurando os 39 registros e navegação por teclado do filtro Status. O estado pré-fetch e a navegação por teclado do filtro Prioridade ficaram como ressalvas/não verificados.

### 6.3 Proteção e uso dos dados

As principais decisões de proteção de dados foram:

1. **Identidade do solicitante derivada no servidor:** a criação não aceita um `RequesterId` arbitrário enviado pelo cliente.
2. **Escopo de leitura por perfil no Core:** solicitantes consultam seus próprios chamados; atendentes consultam o escopo dos grupos associados; gestores possuem escopo ampliado conforme as regras implementadas.
3. **Validação no servidor:** perfil, elegibilidade, estado e versão são verificados no Core antes das operações de escrita.
4. **Exposição controlada de ações:** ações auxiliares de persistência e histórico não são públicas.
5. **Rastreabilidade:** histórico registra eventos relevantes e mudanças previstas, com identificação do executor e dados anteriores/novos quando aplicável.
6. **Separação de logging:** a Foundation registra eventos técnicos sem transformar o mecanismo de log em regra de negócio.

A auditoria confirmou estruturalmente a aplicação de escopo por perfil em `GetAuthorizedTickets`, mas não executou testes exaustivos de acesso direto para todas as ações e consultas. Portanto, a decisão de segurança está documentada, sem afirmar que todos os caminhos possíveis foram submetidos a teste de penetração.

### 6.4 Integridade e uso responsável

O controle de versão reduz o risco de sobrescrita silenciosa de alterações concorrentes. A regra de não alterar status e responsável na mesma operação evita combinações ambíguas de mudanças. A elegibilidade do atendente é verificada em relação ao grupo, e a reabertura remove um responsável que não atende mais aos critérios definidos.

Os testes de homologação foram planejados para não reutilizar registros protegidos nem registros de homologação anteriores. Nas rodadas documentadas, os chamados de teste foram identificados e preservados, e a etapa final de acessibilidade e a correção dos filtros não exigiram alterações em dados de negócio.

A aplicação também evita automatizar decisões de governança que devem permanecer sob responsabilidade dos perfis autorizados: por exemplo, cancelamento e reabertura são restritos ao Gestor. A automação calcula e valida; não substitui a responsabilidade humana pelas ações de gestão.

---

## 7. Homologação e evidências do desenvolvimento

A validação combinou leitura estática do Service Studio, inspeção do Service Center e testes funcionais em runtime. Os resultados abaixo resumem as evidências documentadas, sem transformar pontos não verificados em aprovações.

### 7.1 Cenários funcionais

Foram homologados fluxos de atendimento e resolução, cancelamento e reabertura, atribuição e versionamento, edição e histórico. Em uma segunda rodada:

| Cenário | Resultado documentado |
|---|---|
| Alterar status e responsável na mesma operação | Aprovado: operação rejeitada com mensagem explícita; estado e histórico preservados |
| Reabrir chamado com responsável inelegível | Aprovado com ressalvas: retornou a `OPEN`, removeu o responsável e registrou o evento |
| Atualização com versão divergente | Aprovado com ressalvas: a versão obsoleta foi rejeitada e a edição mais recente preservada |
| Verificação de `ResolvedOn` | Não verificável pela interface de homologação |
| Idempotência direta de `AssignTicket` | Não executada em runtime; fluxo analisado estaticamente |
| Concorrência simultânea e rollback provocado | Não executados |

Não foi identificado defeito funcional confirmado nos cenários efetivamente executados. Isso não equivale a afirmar que todos os cenários possíveis foram testados.

### 7.2 Publicação e estado final da Interface

A correção dos filtros traduzidos do Dashboard foi salva e publicada exclusivamente no `HelpFlow_Interface`. O TrueChange apresentou 0 erros e 0 avisos. A homologação runtime confirmou os textos, IDs e resultados dos filtros.

A auditoria no Service Center confirmou:

- Ambiente Personal `personal-mrjfaac9`, Platform Server 11.42.1;
- `HelpFlow_Interface` em estado OK;
- Versão 91, publicada e verificada;
- Upload em 28/12/2026 às 00:24:35 UTC, equivalente a 27/12/2026 às 21:24:35 no horário local UTC−3;
- Publicação registrada às 21:24:43 UTC, equivalente a 21:24:43 local;
- Responsável: OSMAR JUNIOR;
- Nenhuma nova publicação de Core ou Foundation nessa operação.

O ciclo de correção dos filtros foi encerrado com publicação confirmada. A versão 90, publicada anteriormente às 18:35 locais, foi distinguida da versão 91.

### 7.3 Limites gerais da auditoria

As auditorias técnicas foram realizadas em etapas e por escopo. Algumas propriedades do modelo de dados, consumidores de logging, caminhos alternativos de persistência, semântica de lock e rollback real, testes de segurança por acesso direto e acessibilidade com leitor de tela não foram comprovados integralmente.

Também foram identificados pontos de manutenção, como expressão de transição aninhada, CSS com seletores duplicados, paginação em memória e busca textual com `LIKE` contendo curingas. Esses pontos foram registrados como riscos ou oportunidades de melhoria, não como falhas funcionais comprovadas no volume acadêmico testado.

---

## 8. Síntese das decisões e aprendizados

As decisões de desenvolvimento do HelpFlow priorizaram:

- Modelar o chamado como centro do processo, relacionado a solicitante, responsável, grupo, classificação e histórico;
- Manter regras de autorização, elegibilidade, transição e persistência no Core;
- Limitar a Foundation a serviços técnicos compartilhados;
- Separar o estado do chamado da operação de atribuição;
- Exigir versão esperada para evitar gravações baseadas em dados obsoletos;
- Preservar histórico para operações relevantes e explicitar os limites do histórico de campos;
- Aplicar automação determinística de prioridade e validações, sem alegar uso de IA não implementada;
- Validar acessibilidade em runtime e registrar limitações que não puderam ser resolvidas ou comprovadas;
- Preservar dados de homologação e restringir operações sensíveis a perfis autorizados.

O resultado é uma aplicação de gestão de chamados estruturada em módulos, com regras centralizadas, persistência, workflow, indicadores e automações operacionais. A principal contribuição do desenvolvimento foi transformar um processo de atendimento em um fluxo rastreável e governado, com decisões técnicas documentadas e limites de validação explicitados.

---

## 9. Referências e documentos de apoio

- **Enunciado do trabalho — `TRABALHO.pdf`:** orientações da disciplina para a aplicação Low-Code, arquitetura Interface/Core/Foundation, automação ou IA, Forge, visualização de dados, acessibilidade e entregáveis.
- **Auditoria Técnica Geral — Parte 1:** inventário dos módulos, arquitetura, ações, transações, modelo parcial, CSS e achados iniciais.
- **Auditoria Técnica Geral — Parte 2:** leitura aprofundada de `AssignTicket`, `ValidateStatusTransition` e escopo por perfil de `GetAuthorizedTickets`.
- **Auditoria Técnica Geral — Parte 3:** confirmação do fluxo de histórico, papéis por tela e estrutura do Dashboard.
- **Auditoria Técnica Geral — FINAL e itens complementares 2.9.x:** consolidação das regras, versionamento, histórico, elegibilidade, integridade transacional e limitações estáticas/runtime.
- **Relatórios de acessibilidade e homologação R1/R2:** evidências de navegação, labels, foco, perfis, fluxos funcionais e ressalvas de runtime.
- **Auditoria do Service Center — 27/12/2026:** confirmação da versão 91 publicada do `HelpFlow_Interface`.

### Fontes indicadas no enunciado

- OutSystems Documentation: https://success.outsystems.com/documentation/
- OutSystems Forge: https://www.outsystems.com/forge
- OutSystems UI: https://outsystemsui.outsystems.com
- OpenAI API Documentation: https://platform.openai.com/docs

---

**Nota de precisão:** este documento descreve decisões e evidências do HelpFlow conforme os relatórios de desenvolvimento e auditoria disponíveis até 27/12/2026. Onde uma propriedade, teste ou comportamento não foi comprovado, a limitação foi explicitada em vez de ser apresentada como funcionalidade concluída.
