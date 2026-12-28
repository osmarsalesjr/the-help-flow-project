# HelpFlow — Gestão de Chamados Internos

Aplicação web desenvolvida em **OutSystems 11 (Reactive Web)** para centralizar a abertura, classificação, atribuição e acompanhamento de chamados internos. O projeto foi organizado em módulos com responsabilidades separadas, regras de negócio centralizadas no servidor e automações determinísticas para apoiar o fluxo de atendimento.

> **Demonstração:** [Inserir aqui o link público da aplicação]
>
> **Repositório:** [Inserir aqui o link deste repositório, se aplicável]

---

## 1. Problema

Solicitações internas frequentemente ficam dispersas entre planilhas, mensagens e controles paralelos. Isso dificulta identificar o responsável por cada demanda, acompanhar seu andamento, priorizar o atendimento e obter uma visão consolidada da operação.

O HelpFlow trata o chamado como o registro central do processo. Cada chamado reúne solicitante, grupo de suporte, atendente responsável, classificação, prioridade, status e histórico, permitindo acompanhar o ciclo de atendimento em um único ambiente.

## 2. Público e perfis de acesso

A aplicação considera três perfis funcionais:

- **Solicitante:** registra chamados e acompanha solicitações de sua autoria.
- **Atendente:** consulta e atua nos chamados dentro do escopo de seus grupos de suporte, respeitando as permissões de cada operação.
- **Gestor:** possui escopo ampliado e administra grupos e associações de atendentes. Também pode executar operações de governança, como cancelar e reabrir chamados encerrados.

As permissões e o escopo de consulta são verificados no Core, no servidor. A interface não é utilizada como único mecanismo de controle de acesso.

## 3. Funcionalidades

- **Abertura de chamados:** registro de título, descrição, categoria, impacto e urgência.
- **Classificação automática:** cálculo da prioridade no servidor com base nos dados de impacto e urgência.
- **Consulta e acompanhamento:** listagem e visualização dos chamados conforme o perfil e as permissões.
- **Atribuição e reatribuição:** seleção de atendentes elegíveis para o grupo de suporte do chamado.
- **Edição controlada:** atualização de informações do chamado com validações de permissão, estado e versão.
- **Gestão de status:** aplicação das transições permitidas para cada perfil e estado.
- **Reabertura:** fluxo específico para o Gestor, com verificação da elegibilidade do responsável atual.
- **Histórico:** registro dos eventos relevantes e das alterações previstas pelo fluxo.
- **Gestão de grupos:** administração de grupos de suporte e associações de atendentes pelo Gestor.
- **Dashboard:** indicadores, filtros por período/status/prioridade/categoria/grupo e gráfico de distribuição por status.

### Regras importantes do fluxo

- O solicitante é identificado no servidor durante a criação; a operação não confia em um identificador de solicitante enviado livremente pelo cliente.
- A prioridade é calculada pelo Core, e não definida arbitrariamente pela interface.
- Um chamado `OPEN` passa para `IN_PROGRESS` pelo fluxo de atribuição.
- O Atendente pode resolver chamados, mas não cancelar nem reabrir estados finais.
- O Gestor pode cancelar e reabrir chamados encerrados, conforme as regras de elegibilidade.
- Status e responsável não podem ser alterados simultaneamente na mesma operação.
- As operações de atribuição e edição utilizam controle de versão para rejeitar atualizações baseadas em uma versão obsoleta.
- A repetição de uma atribuição ao mesmo responsável só é idempotente quando o chamado já está `IN_PROGRESS`; nesse caso, não deve gerar nova persistência nem novo histórico.

## 4. Arquitetura

A solução foi dividida em três módulos, seguindo a direção de dependência **Interface → Core → Foundation**. A Interface não referencia diretamente a Foundation.

### 4.1 Visão geral da arquitetura

**Responsabilidades:**

