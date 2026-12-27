# Visão geral da arquitetura — HelpFlow

Este documento consolida a arquitetura observada do HelpFlow e seu estado conhecido em **26/12/2026**, distinguindo evidências recentes de inspeções históricas. O que foi apenas planejado ou recomendado está identificado como tal em [`decisoes.md`](decisoes.md).

## 1. Objetivo e contexto
O HelpFlow é um sistema de **gerenciamento de chamados** (help desk), desenvolvido como trabalho da disciplina Desenvolvimento de Aplicações Web Low Code. Os módulos têm as descrições cadastradas na plataforma: Interface — "Interface web do sistema HelpFlow"; Core — "Regras de negócio e gerenciamento de chamados"; Foundation — "Recursos técnicos compartilhados do HelpFlow".

Perfis (papéis) do negócio: **Gestor**, **Atendente** e **Solicitante**.

## 2. Plataforma
OutSystems 11, aplicação **Reactive Web**, desenvolvida no Service Studio 11.55.x. Cada módulo é uma aplicação própria no ambiente de desenvolvimento. Banco de dados: SQL Server (informação de sessões anteriores do projeto).

## 3. Módulos e relacionamento
```
HelpFlow_Interface  →  HelpFlow_Core  →  HelpFlow_Foundation
```
Dependências só para baixo. Não há dependência circular nem invertida. A Interface **não** referencia diretamente o Foundation.

| Módulo | Tipo | Responsabilidade |
|---|---|---|
| `HelpFlow_Interface` | Reactive Web App | Interface, páginas, componentes visuais, navegação e apresentação. |
| `HelpFlow_Core` | Service Module | Entidades, estruturas de domínio, regras de negócio, autorização e serviços. |
| `HelpFlow_Foundation` | Service Module | Recursos técnicos genéricos e transversais, independentes do domínio. |

## 4. Componentes principais (inspeção de 22/12/2026)
### 4.1 HelpFlow_Interface
- **Telas:** Dashboard, SupportGroupManagement, TicketDetails, TicketEdit, TicketList e TicketForm. `TicketTest` foi renomeada para `TicketForm` durante a evolução do projeto. **Comuns:** Menu, Login, InvalidPermissions, UserInfo e layouts LayoutBlank, LayoutSideMenu e LayoutTopMenu. A lista é um inventário histórico complementado pelos relatórios F4.7; não representa nova enumeração integral de todas as telas em 26/12.
- **Lógica local:** Client Actions nas telas (filtros, paginação, ordenação, montagem do gráfico do Dashboard); Server Actions locais apenas de autenticação (`DoLogin`, `DoLogout`). Sem regras de negócio locais.
- **Dados:** sem entidades nem structures próprias. Usa as structures do Core (AuthorizedTicketData, DashboardCategoryOption, DashboardCountItem, DashboardFilter, DashboardPriorityOption, DashboardStatusOption, DashboardSupportGroupOption, TicketHistoryItem, TicketListItem, UserSummary) e lê entidades do Core diretamente por aggregates em várias telas.
- **Serviços do Core consumidos:** o inventário evoluiu. A auditoria F4.7 registra consumo de `AssignTicket`, `GetAllowedStatusTargets`, `GetAssignableUsers`, `GetAuthorizedTicket`, `GetAuthorizedTicketHistory`, `GetAuthorizedTickets`, `GetDashboardFilterOptions`, `GetDashboardSummary`, `ManageUserSupportGroup` e `SaveTicketEdit`, além de entidades e estruturas do Core. O conjunto exato de referências foi inspecionado no Manage Dependencies em 26/12/2026; não foi feita comparação individual de cada chamada nesta etapa.
- **Referências:** (System), HelpFlow_Core, OutSystemsCharts, OutSystemsMaps, OutSystemsUI.

### 4.2 HelpFlow_Core
- **Entidades:** o inventário de 22/12 listava 10 entidades. Durante F4.7 foi adicionada `TicketHistoryChange` para registrar alterações estruturadas associadas ao histórico. O modelo atual conhecido inclui essa entidade adicional; a contagem integral não foi recontada em 26/12.
- **Structures (11):** as listadas acima, mais DashboardAuthorizedGroup.
- **Server Actions:** o inventário de 14 ações de 22/12 foi ampliado durante F4.7. Entre as ações registradas nos relatórios mais recentes estão `AssignTicket`, `GetAllowedStatusTargets`, `GetAssignableUsers`, `GetAuthorizedTicketHistory`, `GetAuthorizedTickets`, `GetDashboardFilterOptions`, `GetDashboardSummary`, `ManageUserSupportGroup` e `SaveTicketEdit`, além de ações internas de suporte. A lista completa e a contagem atual não foram recontadas na auditoria de 26/12; não usar a contagem histórica de 14 como inventário atual.
- **Service Action e exceções** (registradas na Etapa 1.1, não reverificadas em 22/12): `CreateTicketRecord` e cinco exceções de negócio.
- **Papéis:** Gestor, Atendente, Solicitante.
- **Dashboard:** `GetDashboardSummary` aplica acesso por perfil (Gestor geral, Atendente por grupos de suporte autorizados, Solicitante pelos próprios chamados), valida e aplica o período (máximo de 365 dias; datas locais UTC−3 convertidas para faixa UTC) e consolida os indicadores.
- **Referências:** (System) e HelpFlow_Foundation. Consome `Foundation_LogEvent` em nove pontos.

