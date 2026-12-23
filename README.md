# the-help-flow-project
Repositório de artefatos gerados do trabalho da disciplina Desenvolvimento de Aplicações Web Low Code do curso Inteligência Artificial e Automação Digital.

## HelpFlow
O **HelpFlow** é um sistema de gerenciamento de chamados (help desk) desenvolvido em **OutSystems 11** (aplicação Reactive Web), com três perfis de uso: Gestor, Atendente e Solicitante. Este repositório reúne a documentação técnica da solução; no estado atual deste repositório documental, o código dos módulos vive no ambiente OutSystems e **não** está aqui. Isso descreve a situação presente e não impede a inclusão futura de artefatos exportados.

## Módulos
```
HelpFlow_Interface  →  HelpFlow_Core  →  HelpFlow_Foundation
```
| Módulo | Papel resumido |
|---|---|
| `HelpFlow_Interface` | Interface, páginas, navegação e apresentação. |
| `HelpFlow_Core` | Entidades, regras de negócio, autorização e serviços. |
| `HelpFlow_Foundation` | Recursos técnicos transversais; hoje contém a ação de logging `Foundation_LogEvent`. |

## Documentação (`docs/`)
- Arquitetura: [`visao-geral`](docs/arquitetura/visao-geral.md) · [`decisoes`](docs/arquitetura/decisoes.md) · [`dependencias-e-publicacao`](docs/arquitetura/dependencias-e-publicacao.md)
- Contratos: [`Contrato_Tecnico_Foundation_LogEvent`](docs/contratos/Contrato_Tecnico_Foundation_LogEvent.md)
- Histórico de desenvolvimento: [`indice-das-etapas`](docs/historico/indice-das-etapas.md), índice dos relatórios de cada etapa (os relatórios originais não estão neste repositório).

Antes de alterar qualquer módulo, leia as decisões e o procedimento de dependências e publicação.
