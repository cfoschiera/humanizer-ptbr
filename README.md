# humanizer (PT-BR)

Remove padrões de escrita gerada por IA e reescreve o texto para soar natural e humano. Adaptado para o português do Brasil, com modo especial para textos jurídicos.

Skill para uso com [Claude Code](https://claude.ai/code) e [OpenCode](https://opencode.ai/).

## O que faz

Detecta e remove 34 padrões de escrita de IA em português, e quando o conteúdo pede, adiciona personalidade — variação de ritmo, especificidade, opinião direta. Texto limpo mas sem alma é tão artificial quanto slop.

Três modos:

| Modo | Quando usar |
|---|---|
| `neutro` | Padrão — formal sem ser rígido |
| `informal` | Blogs, mensagens, reflexões pessoais |
| `legal` | Petições, pareceres, manifestações técnicas |

No modo `legal`, preserva vocabulário técnico-jurídico legítimo ("outrossim", "ademais", "ex vi", "ipso facto") e remove apenas o AI padding.

## Adaptações para PT-BR

- **34 padrões** traduzidos e contextualizados para o português brasileiro
- **Modo jurídico** específico para petições e pareceres: distingue convenção jurídica de AI padding
- **Lista de falsos positivos** para expressões como "outrossim", "destarte", "em que pese", "mister se faz", "insta salientar"
- Padrões adicionais: copula avoidance, artefatos de chatbot, avisos de cutoff, negrito excessivo
- Exemplos e marcadores inteiramente em português brasileiro

## Instalação

**Via gh CLI** (requer [GitHub CLI](https://cli.github.com/) 2.90.0+):

```bash
gh skill install cfoschiera/humanizer-ptbr humanizer
```

**Manual:**

```bash
mkdir -p ~/.claude/skills/humanizer
curl -o ~/.claude/skills/humanizer/SKILL.md \
  https://raw.githubusercontent.com/cfoschiera/humanizer-ptbr/main/SKILL.md
```

## Uso

Gatilhos no chat com Claude Code:

```
humaniza isso
reescreve para soar mais humano
tira o tom de IA
parece muito ChatGPT
revisa o texto
```

Para usar o modo jurídico:

```
humaniza isso (modo legal)
revisa essa petição
humaniza esse parecer
```

## Antes e depois

**Entrada (com padrões de IA):**
> É fundamental ressaltar que, nesse sentido, a implementação desta solução inovadora serve como um catalisador transformador. Outrossim, cabe destacar que os resultados obtidos foram, indubitavelmente, de grande relevância para o contexto em questão.

**Saída (humanizado, modo neutro):**
> A implementação funcionou — os resultados foram relevantes. No modo `legal`, "outrossim" seria preservado por ser convenção jurídica.

## Tabela de padrões

| # | Padrão | Exemplo em PT-BR |
|---|---|---|
| 1 | Palavras de ênfase vazias | "crucial", "fundamental", "vital" sem justificativa |
| 2 | Marcadores de relevância | "cabe ressaltar", "vale mencionar", "é pertinente notar" |
| 3 | Conectores de posição | "nesse sentido", "à luz de", "no que concerne" |
| 4 | Certezas ornamentais | "indubitavelmente", "inegavelmente" sem base |
| 5 | Frases de preenchimento | "é importante ressaltar que", "tendo em vista o exposto" |
| 6 | Linguagem de consultoria | "alavancar", "potencializar", "escalar" |
| 7 | Grandiosidade | "vasto", "profundo", "extraordinário" desproporcional |
| 8 | Gerúndio inicial | "Explorando...", "Analisando..." → verbo conjugado |
| 9 | Regra de três artificial | "eficiente, eficaz e efetivo" → um adjetivo basta |
| 10 | Paralelismo negativo | "não só... mas também" → construção direta |
| 11 | Paralelismo forçado | repetição estrutural desnecessária |
| 12 | Listas onde prosa funciona | bullets com fluxo causal ou temporal |
| 13 | Signposting | "A seguir, será apresentado", "Passemos agora para" |
| 14 | Abertura histórica | "Desde os primórdios", "Ao longo da história" |
| 15 | Fechamento circular | conclusão que repete a introdução |
| 16 | Perguntas retóricas sem função | "Mas afinal, o que é X?" → afirmação direta |
| 17 | Tom sycophantic | "Excelente pergunta!", "Ótima observação!" |
| 18 | Hedging excessivo | "possivelmente", "talvez" quando a posição é clara |
| 19 | Equilíbrio artificial | ambos os lados quando a evidência favorece um |
| 20 | Linguagem promocional | "inovador", "revolucionário", "disruptivo" sem evidência |
| 21 | Impacto sem substância | "O impacto é enorme" → qual impacto concreto? |
| 22 | Tom de PowerPoint | "Nosso objetivo é...", "O resultado esperado é..." |
| 23 | Atribuições vagas | "estudos mostram", "pesquisas indicam" sem referência |
| 24 | Precisão falsa | "73% das pessoas" sem fonte |
| 25 | Negação de generalização | "Embora nem todos... é verdade que..." |
| 26 | Títulos em Title Case | "Como Melhorar Sua Produtividade" → minúsculas |
| 27 | Emojis decorativos | ✅ 🚀 💡 como substitutos de argumento |
| 28 | Em dash em excesso | — onde vírgula ou ponto-e-vírgula funcionam |
| 29 | Metáforas de jornada | "construindo uma base sólida", "tecendo uma narrativa" |
| 30 | Conclusão prescritiva | "é essencial que todos façam X" sem demonstrar por quê |
| 31 | Copula avoidance | "funciona como", "atua como" onde "é" bastaria |
| 32 | Artefatos de chatbot | "Espero que isso ajude!", "Há algo mais em que posso ajudar?" |
| 33 | Avisos de cutoff | "Meu treinamento vai até..." quando irrelevante ao texto |
| 34 | Negrito excessivo | **realce** de palavras sem hierarquia real de informação |

## Atribuição

Adaptado de [humanizer](https://github.com/blader/humanizer) por [@blader](https://github.com/blader).

Base metodológica: Wikipedia — [Signs of AI writing](https://en.wikipedia.org/wiki/Signs_of_AI_writing).

## Histórico de versões

- **v1.0.0** — Lançamento inicial. Adaptação PT-BR com 30 padrões base + 4 adicionais (copula avoidance, artefatos de chatbot, avisos de cutoff, negrito excessivo) e modo jurídico.

## Licença

MIT — veja [LICENSE](LICENSE).