- **HelpFlow_Interface:** camada Reactive Web responsável pelas telas, navegação, apresentação dos dados e interação com os usuários.
- **HelpFlow_Core:** camada de domínio, persistência e regras de negócio. Centraliza validações, autorização, workflows e consultas de negócio.
- **HelpFlow_Foundation:** recurso técnico compartilhado. Contém `Foundation_LogEvent`, utilizado para registrar eventos técnicos por meio do mecanismo de log da plataforma.

**Espaço reservado para imagem — diagrama geral da arquitetura:**

<!-- Substitua o caminho abaixo pelo arquivo de imagem do diagrama geral. -->
![Diagrama geral da arquitetura HelpFlow](docs/images/arquitetura-geral.png)

### 4.2 HelpFlow_Interface

Módulo **Reactive Web** que contém a aplicação e seus elementos de interface.

Telas identificadas no projeto:

- `Dashboard`
- `TicketList`
- `TicketDetails`
- `TicketForm`
- `TicketEdit`
- `SupportGroupManagement`

A Interface coleta entradas, apresenta resultados e consome as ações disponibilizadas pelo Core. As validações de interface melhoram a experiência, mas não substituem as verificações de negócio e segurança executadas no servidor.

**Espaço reservado para imagem — módulo Interface / telas da aplicação:**

<!-- Substitua o caminho abaixo pelo print ou diagrama do módulo Interface. -->
![HelpFlow Interface — telas e componentes](docs/images/arquitetura-interface.png)

### 4.3 HelpFlow_Core

Módulo responsável pelo domínio, pelas entidades, pela persistência e pelas regras de negócio. Entre as ações identificadas estão:

- `CreateTicketRecord` e `CalculateTicketPriority`
- `AssignTicket` e `SaveTicketEdit`
- `ValidateStatusTransition` e `EvaluateAssigneeEligibility`
- `GetAssignableUsers`
- `GetAuthorizedTickets`, `GetAuthorizedTicket` e `GetAuthorizedTicketHistory`
- `GetDashboardSummary` e `GetDashboardFilterOptions`
- `ManageUserProfile` e `ManageUserSupportGroup`
- `CreateTicketHistoryRecord` e `RecordTicketFieldChanges`

O Core aplica verificações de perfil, escopo, elegibilidade, transição de status e versão antes das operações de negócio. Ações auxiliares de persistência e histórico permanecem internas quando não devem ser chamadas diretamente pela Interface.

**Espaço reservado para imagem — módulo Core / regras e ações:**

<!-- Substitua o caminho abaixo pelo print ou diagrama do módulo Core. -->
![HelpFlow Core — entidades e ações de negócio](docs/images/arquitetura-core.png)

### 4.4 HelpFlow_Foundation

Módulo de responsabilidade técnica compartilhada, sem regras específicas do domínio de chamados. Contém a Server Action `Foundation_LogEvent`, que recebe informações como módulo e ação de origem, severidade, mensagem e contexto, e utiliza `Log_Message` da plataforma.

A falha de logging é tratada para não interromper a operação de negócio.

**Espaço reservado para imagem — módulo Foundation / logging:**

<!-- Substitua o caminho abaixo pelo print ou diagrama do módulo Foundation. -->
![HelpFlow Foundation — serviço técnico de logging](docs/images/arquitetura-foundation.png)

## 5. Modelagem de dados

A entidade central é `Ticket`, relacionada aos usuários, grupos de suporte, classificações e registros de histórico.

Principais entidades identificadas:

- `Ticket`
- `Category`
- `SupportGroup`
- `UserSupportGroup`
- `TicketHistory`
- `TicketHistoryChange`
- `TicketComment`
- Entidades estáticas: `TicketImpact`, `TicketPriority`, `TicketStatus` e `TicketUrgency`

A entidade `Ticket` reúne, entre outros, os atributos `Title`, `Description`, `RequesterId`, `AssignedToId`, `SupportGroupId`, `CategoryId`, `ImpactId`, `UrgencyId`, `PriorityId`, `StatusId`, datas do ciclo de vida e `Version`.

`TicketHistory` registra eventos do ciclo de vida. `TicketHistoryChange` complementa o histórico com informações de alterações de campos, como nome do campo, valor anterior e novo valor.