### 4.3 HelpFlow_Foundation
- **Não está vazio.** Possui a Server Action pública **`Foundation_LogEvent`**, consumida pelo `HelpFlow_Core` (9 usos). Detalhes em [`../contratos/Contrato_Tecnico_Foundation_LogEvent.md`](../contratos/Contrato_Tecnico_Foundation_LogEvent.md).
- Sem entidades, structures, recursos nem papéis próprios; depende somente de (System); não referencia Core nem Interface.

## 5. Estado atual conhecido (26/12/2026)
- Publicações conhecidas em 26/12: `HelpFlow_Interface` publicado às 19:52, sem asterisco; `HelpFlow_Core` com último upload registrado às 18:39; `HelpFlow_Foundation` com último upload registrado às 17:33. Os números atuais das versões não foram confirmados. O histórico completo de publicações do Service Center não foi consultado. Uma publicação do Interface às 19:35 é mencionada na cronologia, mas sua identificação exata como publicação de D2 não foi documentalmente confirmada.
- O Dashboard foi homologado funcionalmente nos perfis Gestor, Atendente e Solicitante (F4.6.3.7). A responsividade (Desktop, Tablet 768 px e Phone 390 px) foi verificada por emulação de largura via iframe, não pelo modo de dispositivo do DevTools nem em aparelho real (F4.6.3.8, concluída com ressalvas).
- **Segurança e homologação F4.7.8:** D2 (carregamento de responsáveis após inicialização e troca de grupo) foi aprovado em runtime nas sessões Chrome/Gestor e Brave/Atendente, dentro das limitações descritas no relatório F4.7.8.25. O login e o redirecionamento pós-login foram confirmados pelo usuário após publicação da correção; a auditoria F4.7.8.28 conferiu estaticamente o fluxo atual. A segurança por grupo inativo foi aprovada na F4.7.8.11. Histórico e segurança geral permanecem aprovados com ressalvas, pois nem todos os cenários foram reexecutados integralmente.
- **Dependências (F4.7.8.29):** Manage Dependencies do Interface mostrou `HelpFlow_Core` sem elementos modificados ou ausentes (`No elements found`) e `Refresh all` desabilitado. Foundation não aparece como referência direta do Interface. Não foi identificada incompatibilidade ativa Interface/Core. Core → Foundation não foi revalidado nessa etapa; a evidência permanece histórica (22/12).
- **Integridade e incidente de auditoria:** o chamado de teste #30 foi preservado com seis eventos na última verificação registrada (F4.7.8.25). Na auditoria F4.7.8.28, títulos de chamados protegidos #27–#29 apareceram incidentalmente na listagem; nenhum desses chamados foi aberto ou alterado. Não repetir consultas que exponham esses títulos.
- **Não verificado ou pendente:** confirmação das versões em execução pelo Service Center; histórico completo de publicações; revalidação atual de Core → Foundation; execução integral de todos os cenários de histórico e segurança.

## 6. Limitações desta documentação
Descreve o que foi inspecionado em 22/12/2026; elementos não abertos (por exemplo, corpo de UpdateTicketRecord e GetAuthorizedTickets, Processes, conteúdo das Static Entities) não foram detalhados. Fontes: ver [`../historico/indice-das-etapas.md`](../historico/indice-das-etapas.md).


## 7. Encerramento da F4.7.8

A F4.7.8 foi encerrada em 26/12/2026 **com ressalvas documentadas**. A verificação final F4.7.8.29 confirmou que a dependência Interface → Core está atualizada, sem elementos modificados ou ausentes e sem incompatibilidade ativa identificada. A ausência de referência direta Interface → Foundation também foi confirmada.

As ressalvas restantes são de evidência, não defeitos comprovados: Core → Foundation não foi reaberto na auditoria final; dependências de plataforma não foram detalhadas; o aviso histórico do Core foi considerado resolvido indiretamente, sem mensagem explícita; e o histórico completo de publicações não foi consultado.

Não há, com base nas evidências disponíveis, justificativa para Refresh Dependencies, Apply Settings ou nova publicação. O estado publicado deve ser preservado até surgir uma necessidade concreta de alteração.
