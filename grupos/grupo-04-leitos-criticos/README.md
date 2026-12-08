# G4 — Leitos Críticos e Reserva (M3 · Recursos críticos)

**Projeto:** SAPH-Clin · Engenharia de Software I · FACAPE 2026.2
**Integrantes:** Luan Carlos de Sousa, José Guilherme de Souza Costa Alencar, Kerlon de Moura Marinho
**Estado atual:** M3 v1.0 — entrega completa (E1–E7: escopo, requisitos, casos de uso, modelagem, ADRs, rastreabilidade, testes, protótipos e relatório técnico)

---

## E1 · Visão e Escopo do Módulo

### Problema que o módulo resolve
Hoje a equipe do hospital só descobre que há um paciente crítico a caminho quando ele chega. O leito não é separado a tempo, o que atrasa a abertura de leito crítico. O módulo G4 mantém o **estado confiável de cada leito crítico** (Sala Vermelha e Observação) e **reserva um leito para o chamado antes da chegada**, avisando a equipe receptora.

### Onde começa e onde termina
| | |
|---|---|
| **Começa** | quando o G3 envia o pedido de pré-admissão (`PreAdmissao`) com `chamado_id` e a prioridade clínica definida pelo G1 |
| **Termina** | quando o leito foi ocupado pelo paciente e, depois da alta, higienizado e devolvido ao estado Vago (ou bloqueado com motivo) |

### Contrato do módulo
| Direção | Conteúdo | Com quem |
|---|---|---|
| Entrada | `PreAdmissao` (`chamado_id`, prioridade, setor requerido) | G3 |
| Saída | Resposta "leito reservado" (`leito_id`, setor, `expira_em`) ou "leito negado" (motivo) | G3 / MedicoRegulador |
| Saída | `AlertaTransferencia` (`chamado_id`, prioridade, setor, leito) | EquipeReceptora |
| Saída | Evento por transição de estado de leito e de reserva | G6 |

### Dentro do escopo
- Cadastro lógico de `Leito` e `Setor` (Sala Vermelha, Observação) e seus estados
- Consulta de disponibilidade; reserva, cancelamento e expiração de reserva
- Aceite do paciente (ocupação), liberação e ciclo de higienização
- Bloqueio e desbloqueio de leito com motivo
- Alerta à equipe receptora; emissão de eventos ao G6

### Fora do escopo
- Prontuário hospitalar definitivo e faturamento
- Cálculo ou alteração da prioridade clínica (é do **G1**)
- Escolha de viatura e deslocamento (**G2**); ficha pré-hospitalar (**G3**)
- Estoque e fármacos controlados (**G5**)
- Trilha de auditoria própria (o G4 só **emite** eventos; a trilha é do **G6**)
- Gestão de leitos comuns/enfermaria (só leitos críticos)

### Premissas adotadas
- **P1.** O hospital tem dois setores críticos: Sala Vermelha e Observação.
- **P2.** O `chamado_id` pertence ao G1; o G4 só o referencia.
- **P3.** A `PreAdmissao` chega com prioridade já definida; o G4 não a recalcula.
- **P4.** O prazo de expiração da reserva é parametrizável (valor inicial proposto: 15 min, a validar em `ADR-G04-01`).
- **P5.** A autenticação e os perfis de usuário são providos pelo hospital; o G4 só os consome.
- **P6.** A equipe de higienização não consta no glossário; no M1 suas ações são feitas pela `EquipeReceptora` (decisão a registrar em ADR).

### Perguntas em aberto
- Qual setor atende qual faixa de prioridade? (regra de seleção de setor)
- Se o setor requerido estiver lotado, o sistema só **sugere** outro setor ou reserva sozinho?
- Quem confirma a "ciência" do alerta na porta (enfermagem do setor ou recepção)?

## Decisões arquiteturais (ADRs)
- [`ADR-G04-01`](adr/adr-g04-01-reserva-transacional-e-expiracao.md) — Reserva transacional com verificação atômica de conflito (`RN-05`), seleção determinística de leito vago e `expira_em` parametrizável a partir de `eta_hospital`.
- [`ADR-G04-02`](adr/adr-g04-02-emissao-assincrona-eventos-g6.md) — Emissão assíncrona com fila local (`EventoPendenteG6`) para eventos C5 ao G6, evitando bloqueio de atendimento crítico em caso de indisponibilidade (`RNF-G04-04`).
- [`ADR-G04-03`](adr/adr-g04-03-higienizacao-e-bloqueio-com-reserva.md) — Registro de higienização atribuído à `EquipeReceptora` (glossário oficial) e bloqueio de leito reservado com cancelamento explícito + notificação ao G3/`MedicoRegulador`.

## Artefatos do módulo
- **E2 Requisitos:** [`requisitos.md`](requisitos.md)
- **E3 Casos de uso:** [`casos-de-uso/`](casos-de-uso/) · [`diagramas/uc-geral.puml`](diagramas/uc-geral.puml)
- **E4 Modelagem estrutural:** [`diagramas/classes-dominio.puml`](diagramas/classes-dominio.puml) · [`dicionario-de-dados.md`](dicionario-de-dados.md)
- **E5 Modelagem comportamental:** [`diagramas/seq-reservar-leito.puml`](diagramas/seq-reservar-leito.puml) · [`diagramas/seq-excecao-reserva-e-indisponibilidade.puml`](diagramas/seq-excecao-reserva-e-indisponibilidade.puml) · [`diagramas/seq-ciclo-ocupacao-bloqueio.puml`](diagramas/seq-ciclo-ocupacao-bloqueio.puml) · [`diagramas/estados-leito.puml`](diagramas/estados-leito.puml) · [`diagramas/atividades-reserva-leito.puml`](diagramas/atividades-reserva-leito.puml)
- **E6 ADRs, rastreabilidade e testes:** [`adr/`](adr/) (3 ADRs) · [`matriz-rastreabilidade.md`](matriz-rastreabilidade.md) · [`testes/`](testes/) (`CT-G04-01` a `CT-G04-05`)
- **E7 Protótipos e relatório:** [`prototipos/wf-g04-01-painel-setores-leitos.svg`](prototipos/wf-g04-01-painel-setores-leitos.svg) · [`prototipos/wf-g04-02-detalhe-reserva-e-ocupacao.svg`](prototipos/wf-g04-02-detalhe-reserva-e-ocupacao.svg) · [`prototipos/wf-g04-03-gestao-higienizacao-e-bloqueio.svg`](prototipos/wf-g04-03-gestao-higienizacao-e-bloqueio.svg) (fontes `.drawio` ao lado)

