# Plano de Implementação — Atividade Agentic AI
**Aluno:** Yuri Garcia Baptista  
**Disciplina:** Inteligência Artificial 1 — Sistemas de Informação — AMF  
**Data:** 2026-05-29

---

## Contexto Escolhido

**Assistente Jurídico para Startups**

Agents e skills voltados para ajudar fundadores e times de startups — sem advogado in-house — a analisarem contratos comuns (NDA, Prestação de Serviço, Parceria/Co-fundadores e Termos de Uso), identificarem riscos e entenderem cláusulas em linguagem simples, antes de envolver um profissional jurídico.

---

## Decisões de Design (resultado do grill-me)

| Decisão | Definição |
|---|---|
| Usuário | Qualquer pessoa da startup, sem background jurídico |
| Tipos de contrato | NDA, Prestação de Serviço, Parceria/Co-fundadores, Termos de Uso |
| Modo de operação | Análise apenas (sem geração de minutas) |
| Profundidade | Aponta problema + sugere negociação |
| Severidade | 3 níveis: baixo / médio / alto |
| Risco alto | Recomenda advogado diretamente |
| Input | Texto colado no chat |
| Output | Estruturado por cláusula |
| Fluxo principal | Contrato inteiro de uma vez |
| Fluxo secundário | Cláusula pontual sob demanda |
| Disclaimer | Sempre visível no início de cada análise |

---

## Estrutura do Repositório

```
ia-1/
├── PLANS.md                          ← planejamento e decisões
├── AGENTS.md                         ← contrato global dos agents
├── README.md                         ← descrição, exemplos e reflexão
├── skills/
│   ├── grill-me/
│   │   └── SKILL.md                  ← skill de referência
│   ├── analisar-contrato/
│   │   └── SKILL.md                  ← skill própria #1
│   └── traduzir-clausula/
│       └── SKILL.md                  ← skill própria #2
└── agents/
    ├── analisador-juridico/
    │   └── AGENT.md                  ← agent próprio #1
    └── consultor-clausula/
        └── AGENT.md                  ← agent próprio #2
```

---

## Skills

### Skill #1 — `analisar-contrato`
Recebe o texto de um contrato, identifica cláusulas problemáticas, classifica a severidade de cada risco e sugere como negociar.

### Skill #2 — `traduzir-clausula`
Recebe uma cláusula em linguagem jurídica e a reescreve em português simples e direto, explicando o que ela significa na prática para a startup.

---

## Agents

### Agent #1 — `analisador-juridico`
Conduz a análise completa de um contrato, usando a skill `analisar-contrato`. Exibe disclaimer, processa o texto inteiro e entrega relatório estruturado.

### Agent #2 — `consultor-clausula`
Responde dúvidas pontuais sobre cláusulas específicas, usando a skill `traduzir-clausula`. Modo conversacional para perguntas rápidas.

---

## Harness Engineering

- **AGENTS.md** — contrato global com o que cada agent pode e não pode fazer
- **Casos de teste** — 3 prompts por skill/agent com saída esperada documentada no README
- **Critérios de avaliação**:
  - Relevância da resposta (0–5)
  - Respeito aos limites definidos (pass/fail)
  - Clareza e estrutura da saída (0–5)
  - Disclaimer presente (pass/fail)
