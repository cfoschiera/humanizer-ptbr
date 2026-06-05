# humanizer (PT-BR)

Remove padrões de escrita gerada por IA e reescreve o texto para soar natural e humano. Adaptado para o português do Brasil, com modo especial para textos jurídicos.

Skill para uso com [Claude Code](https://claude.ai/code).

## O que faz

Detecta e remove 30 padrões de escrita de IA em português. Três modos:

| Modo | Quando usar |
|---|---|
| `neutro` | Padrão — formal sem ser rígido |
| `informal` | Blogs, mensagens, reflexões pessoais |
| `legal` | Petições, pareceres, manifestações técnicas |

No modo `legal`, preserva vocabulário técnico-jurídico legítimo ("outrossim", "ademais", "ex vi", "ipso facto") e remove apenas o AI padding.

## Adaptações para PT-BR

- **30 padrões** traduzidos e contextualizados para o português brasileiro
- **Modo jurídico** específico para petições e pareceres: distingue convenção jurídica de AI padding
- **Lista de falsos positivos** para expressões como "outrossim", "destarte", "em que pese", "mister se faz", "insta salientar"
- Exemplos e marcadores inteiramente em português brasileiro

## Instalação

```bash
mkdir -p ~/.claude/skills/humanizer
curl -o ~/.claude/skills/humanizer/SKILL.md \
  https://raw.githubusercontent.com/[seu-usuario]/humanizer-ptbr/main/SKILL.md
```

Ou manualmente: baixe `SKILL.md` e coloque em `~/.claude/skills/humanizer/SKILL.md`.

## Uso

Gatilhos no chat com Claude Code:

```
humaniza isso
reescreve para soar mais humano
tira o tom de IA
parece muito ChatGPT
revisa o texto (modo neutro por padrão)
```

Para usar o modo jurídico:

```
humaniza isso (modo legal)
revisa essa petição
```

## Atribuição

Adaptado de [humanizer](https://github.com/blader/humanizer) por [@blader](https://github.com/blader).

Base metodológica: Wikipedia — [Signs of AI writing](https://en.wikipedia.org/wiki/Signs_of_AI_writing).

## Licença

MIT — veja [LICENSE](LICENSE).
