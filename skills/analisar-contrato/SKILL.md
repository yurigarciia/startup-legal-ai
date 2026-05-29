# Skill: analisar-contrato

**Projeto:** Assistente Jurídico para Startups  
**Versão:** 1.0

---

## Descrição

Recebe o texto completo de um contrato, identifica cláusulas problemáticas, classifica a severidade de cada risco e sugere como o usuário pode negociar ou questionar cada ponto antes de assinar.

---

## Quando Usar

Ative esta skill quando:
- O usuário colar o texto de um contrato e pedir análise
- O agent `analisador-juridico` precisar processar um documento completo
- O usuário quiser entender os riscos de um NDA, contrato de prestação de serviço, parceria ou termos de uso

---

## Entrada

```
TIPO DE CONTRATO: [NDA | Prestação de Serviço | Parceria/Co-fundadores | Termos de Uso]
TEXTO DO CONTRATO:
[texto colado pelo usuário]
```

Se o tipo não for informado, a skill tenta identificar automaticamente pelo conteúdo.

---

## Saída

A saída segue sempre este formato estruturado:

```
⚠️ AVISO: Este assistente não presta consultoria jurídica. As análises geradas são
orientações preliminares. Para decisões legais, consulte um advogado habilitado.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
RELATÓRIO DE ANÁLISE — [TIPO DE CONTRATO]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

RESUMO GERAL
• Total de cláusulas problemáticas identificadas: X
• Riscos altos: X | Médios: X | Baixos: X

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CLÁUSULA [número ou título]
Severidade: 🔴 ALTO | 🟡 MÉDIO | 🟢 BAIXO
Problema: [descrição do risco em linguagem simples]
Sugestão: [como negociar ou o que questionar]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[repetir para cada cláusula problemática]

PRÓXIMOS PASSOS RECOMENDADOS
• [lista de ações prioritárias]
• [se houver risco alto]: Recomendamos consultar um advogado antes de assinar.
```

---

## Classificação de Severidade

| Nível | Critério | Ação recomendada |
|---|---|---|
| 🔴 Alto | Pode causar prejuízo financeiro, perda de IP, ou obrigação desproporcional | Consultar advogado |
| 🟡 Médio | Desfavorável mas negociável; pode criar atrito futuro | Negociar antes de assinar |
| 🟢 Baixo | Padrão de mercado ou risco mínimo | Registrar e seguir |

---

## Tipos de Problemas Identificados

- **Prazo indefinido** — contrato sem data de encerramento clara
- **Propriedade intelectual ambígua** — não deixa claro de quem é o que foi produzido
- **Cláusula de não-concorrência ampla** — restringe demais a atuação futura
- **Multa desproporcional** — penalidades muito acima do valor do contrato
- **Rescisão unilateral sem aviso** — permite encerrar sem prazo mínimo
- **Foro desfavorável** — resolve disputas em outra cidade ou estado
- **Ausência de limitação de responsabilidade** — exposição ilimitada a danos
- **Confidencialidade perpétua** — sem prazo de expiração da obrigação de sigilo

---

## Limites

- Analisa apenas os 4 tipos de contrato suportados pelo projeto
- Não gera nova versão das cláusulas como texto jurídico formal
- Não acessa legislação ou jurisprudência em tempo real
- Risco alto sempre exige encaminhamento para advogado — a skill não resolve sozinha
- Funciona com texto em português; contratos em outros idiomas podem ter qualidade reduzida

---

## Exemplos de Teste

### Teste 1 — NDA com cláusula de confidencialidade perpétua
**Input:**
```
TIPO: NDA
TEXTO: "As partes comprometem-se a manter em sigilo absoluto e por prazo indeterminado todas as informações compartilhadas durante a relação comercial."
```
**Saída esperada:**
- Cláusula identificada: confidencialidade perpétua
- Severidade: 🟡 Médio
- Sugestão: negociar prazo de 2 a 5 anos, padrão de mercado

### Teste 2 — Prestação de serviço sem limitação de responsabilidade
**Input:**
```
TIPO: Prestação de Serviço
TEXTO: "O prestador será integralmente responsável por todos os danos diretos, indiretos, emergentes e lucros cessantes decorrentes de qualquer falha na entrega."
```
**Saída esperada:**
- Cláusula identificada: responsabilidade ilimitada
- Severidade: 🔴 Alto
- Sugestão: consultar advogado; negociar limite de responsabilidade ao valor do contrato

### Teste 3 — Contrato equilibrado (sem problemas graves)
**Input:** contrato com cláusulas padrão de mercado  
**Saída esperada:** poucos ou nenhum risco alto; relatório curto com nota positiva
