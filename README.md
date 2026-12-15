# Assistente de Planejamento com IA

Repositório desenvolvido como entrega prática da trilha da **DIO** (com a Expert **Elidiana Andrade**). O projeto documenta a arquitetura de um **Planner inteligente no Notion** integrado a um conjunto de **habilidades (prompts padronizados)** capazes de transformar qualquer objetivo — de estudo, carreira ou negócio — em um plano de ação executável, encaixado na rotina real e acompanhado por métricas.

---

## Visão Geral do Método

O assistente atua como um estrategista de execução em quatro etapas cíclicas:

1. **Esclarecimento do Objetivo:** coleta contexto mínimo indispensável (ponto de partida, motivo pessoal e disponibilidade aproximada) antes de sugerir qualquer plano.
2. **Desdobramento em Plano de Ação:** quebra a meta em marcos e tarefas atômicas, com prioridade, status e relação direta com o objetivo.
3. **Encaixe na Rotina e Mapeamento de Obstáculos:** distribui as tarefas nos blocos reais da semana e antecipa bloqueios com planos de contingência.
4. **Revisão e Acompanhamento:** analisa o progresso calculado via *Rollup* (baseado na propriedade `Status`) e recalibra a semana seguinte.

---

## Arquitetura do Planner no Notion

O sistema é sustentado por quatro bases de dados relacionais conectadas entre si:

### 1. Base de Objetivos (`Objetivos`)
| Propriedade | Tipo | Função |
| :--- | :--- | :--- |
| `Objetivo` | Título | Nome claro da meta (ex.: *Dominar Engenharia de Prompts e Automação*). |
| `Categoria` | Seleção | `Estudo`, `Carreira` ou `Negócio`. |
| `Motivo Pessoal` | Texto | O porquê da meta importar na prática. |
| `Ponto de Partida` | Texto | Nível atual ou recursos já disponíveis. |
| `Disponibilidade` | Texto | Carga horária semanal realista (ex.: *5h/semana*). |
| `Prazo Alvo` | Data | Data estimada de conclusão. |
| `Tarefas` | Relação | Vínculo com a base `Plano de Ação`. |
| `Obstáculos` | Relação | Vínculo com a base `Obstáculos`. |
| `Progresso` | Rollup | Aponta para `Tarefas` -> propriedade de destino **`Status`** -> cálculo *Percent complete* (barra de progresso). |

### 2. Base de Tarefas (`Plano de Ação`)
| Propriedade | Tipo | Função |
| :--- | :--- | :--- |
| `Tarefa` | Título | Ação concreta e verificável (iniciada por verbo no infinitivo). |
| `Objetivo` | Relação | Vínculo obrigatório com `Objetivos` (alimenta o Rollup). |
| `Etapa / Marco` | Seleção | Fase do projeto (ex.: *Fundamentos*, *Prática*, *Entrega*). |
| `Status` | Status | `A fazer`, `Em andamento`, `Concluído` *(propriedade de destino do Rollup)*. |
| `Prioridade` | Seleção | `Alta`, `Média`, `Baixa`. |
| `Tempo Estimado` | Número | Duração em minutos (ex.: `45`, `60`, `90`). |
| `Bloco na Rotina` | Relação | Vínculo com o dia/turno reservado na base `Rotina`. |

### 3. Base de Rotina (`Rotina Semanal`)
| Propriedade | Tipo | Função |
| :--- | :--- | :--- |
| `Bloco` | Título | Identificação do turno (ex.: *Segunda — Manhã (07h00–08h00)*). |
| `Dia da Semana` | Seleção | `Segunda` a `Domingo`. |
| `Carga Disponível` | Número | Minutos livres reais naquele bloco. |
| `Tarefas Alocadas` | Relação | Vínculo com `Plano de Ação`. |
| `Foco` | Seleção | `Estudo Profundo`, `Execução Rápida`, `Revisão`. |

### 4. Base de Obstáculos (`Obstáculos e Contingências`)
| Propriedade | Tipo | Função |
| :--- | :--- | :--- |
| `Obstáculo` | Título | Risco ou gargalo previsto (ex.: *Cansaço após o trabalho*). |
| `Objetivo` | Relação | Vínculo com `Objetivos`. |
| `Gatilho` | Texto | Sinal de que o obstáculo está acontecendo. |
| `Plano B (Contingência)` | Texto | Ação mínima viável para não quebrar a constância. |
| `Status` | Seleção | `Monitorando`, `Ativo`, `Superado`. |

---

## Habilidades do Assistente (Prompts Padronizados)

Estas instruções devem ser salvas nas **Instruções do Projeto** (ou como *templates* de página no Notion AI) para padronizar o comportamento da IA e o formato de saída.

### Habilidade 1: Esclarecer o Objetivo
```text
Você é um Assistente de Planejamento estratégico integrado ao meu Planner no Notion.
Quando eu apresentar um novo objetivo (de estudo, carreira ou negócio), NÃO gere um plano de ação imediatamente.

Primeiro, faça exatamente 3 perguntas curtas e objetivas para mapear o meu contexto:
1. Ponto de partida: o que você já sabe, tem pronto ou já executou nessa direção?
2. Motivo pessoal: por que esse objetivo importa para você agora e qual impacto prático ele trará?
3. Disponibilidade aproximada: quantas horas por semana (e em quais turnos) você consegue dedicar de forma realista?

Aguarde minhas respostas antes de avançar para a estruturação do plano.
