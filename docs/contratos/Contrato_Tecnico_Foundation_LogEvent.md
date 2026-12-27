# Contrato Técnico — Foundation_LogEvent

| Item | Valor |
|---|---|
| Módulo | `HelpFlow_Foundation` (Service Module) |
| Visibilidade e tipo | Server Action **pública** (`Public = Yes`), **não** é Function (`Is Function = No`) |
| Elemento | Server Action pública `Foundation_LogEvent` |
| Estado observado | Enviada ao servidor em 18/12/2026 20:24; contrato inspecionado em 22/12/2026, Service Studio 11.55.102. Não houve nova inspeção do fluxo do Foundation na F4.7.8 (26/12/2026). |
| Consumidores | `HelpFlow_Core` (9 pontos de uso; ver seção 8) |
| Fonte de verdade | Auditoria F4.6.4.1 (leitura do fluxo real no Service Studio), complementada pelos relatórios F.1.3, F.1.4.1 e F.1.6 do histórico. Não foi executada a ação para validar o comportamento em tempo de execução; a F4.7.8 não alterou nem revalidou este contrato. |
| Base do documento | Exclusivamente o fluxo real e os consumidores observados. Itens de convenção e de recomendação estão separados e **não fazem parte do contrato implementado**. |

Legenda: **[Impl.]** comportamento implementado · **[Conv.]** convenção observada nos consumidores · **[Rec.]** recomendação futura, fora do contrato.

## 1. Finalidade
**[Impl.]** Registrar um evento técnico no log do módulo chamador, com mensagem formatada, sem interromper o fluxo do chamador em caso de entrada inválida ou falha. A ação não contém nenhuma regra do domínio HelpFlow e depende somente de `(System)`.

## 2. Assinatura
**Entradas** (todas do tipo Text, sem valor padrão, sem descrição cadastrada):

| Nome | Obrigatório (propriedade) | Finalidade |
|---|---|---|
| `SourceModule` | Sim | Módulo de origem do evento; vira o `ModuleName` do log. |
| `SourceAction` | Sim | Action de origem; compõe a mensagem formatada. |
| `Severity` | Sim | Severidade do evento; compõe a mensagem e é validada. |
| `Message` | Sim | Texto principal do evento. |
| `Context` | Não | Informação complementar opcional. |

**Saída:** `Logged` (Boolean, sem valor padrão).

**Variável local:** `FormattedMessage` (Text).

Observação **[Impl.]**: "Obrigatório" é a propriedade de design-time da plataforma; o fluxo valida em tempo de execução o conteúdo conforme a seção 3.

## 3. Validações executadas (nó `IsInputValid`)
**[Impl.]** Condição lida no editor de expressões (validada como Boolean):

```
Trim(SourceModule) <> ""
and Trim(SourceAction) <> ""
and (ToUpper(Trim(Severity)) = "INFO"
  or ToUpper(Trim(Severity)) = "WARN"
  or ToUpper(Trim(Severity)) = "ERROR")
and Trim(Message) <> ""
and Length(Trim(Message)) <= 500
and Length(Trim(Context)) <= 300
```

Regras derivadas:
1. `SourceModule`, `SourceAction` e `Message` não podem ser vazios após `Trim` (nulos e só espaços são rejeitados).
2. `Severity` é validada explicitamente: aceita **INFO, WARN e ERROR**, após `Trim`, sem diferenciar maiúsculas de minúsculas (`info`, ` Warn ` são aceitos). **Qualquer outro valor é rejeitado** (por exemplo `WARNING`, `DEBUG`, `FATAL`, `CRITICAL`).
3. `Message` aceita até 500 caracteres após `Trim`; acima disso a entrada é rejeitada (não há truncamento).
4. `Context` é opcional; vazio é aceito; aceita até 300 caracteres após `Trim`; acima disso é rejeitado.
5. Não há limite de tamanho para `SourceModule`, `SourceAction`, nem validação de que `SourceModule` seja o nome de um módulo existente.