## Estado da entrega

| Artefato | M1 (Aula 18) | M2 (Aula 24) | M3 (Aula 27) |
| --- | --- | --- | --- |
| E1 Visão e escopo | entregue (v1.0) | — | — |
| E2 Catálogo RF/RNF | entregue (v1.0) | — | — |
| E3 Casos de uso | entregue (v1.0) | — | — |
| E4 Classes + dicionário | — | entregue (v1.0) | — |
| E5 Sequência + estados + atividades | — | entregue (v1.0) | — |
| E6 ADRs, matriz e testes | — | entregue (parcial: 3 ADRs, 2 CTs, matriz M2) | entregue (v1.0: 5 CTs + matriz fechada) |
| E7 Protótipos + relatório | — | — | entregue (v1.0: 3 wireframes + relatório) |

## Relatório técnico

### 1. Principais decisões tomadas
- **Reserva atômica e prazo parametrizável (`ADR-G04-01`):** adotamos verificação transacional de conflito (`RN-05`) com seleção determinística do leito vago ocioso há mais tempo e cálculo dinâmico de `expira_em` baseado em `eta_hospital` + margem configurável em `ParametroOperacional` (`RNF-G04-08`).
- **Emissão assíncrona ao G6 (`ADR-G04-02`):** desacoplamos a publicação do contrato C5 por meio de fila local com reenvio idempotente, garantindo que falhas temporárias no módulo de auditoria nunca impeçam a reserva ou a ocupação de um leito crítico (`RNF-G04-04`).
- **Aderência ao glossário e bloqueio explícito (`ADR-G04-03`):** atribuímos o registro de `Higienizacao` à `EquipeReceptora` (evitando criar ator fora do glossário oficial) e definimos que bloquear um leito `RESERVADO` cancela a reserva com motivo `LEITO_BLOQUEADO` e notifica G3/`MedicoRegulador` sem realocação silenciosa.
- **Wireframes orientados à operação crítica (`WF-G04-01` a `WF-G04-03`):** priorizamos leitura rápida do estado de cada leito em tela única (`RNF-G04-07`), minimização rigorosa de dados clínicos/pessoais (`RNF-G04-06`) e alertas visuais para ações destrutivas (cancelamento e bloqueio).

### 2. Dificuldades encontradas
- **Fronteiras entre módulos (G1, G3, G4 e G6):** manter o G4 restrito à gestão de leitos sem duplicar `Chamado`, `Prontuario` ou trilha de auditoria exigiu revisões constantes dos contratos C3 e C5 em `docs/arquitetura-modular.md`.
- **Concorrência e condições de corrida:** modelar simultaneidade entre duas reservas disputando o último leito vago (`CT-G04-02`) e a fronteira temporal entre chegada na porta e expiração automática (`CT-G04-05`) demandou alinhamento fino entre diagrama de sequência, máquina de estados e ADR.
- **Conformidade com a LGPD (`RNF-G04-06`):** equilibrar a utilidade operacional do `AlertaTransferencia` na porta com a proibição de armazenar dados pessoais/clínicos extras exigiu restringir os campos exibidos a `chamado_id`, `prontuario_id`, prioridade, setor e leito.

### 3. Limitações conhecidas
- **Escopo exclusivamente de modelagem e especificação:** o módulo não possui código executável; por isso, os alvos quantitativos de latência e carga (`RNF-G04-01` p95 ≤ 2 s, `RNF-G04-02` 50 requisições simultâneas e `RNF-G04-03` p95 ≤ 5 s) foram verificados arquiteturalmente, dependendo de testes de carga na fase de implementação.
- **Calibração operacional de parâmetros:** os valores iniciais de `prazo_expiracao_padrao_min` (15 min) e `margem_eta_min` (10 min) são hipóteses iniciais que precisam ser ajustadas conforme a realidade de tráfego e fluxo de cada unidade hospitalar.
- **Dependências externas:** autenticação e gestão de perfis (`RNF-G04-05`) são assumidas como serviço provido pelo hospital (Premissa P5); apenas os 2 casos de uso mais críticos (`UC-G04-02` e `UC-G04-09`) receberam especificação textual estendida, enquanto os demais permanecem em formato resumido.

### 4. O que faríamos diferente com mais tempo
- Conduzir sessões curtas de validação dos wireframes com profissionais de enfermagem de urgência para testar ergonomia sob estresse e confirmar a convenção de cores/estados.
- Expandir a especificação textual completa para os casos de uso de ocupação (`UC-G04-05`), expiração (`UC-G04-07`) e higienização (`UC-G04-08`), além de construir um protótipo clicável navegável.
- Desenvolver uma prova de conceito mínima da transação de reserva com banco relacional (`SELECT ... FOR UPDATE`) para validar empiricamente `RNF-G04-02` sob concorrência real.
