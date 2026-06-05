# AGENTS.md

Orientações para agentes de IA (Claude Code, Codex, Warp, etc.) trabalhando neste repositório.

## O que este repo é

Uma skill para Claude Code / OpenCode implementada inteiramente em Markdown. O artefato de runtime é `SKILL.md`: o agente lê o frontmatter YAML (metadados) seguido das instruções da skill. Sem build, sem código a executar.

## Arquivos principais

- `SKILL.md` — a skill. Frontmatter YAML (`name`, `version`, `description`, `license`) seguido da lista numerada de padrões com exemplos. **Esta é a fonte de verdade.**
- `README.md` — para humanos: instalação, uso, tabela compacta dos padrões, histórico de versões.

## Contrato de manutenção

`SKILL.md` e `README.md` devem permanecer sincronizados. Quando houver mudança de comportamento ou conteúdo:

- **Padrões:** a skill define atualmente **34 padrões numerados**. Se adicionar, remover ou renumerar, atualizar a tabela no README, o heading "N Padrões detectados" e toda referência cruzada na mesma mudança. Manter numeração estável a menos que haja renumeração deliberada.
- **Versão:** o campo `version:` no frontmatter do SKILL.md e a seção "Histórico de versões" no README devem ser atualizados juntos.
- **Correções não óbvias:** se alterar o prompt para lidar com um padrão difícil (um erro recorrente, um shift de tom inesperado), adicionar uma nota curta no histórico de versões explicando o que foi corrigido e por quê.

## Editar SKILL.md

- Preservar YAML frontmatter válido (formatação e indentação).
- O prompt abaixo do frontmatter é o produto. Editar como documento de instrução cuidadoso, não como código.