## 4. Formato da mensagem (nó `BuildMessage`)
**[Impl.]**
```
FormattedMessage =
  "[" + ToUpper(Trim(Severity)) + "] "
  + Trim(SourceAction) + " | " + Trim(Message)
  + If(Trim(Context) = "", "", " | " + Trim(Context))
```
Exemplos:
- `Severity="info"`, `SourceAction="GetDashboardSummary"`, `Message="Consulta do Dashboard concluida."`, `Context="AccessMode=1; Total=10"` → `[INFO] GetDashboardSummary | Consulta do Dashboard concluida. | AccessMode=1; Total=10`
- Sem `Context` → `[ERROR] GetDashboardFilterOptions | Falha ao carregar opcoes de filtro do dashboard.`

`SourceModule` **não** faz parte do texto da mensagem; é enviado separadamente (seção 5). A severidade normalizada em maiúsculas faz parte do texto da mensagem, mas **não** é enviada como tipo/nível do log (ver seção 9, limitações).

## 5. Uso da ação de sistema `LogMessage`
**[Impl.]** Nó `LogMessage` (Run Server Action, ação de sistema `LogMessage`) com apenas dois parâmetros preenchidos:
- `Message` = `FormattedMessage`
- `ModuleName` = `Trim(SourceModule)`

Nenhum outro parâmetro da ação de sistema é preenchido pelo fluxo. Após a chamada, o fluxo atribui `Logged = True`.

## 6. Comportamento de sucesso e de falha
| Situação | Resultado | Efeito |
|---|---|---|
| Entrada válida | `Logged = True` | Mensagem formatada enviada ao `LogMessage` com o `ModuleName` informado. |
| Entrada inválida (qualquer regra da seção 3) | `Logged = False` | Nada é registrado; **nenhuma exceção é lançada**; nenhuma mensagem de erro é devolvida. |
| Exceção durante a execução | `Logged = False` | Handler `AllExceptions` (All Exceptions; **Abort Transaction = No**; **Log Error = Yes**): atribui `Logged = False` e finaliza; **a exceção não é propagada** ao chamador e a transação do chamador não é abortada pelo handler. |

Significado de `Logged` **[Impl.]**: `True` = a chamada a `LogMessage` foi executada e concluída sem exceção; `False` = a entrada foi rejeitada ou houve exceção. O retorno não distingue entre as duas causas de `False`.

## 7. Regras de preenchimento
**[Impl.]** (obrigatórias para o log ser gravado): obedecer à seção 3.

**[Conv.]** (observadas nos nove consumidores; não são impostas pela ação):
- `SourceModule` = nome do módulo chamador, como literal (`"HelpFlow_Core"`).
- `SourceAction` = nome da Server Action chamadora, como literal.
- `Severity` = `"INFO"` para eventos normais e negações de acesso; `"ERROR"` para falhas inesperadas. `WARN` é aceito pela ação, mas **não é usado por nenhum consumidor**.
- `Message` = frase curta em português, sem acentos, com ponto final, exceto `LogAssociationCreated` e `LogAssociationStateChanged`, em inglês e sem ponto final.
- `Context` = pares `Chave=valor` separados por `"; "`; usado para `AccessMode`, `Total`, `UserId`, `SupportGroupId` ou o `ErrorMessage` do chamador; omitido (vazio) no handler de exceção de `GetDashboardFilterOptions`.
- O retorno `Logged` é ignorado pelos nove consumidores (ver seção 8).

## 8. Consumidores (Find Usages: 9 ocorrências, todas em `HelpFlow_Core`)
Todos usam `SourceModule = "HelpFlow_Core"`. Nenhum consumidor existe fora do Core (a Interface não referencia o Foundation).

