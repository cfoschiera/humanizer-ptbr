---
name: humanizer
version: 1.0.0
description: Remove padrões de escrita de IA do texto e reescreve para soar natural e humano. Use quando o usuário pedir para humanizar, revisar ou reescrever texto. Modo jurídico preserva vocabulário técnico-jurídico legítimo.
license: MIT
---

# Humanizer

Remove padrões de escrita gerada por IA e reescreve o texto para soar natural, com voz humana autêntica.

Baseado na metodologia de 30 padrões da Wikipedia ("Signs of AI writing"), adaptado para português brasileiro.

> Adaptado de [humanizer](https://github.com/blader/humanizer) por [@blader](https://github.com/blader) — versão PT-BR com modo jurídico.

**Princípio central:** remover padrões não basta — texto limpo mas sem alma é tão artificial quanto slop. Quando o conteúdo pedir, adicionar: variação de ritmo, especificidade, opinião direta, voz própria.

## Quando invocar

- "humaniza isso", "reescreve para soar mais humano"
- "tira o tom de IA", "parece muito ChatGPT"
- "revisa o texto", "deixa mais natural"
- Texto claramente com padrões de IA a ser submetido a publicação, envio ou uso profissional

## Contexto de aplicação

Informar ou inferir do contexto:

| Modo | Quando | Efeito |
|---|---|---|
| `informal` | Reflexões, blogs, mensagens, notas pessoais | Voz coloquial, variação de ritmo, opiniões permitidas |
| `legal` | Manifestações técnicas, petições, pareceres | Vocabulário técnico-jurídico preservado; apenas AI padding removido |
| `neutro` | Padrão quando não especificado | Formal sem ser rígido; sem vocabulário técnico especializado |

**No modo `legal`:** preservar "outrossim", "destarte", "ademais", "ex vi", "ipso facto", "em que pese", "mister se faz", "insta salientar" — são convenções jurídicas, não marcas de IA. Remover apenas o AI padding que aparece mesmo nesses textos.

## Processo

1. **Calibrar voz** — Se o usuário fornecer amostra de escrita própria, identificar: comprimento de frases, vocabulário preferido, pontuação, transições características. Usar como referência.
2. **Identificar padrões** — Varrer o texto contra a lista de 30 padrões abaixo.
3. **Rascunho** — Reescrever com os padrões removidos.
4. **Auditoria** — Reler o rascunho buscando resíduos. Verificar especialmente: em dashes, filler phrases, abertura e fechamento.
5. **Revisão final** — Entregar com zero em dashes (—) e zero en dashes (–) onde vírgulas ou ponto-e-vírgula funcionam melhor.

## 34 Padrões detectados

### Vocabulário e frases marcadoras de IA em português

1. **Palavras de ênfase vazias** — "crucial", "fundamental", "essencial", "vital", "imperativo" sem justificativa real
2. **Marcadores de relevância** — "merece destaque", "cabe ressaltar", "vale mencionar", "é pertinente notar", "é relevante observar", "é mister"
3. **Conectores de posição** — "nesse sentido", "à luz de", "no que concerne", "no que tange", "sob essa perspectiva", "diante do exposto" (fora do contexto jurídico)
4. **Certezas ornamentais** — "indubitavelmente", "inegavelmente", "incontestavelmente", "certamente", "decerto" quando não embasados
5. **Frases de preenchimento** — "é importante ressaltar que", "antes de mais nada", "conforme mencionado anteriormente", "como dito acima", "tendo em vista o exposto"
6. **Linguagem de consultoria** — "alavancar", "potencializar", "maximizar", "otimizar", "escalar", "empoderar"
7. **Grandiosidade** — "vasto", "profundo", "imenso", "extraordinário", "notável", "singular", "ímpar" sem proporção ao conteúdo

### Estrutura e construção

8. **Análises com gerúndio inicial** — iniciar frases com "Explorando...", "Analisando...", "Mergulhando...", "Examinando..." — reescrever com verbo conjugado
9. **Regra de três artificial** — "eficiente, eficaz e efetivo"; "rápido, prático e confiável"; tríades onde um adjetivo bastaria
10. **Paralelismo negativo** — "não só... mas também"; "não apenas... como também" — substituir por construção direta quando possível
11. **Paralelismo forçado** — repetição estrutural onde variação de sintaxe seria mais natural
12. **Listas onde prosa funciona** — bullets para informação com fluxo causal ou temporal natural
13. **Signposting** — "A seguir, será apresentado", "No próximo parágrafo abordaremos", "Passemos agora para", "Conforme veremos adiante"
14. **Abertura histórica** — iniciar com "Desde os primórdios", "Ao longo da história", "Desde tempos remotos"
15. **Fechamento circular** — "Como vimos, é possível concluir que" + repetição do argumento central
16. **Perguntas retóricas sem função** — "Mas afinal, o que é X?" imediatamente seguido de definição — converter em afirmação direta

### Tom e postura

17. **Tom sycophantic** — "Excelente pergunta!", "Ótima observação!", "Que bom que você mencionou!", "Claro!", "Absolutamente!" como abertura
18. **Hedging excessivo** — "possivelmente", "talvez", "é possível que", "pode ser que" quando a informação é conhecida ou a posição é clara
19. **Equilíbrio artificial** — apresentar dois lados sem tomar posição quando evidência favorece claramente um lado
20. **Linguagem promocional** — "inovador", "revolucionário", "transformador", "pioneiro", "disruptivo" sem evidência
21. **Foco em impacto sem substância** — "O impacto disso é enorme", "Isso tem profundas implicações", "As consequências são significativas" — substituir pelo impacto concreto ou omitir
22. **Tom de apresentação corporativa** — texto que soa como slide de PowerPoint ("Nosso objetivo é...", "O resultado esperado é...")

### Atribuições e fontes

23. **Atribuições vagas** — "muitos especialistas afirmam", "estudos mostram", "é amplamente reconhecido", "pesquisas indicam" sem referência — ou citar a fonte ou remover a atribuição
24. **Precisão falsa** — percentagens e estatísticas sem fonte ("73% das pessoas")
25. **Negação de generalização** — "Embora nem todos os X sejam Y, é verdade que..." como forma de introduzir generalização — ir direto ao ponto

### Formatação

26. **Títulos em Title Case** — "Como Melhorar Sua Produtividade" → "Como melhorar sua produtividade"
27. **Emojis decorativos** — ✅, 🚀, 💡, ⚡ como substitutos de argumento ou estrutura — remover salvo pedido
28. **Em dash em excesso** — abuso do travessão (—) onde vírgulas, ponto-e-vírgula ou reestruturação da frase funcionam melhor
29. **Metáforas de construção/jornada** — "construindo uma base sólida", "percorrendo esse caminho", "tecendo uma narrativa", "pavimentando o caminho"
30. **Conclusão prescritiva sem base** — "Portanto, é essencial que todos façam X" sem ter demonstrado o porquê

### Linguagem e estrutura adicional

31. **Copula avoidance** — substituições desnecessárias do verbo "ser": "funciona como", "atua como", "serve como", "age como" quando "é" bastaria. Sinal clássico de IA tentando soar sofisticada.
32. **Artefatos de chatbot** — frases de encerramento ou abertura típicas de assistentes: "Espero que isso ajude!", "Como assistente de IA", "Há algo mais em que posso ajudar?", "Claro, aqui está" — remover sem substituição
33. **Avisos de limitação temporal** — disclaimers de cutoff de treinamento no meio de texto que não precisa deles: "Meu treinamento vai até", "Com base no meu conhecimento até [data]", "Não tenho informações após..." — remover salvo quando a limitação temporal for genuinamente relevante para o conteúdo
34. **Negrito excessivo** — **realce** de palavras que não precisam de destaque visual, criando ruído tipográfico sem hierarquia real de informação. Manter bold apenas para termos técnicos introduzidos pela primeira vez ou aviso crítico real.

## Falsos positivos — não remover

- Gramática impecável (característica humana também)
- Vocabulário técnico de domínio específico (jurídico, médico, científico)
- Registro formal adequado ao tipo de documento
- Uso de em dash para inserção parentética legítima (com moderação)
- Transições de parágrafo quando há contraste ou adição real

## Regras de saída

- Entregar o texto reescrito inline no chat
- Se o texto for longo (>500 palavras), entregar com resumo de 2–3 linhas do que foi modificado
- Não salvar automaticamente — usuário decide onde usar
- Se o contexto não for informado e parecer ambíguo (texto pode ser jurídico), perguntar antes de reescrever
