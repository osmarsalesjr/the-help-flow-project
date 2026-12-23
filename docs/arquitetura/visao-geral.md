# Visão geral da arquitetura — HelpFlow

Este documento descreve a arquitetura **efetivamente observada** do HelpFlow em 22/12/2026 (auditoria F4.6.4). O que foi apenas planejado ou recomendado está identificado como tal em [`decisoes.md`](decisoes.md).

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
- **Telas:** Dashboard, SupportGroupManagement, TicketDetails, TicketEdit, TicketList e TicketTest (esta última com nome de tela de teste; seu papel atual não foi verificado). **Comuns:** Menu, Login, InvalidPermissions, UserInfo, layouts LayoutBlank, LayoutSideMenu e LayoutTopMenu.
- **Lógica local:** Client Actions nas telas (filtros, paginação, ordenação, montagem do gráfico do Dashboard); Server Actions locais apenas de autenticação (`DoLogin`, `DoLogout`). Sem regras de negócio locais.
- **Dados:** sem entidades nem structures próprias. Usa as structures do Core (AuthorizedTicketData, DashboardCategoryOption, DashboardCountItem, DashboardFilter, DashboardPriorityOption, DashboardStatusOption, DashboardSupportGroupOption, TicketHistoryItem, TicketListItem, UserSummary) e lê entidades do Core diretamente por aggregates em várias telas.
- **Serviços do Core consumidos:** GetAuthorizedTicket, GetAuthorizedTicketHistory, GetAuthorizedTickets, GetDashboardFilterOptions, GetDashboardSummary, ManageUserSupportGroup e SaveTicketEdit.
- **Referências:** (System), HelpFlow_Core, OutSystemsCharts, OutSystemsMaps, OutSystemsUI.

### 4.2 HelpFlow_Core
- **Entidades (10):** Category, SupportGroup, Ticket, TicketComment, TicketHistory, TicketImpact, TicketPriority, TicketStatus, TicketUrgency, UserSupportGroup.
- **Structures (11):** as listadas acima, mais DashboardAuthorizedGroup.
- **Server Actions (14):** CalculateTicketPriority, CanReadTicket, CreateTicketHistoryRecord, GetAuthorizedTicket, GetAuthorizedTicketHistory, GetAuthorizedTickets, GetDashboardFilterOptions, GetDashboardSummary, ManageUserProfile, ManageUserSupportGroup, ResolveDashboardAccess, SaveTicketEdit, UpdateTicketRecord e UpdateTicketStatus (esta sem uso; aviso conhecido do TrueChange). Públicas e privadas conforme o caso (por exemplo, CalculateTicketPriority, CanReadTicket, CreateTicketHistoryRecord e ResolveDashboardAccess são privadas).
- **Service Action e exceções** (registradas na Etapa 1.1, não reverificadas em 22/12): `CreateTicketRecord` e cinco exceções de negócio.
- **Papéis:** Gestor, Atendente, Solicitante.
- **Dashboard:** `GetDashboardSummary` aplica acesso por perfil (Gestor geral, Atendente por grupos de suporte autorizados, Solicitante pelos próprios chamados), valida e aplica o período (máximo de 365 dias; datas locais UTC−3 convertidas para faixa UTC) e consolida os indicadores.
- **Referências:** (System) e HelpFlow_Foundation. Consome `Foundation_LogEvent` em nove pontos.

### 4.3 HelpFlow_Foundation
- **Não está vazio.** Possui a Server Action pública **`Foundation_LogEvent`**, consumida pelo `HelpFlow_Core` (9 usos). Detalhes em [`../contratos/Contrato_Tecnico_Foundation_LogEvent.md`](../contratos/Contrato_Tecnico_Foundation_LogEvent.md).
- Sem entidades, structures, recursos nem papéis próprios; depende somente de (System); não referencia Core nem Interface.

## 5. Estado atual conhecido (22/12/2026)
- Core: versão 47 publicada. Interface: versão 59 (recompilada e reimplantada contra o Core v47). Foundation: publicado em 18/12/2026 (número da versão publicada atual não reverificado).
- O Dashboard foi homologado funcionalmente nos perfis Gestor, Atendente e Solicitante (F4.6.3.7). A responsividade (Desktop, Tablet 768 px e Phone 390 px) foi verificada por emulação de largura via iframe, não pelo modo de dispositivo do DevTools nem em aparelho real (F4.6.3.8, concluída com ressalvas).
- **Não verificado ou pendente:** confirmação das versões em execução pelo Service Center; cenário de acesso negado (`Allowed = False`); datas de criação individuais dos chamados de teste 1 a 8.

## 6. Limitações desta documentação
Descreve o que foi inspecionado em 22/12/2026; elementos não abertos (por exemplo, corpo de UpdateTicketRecord e GetAuthorizedTickets, Processes, conteúdo das Static Entities) não foram detalhados. Fontes: ver [`../historico/indice-das-etapas.md`](../historico/indice-das-etapas.md).