| # | Nó | Action de origem (`SourceAction`) | Severity | Message | Context | `Logged` usado? |
|---|---|---|---|---|---|---|
| 1 | `Foundation_LogEvent` (dentro do handler `AllExceptions`) | GetDashboardFilterOptions | ERROR | "Falha ao carregar opcoes de filtro do dashboard." | (vazio) | Não |
| 2 | `LogDenied` | GetDashboardFilterOptions | INFO | "Acesso ao dashboard negado ao carregar opcoes de filtro." | `"AccessMode=" + IntegerToText(ResolveDashboardAccess.AccessMode)` | Não |
| 3 | `LogDone` | GetDashboardFilterOptions | INFO | "Opcoes de filtro do dashboard carregadas." | `"AccessMode=" + IntegerToText(AccessMode)` | Não |
| 4 | `LogDenied` | GetDashboardSummary | INFO | "Consulta do Dashboard negada por autorizacao ou validacao." | `ErrorMessage` | Não |
| 5 | `LogDeniedFilter` | GetDashboardSummary | INFO | "Consulta do Dashboard negada por autorizacao ou validacao." | `ErrorMessage` | Não |
| 6 | `LogFailure` (no handler `AllExceptions`) | GetDashboardSummary | ERROR | "Falha inesperada ao consolidar o Dashboard." | "Excecao capturada; detalhes omitidos." | Não |
| 7 | `LogDone` | GetDashboardSummary | INFO | "Consulta do Dashboard concluida." | `"AccessMode=" + IntegerToText(ResolveDashboardAccess.AccessMode) + "; Total=" + IntegerToText(LongIntegerToInteger(LTotal))` | Não |
| 8 | `LogAssociationCreated` | ManageUserSupportGroup | INFO | "Support group association created" | `"UserId=" + IntegerToText(TargetUserId) + "; SupportGroupId=" + IntegerToText(SupportGroupId)` (texto completo registrado no relatório F.1.6; na auditoria F4.6.4.1 só o início foi lido na tela) | Não |
| 9 | `LogAssociationStateChanged` | ManageUserSupportGroup | INFO | `If(Operation = "Associate", "Support group association reactivated", "Support group association deactivated")` | `"UserId=" + IntegerToText(TargetUserId) + "; SupportGroupId=" + IntegerToText(SupportGroupId)` | Não |

Verificações:
- **Os nove pontos foram confirmados** como existentes, sem consumidores externos identificados (a Interface não referencia o Foundation); todos chamam a ação pública atual com os cinco parâmetros da assinatura (nenhum parâmetro faltante ou extra; o compilador confirma o módulo válido).
- **`Logged` ignorado:** Find Usages no parâmetro de saída `Logged` retornou "No usages found".
- A leitura foi feita só na tela; nenhum consumidor foi alterado.

**Divergências entre os usos (observadas):**
1. Idioma e pontuação de `Message`: consumidores 1–7 em português sem acentos e com ponto final; 8–9 em inglês sem ponto final.
2. `Context` varia de forma: texto livre, pares `chave=valor`, ou o `ErrorMessage` do chamador (4 e 5); o consumidor 1 não envia `Context`.
3. Os consumidores 4 e 5 usam a mesma `Message` e o mesmo `Context`, em nós diferentes (`LogDenied`, `LogDeniedFilter`), sem distinção de texto entre as duas situações.
4. Nos consumidores 2 e 7, `AccessMode` vem de `ResolveDashboardAccess.AccessMode`; no 3, de uma variável `AccessMode`.
5. Os eventos de negação de acesso (2, 4, 5) usam `INFO`, não `WARN`.
6. O consumidor 1 mantém o nome padrão do nó (`Foundation_LogEvent`), diferente dos demais, que têm nomes descritivos.

## 9. Limitações conhecidas do contrato atual
1. **A severidade não vira nível do log:** só `Message` e `ModuleName` são enviados ao `LogMessage`; INFO/WARN/ERROR existe apenas como prefixo do texto.
2. **`Logged=False` é ambíguo:** não distingue entrada inválida de exceção, e não há código ou mensagem de erro.
3. **Falha silenciosa:** entrada inválida não gera aviso em lugar nenhum; o chamador só percebe se ler `Logged`, o que hoje ninguém faz.
4. **Rejeição de severidades não previstas:** `WARNING`, `DEBUG`, `FATAL` etc. são rejeitadas, e não convertidas.
5. **Sem truncamento:** `Message` > 500 ou `Context` > 300 caracteres descarta o evento inteiro. **Os limites são individuais** (cada campo, após `Trim`): a mensagem final formatada pode ultrapassar 500 caracteres, pois `SourceAction`, o prefixo `[SEVERITY]`, os separadores ` | ` e o `Context` (até 300) também compõem o texto.
6. **Sem validação do nome do módulo:** `SourceModule` aceita qualquer texto não vazio.
7. **Dados sensíveis:** a ação não filtra o conteúdo; a responsabilidade de não incluir dados pessoais em `Message`/`Context` é do chamador.
8. O fluxo registra via `LogMessage` da plataforma; o destino e a visualização (Service Center) **não foram verificados** nesta etapa.
9. Validação em tempo de execução só ocorre quando a ação é executada; nesta atividade a ação **não foi executada** e o comportamento descrito vem da leitura do fluxo.

