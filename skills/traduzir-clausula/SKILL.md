# Skill: traduzir-clausula

**Projeto:** Assistente Jurídico para Startups  
**Versão:** 1.0

---

## Descrição

Recebe uma cláusula contratual escrita em linguagem jurídica e a reescreve em português simples e direto, explicando o que ela significa na prática para uma startup — sem jargão, sem ambiguidade.

---

## Quando Usar

Ative esta skill quando:
- O usuário não entende o que uma cláusula específica quer dizer
- O agent `consultor-clausula` receber uma pergunta pontual sobre um trecho do contrato
- O usuário colar um parágrafo e perguntar "o que isso significa?"

---

## Entrada

```
CLÁUSULA:
[texto da cláusula colado pelo usuário]

CONTEXTO (opcional):
[tipo de contrato, quem são as partes, setor da startup]
```

---

## Saída

A saída segue sempre este formato:

```
⚠️ AVISO: Este assistente não presta consultoria jurídica. As análises geradas são
orientações preliminares. Para decisões legais, consulte um advogado habilitado.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TRADUÇÃO DA CLÁUSULA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

EM LINGUAGEM SIMPLES:
[explicação em 2-4 frases diretas, sem jargão]

O QUE ISSO SIGNIFICA PARA VOCÊ:
[implicações práticas para a startup — o que você pode ou não pode fazer]

PONTO DE ATENÇÃO:
[se houver algo desfavorável ou incomum, destacar aqui]
[se for cláusula padrão e equilibrada, informar isso também]
```

---

## Glossário de Termos Jurídicos Comuns

A skill conhece e traduz automaticamente os seguintes termos:

| Termo jurídico | Tradução simples |
|---|---|
| Cláusula de não-concorrência | Você não pode trabalhar para concorrentes por X tempo |
| Foro eleito | Em caso de briga, o processo corre nesta cidade |
| Lucros cessantes | Dinheiro que você deixaria de ganhar por causa do problema |
| Danos emergentes | Prejuízo direto que você já teve |
| Resolução extrajudicial | Tentar resolver sem ir ao tribunal |
| Propriedade intelectual | Quem é dono do que foi criado |
| Vesting | Suas cotas/ações são liberadas aos poucos ao longo do tempo |
| Signatário | Quem assina o contrato |
| Inadimplemento | Quando alguém deixa de cumprir o que combinou |
| Rescisão | Encerramento do contrato |

---

## Limites

- Traduz e explica — não reescreve como texto jurídico formal
- Não garante que a interpretação é definitiva; pode variar conforme o contexto completo do contrato
- Para cláusulas muito complexas ou que dependem de outras partes do contrato, recomenda análise do documento completo via `analisador-juridico`
- Se a cláusula representar risco alto, recomenda advogado

---

## Exemplos de Teste

### Teste 1 — Cláusula de vesting
**Input:**
```
CLÁUSULA: "As quotas serão transferidas ao sócio de forma gradual, à razão de 25% ao ano, durante um período de 4 (quatro) anos, condicionadas à permanência do sócio na sociedade."
```
**Saída esperada:**
- Em linguagem simples: suas cotas são liberadas 25% por ano ao longo de 4 anos, mas só se você continuar na empresa
- Implicação: se sair antes dos 4 anos, perde as cotas não liberadas
- Ponto de atenção: verifique se há cláusula de cliff (período mínimo antes do primeiro 25%)

### Teste 2 — Foro desfavorável
**Input:**
```
CLÁUSULA: "Fica eleito o foro da comarca de São Paulo/SP para dirimir quaisquer controvérsias oriundas do presente instrumento."
```
**Saída esperada:**
- Em linguagem simples: se houver qualquer briga sobre este contrato, o processo precisa acontecer em São Paulo
- Implicação: se você não é de SP, terá que ir até lá (ou contratar advogado de lá) para qualquer disputa
- Ponto de atenção: se sua startup é de outra cidade, negocie o foro para o seu município

### Teste 3 — Cláusula padrão
**Input:**
```
CLÁUSULA: "O presente contrato entra em vigor na data de sua assinatura e terá vigência de 12 (doze) meses, podendo ser renovado mediante acordo entre as partes."
```
**Saída esperada:**
- Em linguagem simples: o contrato começa quando for assinado e dura 1 ano; para renovar, vocês dois precisam concordar
- Ponto de atenção: cláusula padrão e equilibrada — sem pontos de atenção
