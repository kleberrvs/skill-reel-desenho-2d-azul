# Reel de desenho 2D narrado, em azul

Skill para o Claude Code que descreve um estilo de reel vertical: desenho 2D chapado com fundo azul, narração em off, etiquetas que pulam na palavra falada e carimbo vermelho no termo-chave. Só o fundo e o cenário são azuis; o resto mantém as cores do estilo original.

## Como usar

1. Baixe este repositório dentro da pasta de skills: `git clone https://github.com/kleberrvs/skill-reel-desenho-2d-azul ~/.claude/skills/reel-desenho-2d-azul` (ou use `.claude/skills/` do seu projeto).
2. Abra o Claude Code e peça, por exemplo: "Quero um reel no estilo desenho 2D narrado em azul sobre [tema]".
3. O Claude lê o `SKILL.md`, propõe o roteiro cena a cena, espera a sua aprovação e depois monta o vídeo.

## O que este pacote traz

- `SKILL.md`: a receita completa do estilo (cores, personagem, cenários, roteiro, medidas, voz, conferência final).
- `previa.html`: prévia animada do estilo, com botão para trocar o fundo (clean claro ou azul). Abra no navegador (duplo clique).
- `exemplo-marketing-digital.json`: roteiro de exemplo, 9 cenas, sobre a evolução das IAs no marketing digital (como era há um ano e como é hoje).

## O que este pacote não traz

Os scripts de montagem (`narrar.py`, `construir.py`, `finalizar.py`). O `SKILL.md` descreve o que cada um faz, e o Claude pode escrevê-los para você. Teste primeiro com um vídeo de 20 segundos.

## O que você precisa ter

- Claude Code.
- Node.js e FFmpeg instalados (para renderizar o vídeo).
- Uma conta de voz para a narração (ElevenLabs ou outra). A gravação da voz gasta crédito da sua conta.
