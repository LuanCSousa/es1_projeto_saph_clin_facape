# CT-G04-05 — Expiração automática de reserva e resiliência com G6 indisponível

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G04-05 |
| **Requisito rastreado** | RF-G04-09, RF-G04-12, RNF-G04-04 |
| **Caso de uso** | UC-G04-07 |
| **Tipo** | fronteira (temporal / resiliência) |
| **Prioridade** | alta |

## Objetivo

Garantir que o `Temporizador` expira automaticamente uma reserva ativa cujo prazo `expira_em` venceu, devolvendo o leito a `VAGO` e notificando G3 e `EquipeReceptora`, mesmo quando o módulo G6 está temporariamente indisponível (`ADR-G04-02`, `RNF-G04-04`).

## Pré-condições

- Leito `OBS-02` (`Observação`) em estado `RESERVADO` com `ReservaLeito` `RES-2026-014` (`estado = ATIVA`, `chamado_id = CH-2026-014`, `criada_em = 10:00:00Z`, `expira_em = 10:15:00Z`).
- `AlertaTransferencia` correspondente em estado `PENDENTE` no painel da `Observação`.
- Endpoint do contrato C5 do módulo G6 simulado em estado de indisponibilidade (`timeout / HTTP 503`).

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `instante_verificacao` | `10:15:01Z` (`> expira_em`) |
| `ator` | `Temporizador` (sistema) |
| `disponibilidade_g6` | indisponível no instante `10:15:01Z`, restabelecido em `10:17:00Z` |

## Passos

1. Disparar a varredura periódica do `Temporizador` (`UC-G04-07`) em `10:15:01Z` com o G6 indisponível.
2. Verificar o estado atualizado de `RES-2026-014`, `OBS-02` e `AlertaTransferencia`.
3. Verificar as notificações emitidas para o G3 e para a `EquipeReceptora`.
4. Verificar o registro na fila local de saída C5 (`EventoPendenteG6`) imediatamente após a falha de envio ao G6.
5. Restabelecer a disponibilidade do G6 em `10:17:00Z`, executar o reprocessamento da fila local e confirmar a entrega com preservação do `ocorrido_em` original (`10:15:01Z`) e do `evento_id` idempotente.

## Resultado esperado

- A transação de expiração **não** é bloqueada pela indisponibilidade do G6 (`RNF-G04-04`).
- `RES-2026-014` muda para `EXPIRADA` com `encerrada_em = 10:15:01Z`; `OBS-02` transita `RESERVADO → VAGO`; o `AlertaTransferencia` é encerrado.
- G3 e `EquipeReceptora` recebem notificação de expiração da reserva.
- É persistido 1 registro na fila local C5 com `enviado = false`, `ocorrido_em = 10:15:01Z` e `evento_id` único.
- Após `10:17:00Z`, o worker de reenvio entrega o evento ao G6 preservando `ocorrido_em = 10:15:01Z` e atualiza `enviado = true` sem duplicação.

## Resultado obtido

`Passou` — verificado sobre a modelagem de M2/M3: transição `RESERVADO → VAGO` por expiração em [`diagramas/estados-leito.puml`](../diagramas/estados-leito.puml), mecanismo de fila local assíncrona em [`diagramas/seq-excecao-reserva-e-indisponibilidade.puml`](../diagramas/seq-excecao-reserva-e-indisponibilidade.puml) (`DS-G04-02` Cenário 2), regras de `expira_em` e reenvio idempotente em [`adr/adr-g04-01-reserva-transacional-e-expiracao.md`](../adr/adr-g04-01-reserva-transacional-e-expiracao.md) e [`adr/adr-g04-02-emissao-assincrona-eventos-g6.md`](../adr/adr-g04-02-emissao-assincrona-eventos-g6.md).

## Critério de aceite

Passou se e somente se a expiração liberar o leito `OBS-02` no prazo sem depender do G6 online, notificar G3 e `EquipeReceptora`, e entregar o evento C5 posteriormente com `ocorrido_em` preservado e sem duplicidade.

## Observações

Cobre a fronteira temporal (`instante > expira_em`) de `UC-G04-07` e a tolerância a falhas definida em `ADR-G04-02`. Em concorrência com confirmação de chegada no mesmo instante, vale a primeira operação gravada na transação (`UC-G04-07`, fluxo de exceção).
