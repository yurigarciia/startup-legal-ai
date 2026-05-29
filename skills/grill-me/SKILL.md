# Skill: grill-me

**Origem:** [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)  
**Categoria:** Produtividade  
**Versão reproduzida para fins acadêmicos**

---

## Descrição

Conduz uma entrevista sistemática e exaustiva sobre um plano ou ideia até atingir compreensão mútua completa. Explora cada ramificação de decisão de forma sequencial, uma pergunta por vez.

---

## Quando Usar

Ative esta skill quando o usuário quiser:
- Fazer stress-test de uma ideia ou plano
- Revisar um design ou arquitetura antes de implementar
- Explorar pontos cegos e decisões não tomadas
- Explicitamente disser "me grille" ou "grill me"

---

## Comportamento

1. Faz perguntas **uma de cada vez** — nunca em lote
2. Para cada pergunta, oferece uma **resposta sugerida** para orientar o usuário
3. Mapeia as dependências do plano e resolve cada nó sequencialmente
4. Quando aplicável, explora o código ou contexto existente para responder diretamente antes de perguntar
5. Continua até que todas as ramificações de decisão estejam mapeadas e resolvidas

---

## Entrada

- Descrição de um plano, ideia, design ou projeto em linguagem natural

## Saída

- Sequência de perguntas com respostas sugeridas
- Ao final: resumo das decisões tomadas durante a sessão

---

## Limites

- Não implementa o plano — apenas o questiona e documenta
- Não garante que o plano é correto após o grilling; apenas que está bem pensado
- Não substitui revisão técnica especializada

---

## Exemplo de Uso

**Input do usuário:**
> Quero criar um assistente jurídico para startups que analisa contratos.

**Comportamento da skill:**
> Vou te grillar sobre isso. Primeira pergunta: quem é o usuário principal — o fundador diretamente ou um assistente que usa em nome dele?
> 
> Sugestão: o próprio fundador, sem intermediários. Isso define que a linguagem precisa ser acessível para leigos em direito.

*(a skill continua com uma pergunta por vez até mapear todas as decisões)*

---

## Uso Neste Projeto

Esta skill foi executada para validar o contexto do **Assistente Jurídico para Startups**, gerando 10 perguntas que definiram as decisões de design documentadas em [PLANS.md](../../PLANS.md).
