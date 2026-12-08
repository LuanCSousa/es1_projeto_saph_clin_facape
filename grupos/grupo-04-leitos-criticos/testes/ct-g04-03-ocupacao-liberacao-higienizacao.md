# CT-G04-03 — Ocupação na porta, liberação pós-alta e ciclo de higienização

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G04-03 |
| **Requisito rastreado** | RF-G04-01, RF-G04-07, RF-G04-10, RF-G04-12 |
| **Caso de uso** | UC-G04-01, UC-G04-05, UC-G04-08 |
| **Tipo** | funcional |
| **Prioridade** | alta |

## Objetivo

Garantir que um leito reservado passa corretamente pelo aceite do paciente na porta (`RESERVADO → OCUPADO`), pela liberação pós-alta (`OCUPADO → EM_HIGIENIZACAO`) sem retornar à disponibilidade antes da limpeza (`RN-06`), e só volta a `VAGO` após o registro de `Higienizacao` aprovada pela `EquipeReceptora`.

## Pré-condições

- Leito `SV-01` (`Sala Vermelha`) em estado `RESERVADO` com `ReservaLeito` `RES-2026-001` (`estado = ATIVA`, `chamado_id = CH-2026-001`).
- `AlertaTransferencia` correspondente em estado `CIENTE` no painel do setor.
- Usuário autenticado `EQ-01` com perfil `EquipeReceptora`.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `reserva_id` | `RES-2026-001` |
| `leito_id` | `SV-01` |
| `responsavel_id` | `EQ-01` (`EquipeReceptora`) |
| `resultado_higienizacao` | `APROVADA` |

## Passos

1. Confirmar a chegada do paciente na porta (`UC-G04-05`) para `RES-2026-001` com `responsavel_id = EQ-01`.
2. Verificar os estados atualizados de `Leito`, `ReservaLeito` e `AlertaTransferencia`.
3. Registrar a saída do paciente (`UC-G04-08`) liberando o leito `SV-01` para higienização.
4. Executar consulta de disponibilidade da `Sala Vermelha` (`UC-G04-01`) enquanto `SV-01` está `EM_HIGIENIZACAO`.
5. Registrar a conclusão da `Higienizacao` com `resultado = APROVADA` por `EQ-01`.
6. Consultar novamente a disponibilidade da `Sala Vermelha` e verificar os eventos C5 gerados para o G6.

## Resultado esperado

- Após o passo 1: `SV-01` transita `RESERVADO → OCUPADO`, `RES-2026-001` muda para `CONCLUIDA` com `encerrada_em` e `responsavel_id = EQ-01`, o alerta passa para `ENCERRADO` e é enfileirado o evento `LEITO_OCUPADO` (`resultado = SUCESSO`).
- Após o passo 3: `SV-01` transita `OCUPADO → EM_HIGIENIZACAO`, é criado registro `Higienizacao` com `resultado = EM_ANDAMENTO` e `iniciada_em` preenchido, e é enfileirado o evento `LEITO_EM_HIGIENIZACAO`.
- No passo 4: `SV-01` aparece com estado explícito `EM_HIGIENIZACAO` e **não** é ofertado como vago (`estaDisponivel() == false`, conforme `RN-06`).
- Após o passo 5: `Higienizacao` recebe `concluida_em` e `resultado = APROVADA`, `SV-01` transita `EM_HIGIENIZACAO → VAGO`, volta a aparecer como disponível na consulta e é enfileirado o evento `LEITO_LIBERADO`.

## Resultado obtido

`Passou` — verificado sobre a modelagem de M2/M3: transições presentes em [`diagramas/estados-leito.puml`](../diagramas/estados-leito.puml), sequência validada nos Fluxos 1 e 2 de [`diagramas/seq-ciclo-ocupacao-bloqueio.puml`](../diagramas/seq-ciclo-ocupacao-bloqueio.puml) (`DS-G04-03`), atributos e restrições em [`dicionario-de-dados.md`](../dicionario-de-dados.md) (`Leito`, `ReservaLeito`, `Higienizacao`) e telas de aceite/higienização nos wireframes `WF-G04-02` e `WF-G04-03`.

## Critério de aceite

Passou se e somente se cada transição de estado respeitar a máquina de estados, o leito permanecer indisponível durante `EM_HIGIENIZACAO`, o retorno a `VAGO` ocorrer apenas após `Higienizacao` aprovada e os 3 eventos C5 (`LEITO_OCUPADO`, `LEITO_EM_HIGIENIZACAO`, `LEITO_LIBERADO`) forem enfileirados para o G6.

## Observações

Valida `RN-06`, `ADR-G04-03` (atribuição da higienização à `EquipeReceptora`) e alimenta os indicadores do G6 *Ocupação de Sala Vermelha* e *Tempo porta-leito*.
