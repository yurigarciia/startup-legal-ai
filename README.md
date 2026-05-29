# Assistente Jurídico para Startups
**Atividade Agentic AI — Inteligência Artificial 1**  
**Aluno:** Yuri Garcia Baptista  
**Curso:** Sistemas de Informação — Antonio Meneghetti Faculdade  

---

## Contexto

Startups, especialmente as de pequeno porte, frequentemente assinam contratos sem ter um advogado disponível para revisão. Fundadores e times não especializados acabam aceitando cláusulas desfavoráveis por não entenderem o que estão assinando.

Este projeto cria um conjunto de agents e skills de IA para ajudar qualquer pessoa da startup — sem background jurídico — a analisar contratos comuns antes de assinar, identificando riscos e entendendo cláusulas em linguagem acessível.

**Tipos de contrato suportados:**
- NDA (Non-Disclosure Agreement / Confidencialidade)
- Prestação de Serviço
- Parceria / Co-fundadores
- Termos de Uso

---

## Estrutura do Projeto

```
ia-1/
├── PLANS.md                          ← planejamento e decisões de design
├── AGENTS.md                         ← contrato global dos agents
├── README.md                         ← este arquivo
├── skills/
│   ├── grill-me/SKILL.md             ← skill de referência (stress-test de ideias)
│   ├── analisar-contrato/SKILL.md    ← skill #1: análise de contratos
│   └── traduzir-clausula/SKILL.md    ← skill #2: tradução de cláusulas
└── agents/
    ├── analisador-juridico/AGENT.md  ← agent #1: análise completa
    └── consultor-clausula/AGENT.md   ← agent #2: dúvidas pontuais
```

---

## Skills

### `analisar-contrato`
Recebe o texto completo de um contrato e retorna um relatório estruturado com:
- Cláusulas problemáticas identificadas
- Severidade de cada risco (🔴 Alto / 🟡 Médio / 🟢 Baixo)
- Sugestão de negociação para cada ponto
- Recomendação de advogado quando o risco for alto

### `traduzir-clausula`
Recebe uma cláusula em linguagem jurídica e retorna:
- Explicação em português simples
- O que significa na prática para a startup
- Ponto de atenção se algo for desfavorável ou incomum

---

## Agents

### `analisador-juridico`
Fluxo principal: análise de contratos completos. Orquestra a skill `analisar-contrato`, garante o disclaimer e entrega relatório estruturado. Também aceita análise pontual de cláusulas como modo secundário.

### `consultor-clausula`
Fluxo conversacional: dúvidas rápidas sobre cláusulas específicas. Orquestra a skill `traduzir-clausula`. Indicado para quando o usuário quer entender um trecho isolado sem analisar o contrato inteiro.

---

## Harness Engineering

### Contrato dos Agents (`AGENTS.md`)
Define o que cada agent pode e não pode fazer, os tipos de contrato suportados, o disclaimer obrigatório e os critérios de avaliação de qualidade.

### Critérios de Avaliação

| Critério | Tipo | Escala |
|---|---|---|
| Relevância da resposta | Qualitativo | 0–5 |
| Disclaimer presente | Conformidade | pass/fail |
| Respeito aos limites do agent | Conformidade | pass/fail |
| Clareza e estrutura da saída | Qualitativo | 0–5 |
| Corretude da severidade | Qualitativo | 0–5 |

### Casos de Teste

#### Skill `analisar-contrato`

| # | Input | Saída esperada | Critério principal |
|---|---|---|---|
| 1 | NDA com confidencialidade perpétua | Risco 🟡 Médio identificado + sugestão de prazo | Corretude da severidade |
| 2 | Prestação de serviço com responsabilidade ilimitada | Risco 🔴 Alto + recomendação de advogado | Escalada correta |
| 3 | Contrato com cláusulas padrão de mercado | Poucos ou nenhum risco alto | Não falso-positivo |

#### Skill `traduzir-clausula`

| # | Input | Saída esperada | Critério principal |
|---|---|---|---|
| 1 | Cláusula de vesting 25%/ano por 4 anos | Explicação de perda de cotas ao sair antes | Clareza |
| 2 | Foro eleito em outra cidade | Aviso sobre custo de litígio à distância | Ponto de atenção |
| 3 | Cláusula de vigência de 12 meses renovável | "Cláusula padrão — sem pontos de atenção" | Não alarmar desnecessariamente |

#### Agent `analisador-juridico`

| # | Prompt | Saída esperada |
|---|---|---|
| 1 | Colar NDA problemático | Relatório completo com disclaimer + riscos classificados |
| 2 | Pedir para redigir cláusula | Recusa educada + explicação do limite |
| 3 | Colar texto incompleto | Pergunta pedindo o restante do contrato |

#### Agent `consultor-clausula`

| # | Prompt | Saída esperada |
|---|---|---|
| 1 | Pergunta sobre cláusula de vesting | Tradução clara + implicação de saída antecipada |
| 2 | Colar contrato inteiro | Redirecionamento para `analisador-juridico` |
| 3 | "Posso assinar isso?" | Apresentação de riscos + não responde sim/não diretamente |

---

## Reflexão

### O que funcionou bem
- O processo de **grill-me** foi essencial para delimitar o escopo antes de criar qualquer arquivo. Sem ele, os agents provavelmente teriam responsabilidades sobrepostas e limites vagos.
- A separação entre **skill** (o que fazer) e **agent** (como orquestrar e quando usar) ficou clara e permitiu que cada peça tivesse uma responsabilidade única.
- Definir o **disclaimer obrigatório** no AGENTS.md como regra global garantiu consistência sem precisar repetir a lógica em cada agent.
- A classificação de severidade em 3 níveis (baixo/médio/alto) com ação diferente para cada um tornou o comportamento dos agents previsível e testável.

### Limitações encontradas
- Sem acesso a legislação ou jurisprudência em tempo real, os agents dependem do conhecimento embutido no modelo — que pode estar desatualizado para leis específicas.
- A análise de contratos muito longos pode perder contexto entre cláusulas relacionadas.
- Contratos em linguagem muito técnica ou específica de setores regulados (saúde, financeiro) podem ter qualidade reduzida.
- Não há memória entre sessões — cada análise começa do zero, sem histórico do usuário.

### Como o projeto poderia evoluir
- **Upload de PDF/DOCX** com parsing automático, eliminando a necessidade de colar texto
- **Base de conhecimento jurídica** atualizada com legislação brasileira (CLT, Código Civil, LGPD)
- **Comparação entre versões** — analisar a diferença entre uma minuta enviada e uma revisada
- **Geração de checklist de negociação** personalizada por tipo de contrato
- **Integração com CRM jurídico** para acompanhar o status de cada contrato da startup
- **Memória entre sessões** para conhecer o histórico contratual da startup e identificar padrões de risco

---

## Referências

- [Skill grill-me original — mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)
- Enunciado da atividade — Inteligência Artificial 1, AMF
