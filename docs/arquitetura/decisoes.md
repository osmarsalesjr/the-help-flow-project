# Decisões arquiteturais — HelpFlow

Legenda: **[Impl.]** decisão efetivamente implementada e observada · **[Dir.]** diretriz arquitetural adotada pelo projeto · **[Rec.]** recomendação para evolução futura, **não implementada**. As datas indicam quando a evidência foi observada; inspeções históricas não equivalem a novas verificações.

## 1. Decisões em vigor
| # | Decisão | Tipo | Evidência |
|---|---|---|---|
| D1 | Separação de responsabilidades em três módulos: Interface, Core e Foundation. | Impl. | Três aplicações/módulos distintos no ambiente (auditorias 1.1 e F4.6.4). |
| D2 | Direção arquitetural das dependências: `HelpFlow_Interface → HelpFlow_Core → HelpFlow_Foundation`. | Impl./Dir. | Interface → Core confirmada em 26/12/2026 (F4.7.8.29); Core → Foundation e Foundation → (System) foram observadas em 22/12/2026, sem nova inspeção do Core nesta etapa. |
| D3 | O Foundation não depende de Core nem de Interface. | Impl. | Foundation referenciava somente (System) na inspeção de 22/12/2026; não foi reaberto na F4.7.8.29. |
| D4 | Regras de negócio, autorização e persistência permanecem no Core. | Impl. | Entidades, papéis, CanReadTicket, ResolveDashboardAccess, GetDashboardSummary e demais ações de negócio estão no Core. |
| D5 | Componentes e lógica de interface permanecem na Interface. | Impl. | Telas, layouts, menu e Client Actions na Interface; sem regras de negócio locais. |
| D6 | A Interface acessa o Foundation somente por meio do Core (sem referência direta). | Impl. | Confirmado em 26/12/2026: Foundation não aparece entre os módulos em uso no Manage Dependencies do Interface (F4.7.8.29). |
| D7 | O Foundation contém apenas funcionalidades técnicas genéricas e reutilizáveis. | Dir. | Diretriz arquitetural documentada, com fonte no levantamento F4.6.4; não é uma funcionalidade implementada. Estado observado: hoje contém só `Foundation_LogEvent`, sem dependência de domínio. |
| D8 | O logging técnico é centralizado em `Foundation_LogEvent`, consumida pelo Core (9 pontos). | Impl. | Nove usos confirmados em Find Usages na auditoria de 22/12/2026; não recontados em 26/12. Ver [contrato](../contratos/Contrato_Tecnico_Foundation_LogEvent.md). |
| D9 | Falha do logging não interrompe o chamador (a ação não lança exceção para o chamador). | Impl. | Handler `AllExceptions` e ramo de entrada inválida devolvem `Logged = False`. |

## 2. Decisão de escopo do Foundation (F4.6.4)
**Manter o escopo atual do Foundation.** A auditoria F4.6.4 não encontrou elemento que justifique implementação imediata no Foundation. Consequências: **[Dir.]** não extrair funcionalidades do Core para o Foundation sem justificativa concreta de reutilização, e **[Dir.]** não criar componentes artificiais apenas para aumentar o conteúdo do Foundation. 

Nota sobre a classificação **[Dir.]**: representa uma orientação arquitetural documentada, com fonte no levantamento arquitetural F4.6.4, e não necessariamente uma funcionalidade implementada.

**Candidato de reutilização (não é decisão):** a auditoria F4.6.4 identificou, como único candidato e de baixa prioridade, um utilitário genérico de conversão de período local para UTC. A existência de um único consumidor foi **observada naquela auditoria**; não é uma nova validação feita ao consolidar esta documentação. **Não existe decisão de implementar esse utilitário agora**; só seria reavaliado se surgir um segundo consumidor.

## 3. Recomendações futuras (não implementadas)
Nenhuma destas faz parte do comportamento atual; cada uma exigiria decisão e etapa própria.
- **[Rec.]** Padronizar idioma, pontuação e uso de `Context` nas mensagens dos nove consumidores do logging.
- **[Rec.]** Avaliar se `Logged = False` deve distinguir entrada inválida de exceção, e se a severidade deve ser enviada como nível real do mecanismo de log.
- **[Rec.]** Preencher as descrições dos parâmetros de `Foundation_LogEvent`.
- **[Rec.]** Tratar lookups repetidos nas telas (categorias, impactos, urgências) como melhoria de organização entre Interface e Core, e não como candidato ao Foundation.

## 4. Divergências históricas registradas
Os documentos históricos não foram reescritos; o estado atual está nesta documentação.
1. **Foundation.** Documentos anteriores (por exemplo, a Auditoria Arquitetural da Etapa 1.1) indicavam o Foundation como vazio e sem consumidores. A auditoria F4.6.4 constatou a ação `Foundation_LogEvent`, usada nove vezes pelo Core. Estado atual é a fonte de verdade; os registros anteriores permanecem como histórico da evolução.
2. **Comportamento do logging.** A especificação da Etapa 1.2 previa truncamento de mensagens e registro de aviso em entradas inválidas. A implementação rejeita entradas fora das regras, devolve `Logged = False` e **não** registra aviso nem trunca. O contrato técnico descreve a implementação real.
3. **Recursos adicionais no Foundation.** Não há justificativa concreta, neste momento, para novos recursos; decisão de manter o escopo atual (seção 2).


## 5. Atualização de estado — 26/12/2026 (F4.7.8.28–29)

- **Interface → Core:** Manage Dependencies do `HelpFlow_Interface` mostrou `No elements found` no filtro `Modified or missing`; `Refresh all` estava desabilitado. Classificação: atualizada, sem incompatibilidade identificada (F4.7.8.29).
- **Interface → Foundation:** não existe referência direta; confirmado novamente pela lista `In use` do Interface.
- **Core → Foundation:** permanece documentada pela inspeção de 22/12/2026, mas não foi revalidada na F4.7.8.29. Não afirmar que a cadeia inteira foi novamente auditada em 26/12.
- **Aviso Potential Incompatible Consumer:** aviso histórico do publish do Core às 18:39. As republicações posteriores do Interface e o estado limpo do Manage Dependencies indicam alinhamento atual Interface/Core; não houve mensagem explícita de resolução. Nenhuma incompatibilidade ativa foi identificada.
- **Estado de encerramento:** F4.7.8 encerrada com ressalvas documentais. Não foi necessária atualização de dependências e nenhuma ação de atualização, salvamento ou publicação foi executada na F4.7.8.29.