> **Nota:** `TicketComment` existe no modelo, mas seu uso funcional não foi confirmado nas telas e ações auditadas. Não é apresentado aqui como funcionalidade entregue.

**Espaço reservado para imagem — diagrama do modelo de dados:**

<!-- Substitua o caminho abaixo pelo diagrama de entidades e relacionamentos. -->
![Modelo de dados do HelpFlow](docs/images/modelo-dados.png)

## 6. Automação

O HelpFlow utiliza **automação de regras de negócio**, e não IA generativa ou aprendizado de máquina. Não foi identificada integração de IA embarcada no produto.

A automação principal é o cálculo de prioridade no servidor por meio de `CalculateTicketPriority`, a partir dos dados de impacto e urgência. Também são automatizados:

- Validação das transições de status;
- Verificação da elegibilidade do responsável em relação ao grupo;
- Rejeição de atualizações com versão obsoleta;
- Registro de eventos de histórico nos fluxos previstos;
- Consolidação dos indicadores e dados utilizados pelo Dashboard.

Essas rotinas reduzem decisões manuais repetitivas e mantêm critérios consistentes entre telas e perfis. As decisões de governança — como cancelamento e reabertura — continuam restritas aos perfis autorizados.

## 7. Tecnologias e componentes

- **OutSystems 11:** plataforma Low-Code utilizada no desenvolvimento.
- **OutSystems Reactive Web:** tecnologia da aplicação de interface.
- **OutSystems UI:** componentes e padrões de interface utilizados na aplicação.
- **OutSystemsCharts:** componente utilizado na visualização da distribuição dos chamados.
- **OutSystems Platform Server:** ambiente de execução e serviços da plataforma.
- **OutSystems Service Studio:** ambiente de desenvolvimento.
- **OutSystems Forge:** ecossistema de componentes; OutSystems UI e OutSystemsCharts são dependências identificadas no projeto.

**Ambiente registrado na consolidação técnica:**

- Platform Server: `11.42.1`
- Service Studio: `11.55.102`
- Ambiente: Personal Environment

## 8. Prints e evidências da aplicação

Adicione nesta seção capturas de tela da aplicação publicada. Recomenda-se incluir imagens das principais jornadas, sem expor dados pessoais, credenciais ou informações de chamados que devam permanecer restritas.

### Dashboard

<!-- Adicione o print em docs/images/dashboard.png. -->
![Dashboard do HelpFlow](docs/images/dashboard.png)

### Listagem de chamados

<!-- Adicione o print em docs/images/lista-chamados.png. -->
![Listagem de chamados](docs/images/lista-chamados.png)

### Detalhes do chamado

<!-- Adicione o print em docs/images/detalhes-chamado.png. -->
![Detalhes de um chamado](docs/images/detalhes-chamado.png)

### Abertura ou edição de chamado

<!-- Adicione o print em docs/images/formulario-chamado.png. -->
![Formulário de chamado](docs/images/formulario-chamado.png)

### Gestão de grupos

<!-- Adicione o print em docs/images/grupos-suporte.png. -->
![Gestão de grupos de suporte](docs/images/grupos-suporte.png)

> Os caminhos acima são espaços reservados. Inclua os arquivos correspondentes no repositório para que as imagens sejam exibidas no GitHub.

## 9. Como acessar e testar

### Acesso à aplicação

1. Abra o endereço publicado: **[Inserir link público da aplicação]**.
2. Entre com uma conta de teste disponibilizada para a avaliação.
3. Utilize uma conta correspondente ao perfil que deseja validar: Solicitante, Atendente ou Gestor.

> **Credenciais:** não inclua senhas ou credenciais reais neste README. Disponibilize contas de demonstração por um canal apropriado, se necessário.

### Roteiro sugerido de testes

Os passos abaixo são um roteiro de demonstração. Execute operações de escrita somente com contas e registros preparados para teste.

