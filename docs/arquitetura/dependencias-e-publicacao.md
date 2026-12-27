# Dependências e publicação — HelpFlow

## 1. Dependências — evidência histórica e verificação atual
| Módulo | Referencia |
|---|---|
| `HelpFlow_Interface` | Em 26/12/2026 (F4.7.8.29), lista `In use`: (System), `HelpFlow_Core`, OutSystemsCharts, OutSystemsMaps, OutSystemsUI, Users. **Não** referencia o Foundation. |
| `HelpFlow_Core` | Evidência histórica de 22/12/2026: (System), `HelpFlow_Foundation` (elemento consumido: `Foundation_LogEvent`, em 9 pontos). Não revalidado em 26/12/2026. |
| `HelpFlow_Foundation` | Evidência histórica de 22/12/2026: somente (System). Não revalidado em 26/12/2026. |

## 2. Ordem arquitetural
`HelpFlow_Interface → HelpFlow_Core → HelpFlow_Foundation`. Uma alteração propaga-se no sentido inverso das setas: o que muda no Foundation pode afetar o Core, e o que muda no Core pode afetar a Interface. Nunca criar dependência do Foundation para Core/Interface, nem do Core para a Interface.

## 3. Impacto potencial de mudanças
- **No Foundation:** alterar a assinatura de `Foundation_LogEvent` (nome, parâmetros, tipos, obrigatoriedade) afeta os 9 usos no Core. Mudanças compatíveis e incompatíveis estão na seção de compatibilidade do [contrato](../contratos/Contrato_Tecnico_Foundation_LogEvent.md).
- **No Core:** mudar a assinatura de uma Server Action pública, entidade ou structure usada pela Interface afeta as telas que a consomem.
- **Alterações internas** (sem mudar assinatura) podem não exigir mudança nos consumidores, mas podem exigir republicação ou recompilação para entrarem em vigor (ver evidência abaixo).

## 4. Procedimento geral de atualização e publicação
O procedimento **não é uma sequência obrigatória para qualquer alteração**: a necessidade de Refresh, recompilação ou publicação deve ser avaliada conforme o impacto concreto e as mensagens efetivas do Service Studio (TrueChange, Manage Dependencies, janela de publicação). Quando a alteração exigir propagação, a ordem é Foundation → Core → Interface:
1. Publicar o Foundation (quando ele foi alterado).
2. Atualizar as dependências no Core (Refresh ou Manage Dependencies), se o Studio indicar elementos modificados ou ausentes.
3. Publicar o Core.
4. Recompilar ou republicar os consumidores quando necessário, incluindo a Interface, conforme o impacto.

Cuidados: revisar as mensagens do Studio antes de cada passo; nunca aceitar Override ou "Replace all usages" sem analisar o impacto; não executar Apply Settings sem necessidade; não alterar módulos consumidores sem necessidade; manter checkpoints (export .oml) antes de mudanças relevantes.

## 5. Evidências observadas no projeto (não são regras gerais)
- **Foundation → Core (F.1.4.1 e F.1.6):** o Foundation foi publicado; o elemento `Foundation_LogEvent` passou a ficar disponível no Manage Dependencies do Core, onde foi explicitamente marcado para consumo. A versão consumida foi a publicada naquele momento.
- **Core → Interface (F4.6.3.6):** após uma correção apenas na lógica interna do Core (sem mudar assinatura), a Interface só passou a refletir o novo comportamento depois de ser **republicada sem alterações** (recompilada e reimplantada), mesmo com o Manage Dependencies sem elementos "modificados ou ausentes". Isso mostra que a necessidade de recompilar o consumidor pode existir sem aviso explícito; deve ser verificada em runtime.
- Esta documentação **não** executou nenhuma publicação, Refresh, Apply Settings, Override ou Merge.

## 6. Itens não confirmados
- Número da versão atual do Foundation publicado (a Etapa F.1.6 cita a versão 5 consumida em 18/12/2026; não reverificada em 22/12/2026).
- Política de versionamento e de ambientes além do ambiente de desenvolvimento pessoal usado no projeto: não documentada.


## 7. Verificação F4.7.8.29 — 26/12/2026

Auditoria exclusivamente de leitura no `HelpFlow_Interface` (Manage Dependencies aberto e fechado com Cancel):

- Módulos em uso: (System), HelpFlow_Core, OutSystemsCharts, OutSystemsMaps, OutSystemsUI e Users.
- `HelpFlow_Core`: filtro `Modified or missing` exibiu `No elements found`; `Refresh all` estava desabilitado. Classificação: **ATUALIZADA**.
- `HelpFlow_Foundation`: não aparece em `In use`; ausência de referência direta confirmada.
- Nenhuma incompatibilidade ativa foi identificada entre Interface e Core.
- O aviso `Potential Incompatible Consumer`, registrado no publish do Core às 18:39, é considerado **resolvido indiretamente / alinhamento atual indicado**, pois o Interface foi republicado posteriormente e a inspeção atual está limpa. Não existe registro explícito de resolução.
- `Core → Foundation` não foi inspecionado nesta etapa. A evidência disponível permanece a inspeção de 22/12/2026.
- OutSystemsUI, Charts, Maps e Users não foram detalhados individualmente.
- Não houve Refresh, Apply, Save, Publish, Override ou Merge. O Interface permaneceu `uploaded at 19:52`, sem asterisco.

**Parecer:** dependência Interface → Core aprovada e atualizada; arquitetura aprovada com ressalvas documentais sobre Core → Foundation e dependências de plataforma não reexaminadas.