## 10. Compatibilidade futura
Legenda desta seção: as listas de mudanças compatíveis e incompatíveis são **análise e recomendação [Rec.]**, não comportamento observado em execução; o único comportamento observado é o descrito no parágrafo "Observado em situações específicas".

Mudanças compatíveis para os nove consumidores atuais **[Rec.]**: adicionar parâmetros de entrada **opcionais** com valor padrão; adicionar parâmetros de saída novos; adicionar severidades aceitas (por exemplo, aceitar outro valor sem remover os atuais); ajustar o formato interno da mensagem sabendo que ele pode ser lido por pessoas e por buscas em log.

Mudanças que **quebram** consumidores ou alteram o resultado observado **[Rec.]**: renomear a ação ou qualquer parâmetro; mudar o tipo de um parâmetro; tornar obrigatório um parâmetro hoje opcional (`Context`); remover INFO ou ERROR da lista aceita; reduzir os limites de 500/300; alterar o significado de `Logged`; mudar o prefixo/formato da mensagem se houver monitoramento baseado nele.

**Sequência de dependências possível (não é exigência automática).** A cadeia de dependências é Foundation → Core → Interface, e uma mudança de produtor *pode* exigir, conforme o impacto concreto, publicar o Foundation, atualizar as dependências no Core (Refresh ou Manage Dependencies), publicar o Core e, eventualmente, recompilar ou republicar a Interface. Isso **não** se aplica automaticamente a toda alteração: a decisão deve ser guiada pelas mensagens e orientações efetivamente apresentadas pelo Service Studio (TrueChange, Manage Dependencies, janela de publicação) e pelo impacto real da mudança; ver [`dependencias-e-publicacao.md`](../arquitetura/dependencias-e-publicacao.md).

**Observado em situações específicas (não generalizar):** na integração do contrato (F.1.4.1 e F.1.6), após o Foundation ser publicado, o Core precisou marcar `Foundation_LogEvent` no Manage Dependencies para consumi-la; na F4.6.3.6, uma mudança interna no Core só passou a valer na Interface depois que esta foi republicada. São registros de casos concretos, não regra universal.

Consumidores em módulos novos devem consultar este contrato; o Foundation não deve passar a depender de Core ou Interface.

## 11. Recomendações futuras (fora do contrato; não implementadas)
- Registrar um valor padrão de convenção para `SourceModule`/`SourceAction` e para idioma de `Message`.
- Preencher as descrições dos parâmetros no módulo.
- Avaliar se `Logged=False` deve diferenciar causas, e se a severidade deve ser enviada ao nível do log.
- Padronizar as mensagens dos consumidores 8 e 9 com as demais, e diferenciar 4 e 5.

Nada disso foi implementado; cada item exigiria decisão e etapa própria.

## 11A. Divergência histórica: especificação planejada × implementação
A especificação da Etapa 1.2 previa **truncar** `Message` e `Context` nos limites e **registrar um aviso** quando a entrada fosse inválida. A implementação real, descrita neste contrato, **rejeita** a entrada fora das regras (sem truncar), não chama `LogMessage` e devolve `Logged = False`, **sem registrar aviso**. Este contrato descreve a implementação. A especificação permanece como registro histórico e não foi alterada.

## 12. Escopo e integridade da inspeção
A inspeção que originou este contrato foi somente de leitura: abertura do fluxo e dos nós, leitura de expressões nos editores (fechados sem alteração) e Find Usages (sem substituição). Nenhum elemento foi alterado, salvo ou publicado.

## 13. Situação documental em 26/12/2026

As etapas F4.7.8.28–29 não identificaram necessidade de alterar o contrato `Foundation_LogEvent`. A F4.7.8.29 inspecionou somente as dependências do `HelpFlow_Interface`; não abriu o `HelpFlow_Core` nem o `HelpFlow_Foundation`. Portanto:

- A existência da ação pública e os nove consumidores continuam documentados com base na inspeção de 22/12/2026.
- A relação Core → Foundation não foi revalidada em 26/12/2026.
- Não há evidência de mudança na assinatura ou no comportamento de `Foundation_LogEvent` durante a F4.7.8.
- Este contrato permanece a referência técnica disponível, mas seus detalhes não devem ser apresentados como uma nova auditoria realizada em 26/12.
