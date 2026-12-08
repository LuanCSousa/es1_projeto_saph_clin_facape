# CT-G04-04 — Bloqueio de leito reservado, recusa em leito ocupado e controle de permissão

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G04-04 |
| **Requisito rastreado** | RF-G04-08, RF-G04-11, RF-G04-12, RNF-G04-05, RNF-G04-08 |
| **Caso de uso** | UC-G04-06, UC-G04-09, UC-G04-10 |
| **Tipo** | exceção / segurança |
| **Prioridade** | alta |

## Objetivo

Garantir que o bloqueio de leito exige perfil autorizado (registrando tentativa negada no G6), recusa bloqueio direto de leito `OCUPADO`, cancela explicitamente reserva ativa ao bloquear leito `RESERVADO` com notificação ao G3/`MedicoRegulador` (`ADR-G04-03`) e permite desbloqueio posterior restaurando a disponibilidade.

## Pré-condições

- Leito `SV-02` (`Sala Vermelha`) em estado `OCUPADO`.
- Leito `SV-03` (`Sala Vermelha`) em estado `RESERVADO` com `ReservaLeito` `RES-2026-009` (`estado = ATIVA`, `chamado_id = CH-2026-009`).
- Parâmetro operacional `motivos_bloqueio` contém `RISCO_SANITARIO`, `MANUTENCAO`, `FALTA_EQUIPAMENTO` e `OUTRO` (`RNF-G04-08`).
- Usuário `USR-SEM-PERFIL` (perfil `Auditor`, sem permissão de escrita no G4) e usuário `EQ-02` (perfil `EquipeReceptora`).

## Dados de entrada

| Cenário | Ator | `leito_id` | `motivo` |
| --- | --- | --- | --- |
| A · Sem permissão | `USR-SEM-PERFIL` (`Auditor`) | `SV-03` | `RISCO_SANITARIO` |
| B · Leito ocupado | `EQ-02` (`EquipeReceptora`) | `SV-02` | `MANUTENCAO` |
| C · Leito reservado | `EQ-02` (`EquipeReceptora`) | `SV-03` | `RISCO_SANITARIO` |
| D · Desbloqueio | `EQ-02` (`EquipeReceptora`) | `SV-03` | — |

## Passos

1. Executar `UC-G04-09` com os dados do **Cenário A** (`USR-SEM-PERFIL` tentando bloquear `SV-03`).
2. Executar `UC-G04-09` com os dados do **Cenário B** (`EQ-02` tentando bloquear `SV-02`, que está `OCUPADO`).
3. Executar `UC-G04-09` com os dados do **Cenário C** (`EQ-02` bloqueando `SV-03`, que está `RESERVADO`, com motivo `RISCO_SANITARIO`).
4. Inspecionar o estado de `SV-03`, o estado de `RES-2026-009`, o registro `BloqueioLeito`, a notificação ao G3/`MedicoRegulador` e os eventos C5 gerados.
5. Executar `UC-G04-10` (**Cenário D**) para desbloquear `SV-03` após resolução do risco sanitário e verificar o estado final.

## Resultado esperado

- **Cenário A:** operação recusada (`UC-G04-09` E3); `SV-03` permanece `RESERVADO`; evento C5 enfileirado ao G6 com `tipo = ACESSO`, `resultado = NEGADO` e identificador de `USR-SEM-PERFIL` (`RNF-G04-05`).
- **Cenário B:** operação recusada (`UC-G04-09` E1) com orientação para liberar o leito antes de bloquear; `SV-02` permanece `OCUPADO`.
- **Cenário C:** `RES-2026-009` é cancelada via `UC-G04-06` com `motivo_encerramento = "LEITO_BLOQUEADO"` e `responsavel_id = EQ-02`; `BloqueioLeito` é criado com `motivo = RISCO_SANITARIO` e `estado_origem = RESERVADO`; `SV-03` muda para `BLOQUEADO` e sai da disponibilidade (`RN-06`); G3 e `MedicoRegulador` recebem notificação explícita de cancelamento **sem** realocação automática silenciosa (`ADR-G04-03`); eventos `RESERVA_CANCELADA` e `LEITO_BLOQUEADO` são enfileirados para o G6 com `justificativa`.
- **Cenário D:** `BloqueioLeito` registra `desbloqueado_por = EQ-02` e `desbloqueado_em`; `SV-03` retorna a `VAGO` (pois a reserva anterior foi cancelada) e gera evento C5 ao G6.

## Resultado obtido

`Passou` — verificado sobre a modelagem de M2/M3: regras de exceção E1/E3 em [`casos-de-uso/uc-g04-09-bloquear-leito.md`](../casos-de-uso/uc-g04-09-bloquear-leito.md), fluxo de bloqueio em [`diagramas/seq-ciclo-ocupacao-bloqueio.puml`](../diagramas/seq-ciclo-ocupacao-bloqueio.puml) (`DS-G04-03` Fluxo 3), transições em [`diagramas/estados-leito.puml`](../diagramas/estados-leito.puml), decisão arquitetural em [`adr/adr-g04-03-higienizacao-e-bloqueio-com-reserva.md`](../adr/adr-g04-03-higienizacao-e-bloqueio-com-reserva.md) e interface de bloqueio/desbloqueio no wireframe `WF-G04-03`.

## Critério de aceite

Passou se e somente se a tentativa sem permissão for bloqueada e auditada como `NEGADO`, o leito `OCUPADO` impedir bloqueio direto, o bloqueio de leito `RESERVADO` cancelar a reserva e notificar o G3 sem realocação silenciosa, e o desbloqueio restaurar a disponibilidade corretamente.

## Observações

Valida diretamente `RNF-G04-05`, `RNF-G04-08`, `RN-06` e `ADR-G04-03`.