1. **Solicitante — abertura:** acesse o formulário, preencha título, descrição, categoria, impacto e urgência e registre um chamado de teste.
2. **Solicitante — acompanhamento:** consulte a listagem e os detalhes de um chamado de sua autoria.
3. **Gestor — atribuição:** localize o chamado de teste e atribua-o a um atendente elegível do grupo correspondente.
4. **Atendente — atendimento:** acesse o chamado dentro do escopo do grupo e execute uma ação permitida, como atualizar o atendimento ou resolver o chamado, conforme o cenário de teste.
5. **Gestor — governança:** demonstre, em um registro de teste dedicado, o cancelamento ou a reabertura de um chamado, respeitando as regras de perfil e estado.
6. **Histórico:** consulte os eventos gerados pelas operações executadas.
7. **Dashboard:** aplique filtros de período, status, prioridade, categoria e grupo; confira os indicadores e a distribuição por status.
8. **Gestão de grupos:** com perfil Gestor, consulte a administração de grupos e associações de atendentes.

### Cuidados durante a avaliação

- Utilize registros de demonstração previamente definidos e autorizados.
- Não altere chamados reais ou registros reservados para outras homologações.
- Não compartilhe credenciais no repositório.
- A disponibilidade de cada ação depende do perfil, do estado do chamado e da elegibilidade do usuário.
- A publicação confirmada na consolidação técnica é a versão **91 do `HelpFlow_Interface`**, em 27/12/2026. Core e Foundation não foram republicados nessa operação.

## 10. Acessibilidade e uso responsável

Foram realizadas revisões de labels, nomes acessíveis, foco visível, navegação por teclado, estrutura de títulos e filtros. A homologação confirmou melhorias em runtime, incluindo foco visível e opções traduzidas dos filtros do Dashboard.

A aplicação não é declarada integralmente conforme a WCAG. Permaneceram ressalvas, como o idioma `en-US` no documento, textos auxiliares do gráfico em inglês, cobertura incompleta de navegação por teclado em algumas telas e ausência de teste com leitor de tela real.

No tratamento de dados, o projeto adota identificação do solicitante no servidor, escopo de consulta por perfil, validações no Core, controle de versão e histórico das operações previstas. A automação apoia tarefas determinísticas, mas não substitui a responsabilidade dos perfis autorizados nas decisões de gestão.

## 11. Estado e limitações conhecidas

- A versão 91 do `HelpFlow_Interface` foi publicada e confirmada no Service Center.
- Os filtros de status e prioridade do Dashboard foram homologados em runtime, preservando os identificadores utilizados pelo Core.
- Os cenários funcionais executados foram aprovados ou aprovados com ressalvas; não foi identificado defeito funcional confirmado nesses cenários.
- A idempotência direta de `AssignTicket`, concorrência simultânea real e rollback provocado não foram executados em runtime.
- A persistência/limpeza de `ResolvedOn` na reabertura não foi diretamente comprovada pela interface de homologação.
- Alguns caminhos alternativos de consulta, persistência e logging não foram exaustivamente verificados.

Essas limitações são registradas para diferenciar funcionalidades implementadas, cenários homologados e comportamentos ainda não comprovados.

## 12. Organização sugerida dos arquivos de imagem

Para manter os caminhos deste README organizados, crie a pasta `docs/images/` no repositório e adicione os arquivos abaixo:

```text
docs/
└── images/
    ├── arquitetura-geral.png
    ├── arquitetura-interface.png
    ├── arquitetura-core.png
    ├── arquitetura-foundation.png
    ├── modelo-dados.png
    ├── dashboard.png
    ├── lista-chamados.png
    ├── detalhes-chamado.png
    ├── formulario-chamado.png
    └── grupos-suporte.png
```

## 13. Documentação complementar

O projeto possui um documento de **Análise e Discussões** que registra o problema, as decisões de arquitetura, a modelagem, as regras de negócio, a automação e as evidências de homologação. Consulte esse material para conhecer o detalhamento técnico e as ressalvas das auditorias.

---

**Projeto acadêmico:** HelpFlow  
**Plataforma:** OutSystems 11  
**Tipo:** Aplicação web Low-Code para gestão de chamados internos
