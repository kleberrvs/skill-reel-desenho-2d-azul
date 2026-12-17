---
name: reel-desenho-2d-azul
description: Cria reels verticais (1080x1920, cerca de 2 minutos) de desenho 2D chapado, com fundo azul ou clean claro, narração em off, etiquetas que pulam na palavra falada e um carimbo vermelho no termo-chave. Use quando a pessoa pedir um reel explicativo narrado sobre uma lei, uma matéria, um assunto de marketing ou qualquer tema, no estilo "desenho 2D narrado".
---

# Reel de desenho 2D narrado, com fundo azul

Estilo de vídeo curto e explicativo. Um personagem desenhado num cenário chapado, uma voz narrando em off, e a tela marcando com etiquetas e carimbo as palavras que importam. A cada 4 a 8 segundos o cenário ou o enquadramento muda, e de vez em quando entra uma tabela-resumo.

Esta skill é a receita do estilo. Ela não traz código pronto: quem usa escreve os três scripts descritos abaixo, seguindo as medidas daqui. Há uma prévia animada do estilo no arquivo `previa.html`.

## Regra de cor: só o fundo é azul

O estilo original é todo em roxo. Nesta versão **muda apenas o fundo e o cenário** (parede, chão, mesa, armário, céu da janela). **Todo o resto fica com as cores originais**: personagem, livros, dinheiro, luz das janelas, etiquetas, legenda e carimbo.

| Parte | Cor nesta versão | Observação |
| --- | --- | --- |
| Parede do fundo | `#17357A` | era roxo `#482275` |
| Chão | `#0C1F4A` | era `#29114F` |
| Mesa e armário (corpo) | `#2F5FB8` | era `#6640A3` |
| Tampo da mesa, puxadores e luminárias | `#4F7FD6` | era `#8A5FCA` |
| Céu dentro da janela | `#0E2252` | era `#24124E` |
| Tela escura de tabela | `#0A1740` | fundo da tabela-resumo |
| Luz dos prédios na janela | `#F4D3A8` | não muda |
| Lua | `#FCF1DB` | não muda |
| Camisa do personagem | `#5B8FE8` | não muda |
| Pele | `#E0A96D` | não muda |
| Livros | `#EF611F`, `#F682B1`, `#F1F1F6`, `#AEB0C8` | não mudam |
| Dinheiro | `#76D881` | não muda |
| Etiqueta do termo-chave | `#B384F6` com texto `#240A37` | não muda |
| Etiquetas brancas | `#FFFFFB` com texto `#240A37` | não mudam |
| Carimbo | placa `#FFFFFB`, borda e texto `#D62828` | não muda |
| Legenda | texto `#FFFFFF`, contorno `#240A37` | não muda |

O contorno de todos os desenhos é um traço grosso escuro (`#240A37`), igual em todos os objetos.

## Variação: fundo clean claro

Para um visual mais leve, de dia, troque só o fundo e o cenário por tons claros. A regra continua a mesma: personagem, livros, dinheiro, etiquetas e carimbo mantêm as cores originais.

| Parte | Cor no fundo clean claro |
| --- | --- |
| Parede do fundo | `#F4F6FB` |
| Chão | `#DDE4F0` (riscos `#CBD5E8`) |
| Mesa e armário (corpo) | `#C9D5EC` |
| Tampo da mesa, puxadores e luminárias | `#EDF1F9` |
| Céu da janela | `#CFE3FA` (de dia, com sol `#FFD966` no lugar da lua) |
| Prédios na janela | `#E9B98B` |
| Tela de tabela-resumo | o cenário fica quase branco: camada `#FFFFFF` a 88% |
| Legenda | texto escuro `#240A37` com contorno branco (texto branco some no fundo claro) |
| Marca do perfil | `#8793B0` |

O exemplo em `previa.html` tem um botão para alternar entre o fundo clean claro e o azul.

## O personagem

- Homem de camisa azul, com crachá pendurado no pescoço por um cordão branco, pele morena clara, da cintura para cima, atrás da mesa, no centro do quadro.
- **Rosto novo, diferente do original.** O original tem rosto redondo, olhos pequenos e sem óculos. Esta versão tem **rosto oval, óculos redondos de lentes claras, sobrancelhas grossas e orelhas pequenas**.
- **Expressões que mudam por cena:** dúvida (uma sobrancelha levantada, boca ondulada), cansado (olhos meio fechados, sobrancelhas caídas, boca reta), animado (sobrancelhas levantadas, sorriso aberto com língua), confiante (sorriso de canto).
- **Cabelo diferente do original.** O original tem cabelo curto, liso e escuro. Esta versão usa **cabelo cacheado e volumoso, castanho-avermelhado (`#8A4B22`)**.
- **Bracinhos.** Braços grossos, da cor da camisa, com contorno escuro e mãos redondas cor de pele, desenhados na frente do corpo. Poses: apoiados na mesa, mão no queixo (dúvida), apontando para a tela, mãos abertas (de "sobrou a decisão") e braços para o alto (comemorando).
- Respira (sobe e desce 4 px) e pisca a cada 3 a 5 segundos. A boca não precisa acompanhar a fala, porque a voz é em off.
- Personagens de apoio (cliente, padeiro, policial, motorista, um robozinho assistente lilás) usam o mesmo traço e a mesma regra de cor: roupas em cores lisas, contorno escuro.
- Se quiser outro visual, troque cabelo, óculos ou cor da camisa, mas mantenha o contorno e a proporção.

## Cenários

- **Escritório (cenário principal):** parede lisa, duas luminárias penduradas no teto, janela com prédios, relógio de parede e um quadro branco com gráfico de barras subindo e seta verde. Do lado esquerdo, um arquivo de três gavetas com um vasinho em cima. Do lado direito, uma planta alta num vaso laranja. No centro, a mesa de trabalho com o personagem atrás, um monitor visto de costas à esquerda e, em algumas cenas, um robozinho assistente à direita. Chão liso com riscos suaves.
- **Cenas de apoio:** quando o assunto pede, mude de lugar (reunião, rua, loja). Mesmo traço, mesma regra de cor, mesmo céu.
- **Tabela-resumo:** o escritório fica apagado (camada de cor por cima) e entra uma tabela de pares, "termo → significado", com a palavra "BIZU" no topo. A coluna da esquerda é branca e a da direita é lilás.
- **Cores do cenário que não mudam entre os fundos:** o verde das plantas (`#5FBF7A`), o laranja dos vasos (`#EF611F`), o branco do quadro e do relógio e as cores das barras do gráfico (`#B384F6` e `#EF611F`).

## O que aparece na tela

**Fonte: Montserrat** em tudo (etiquetas, balões, carimbo, tabela, legenda e marca do perfil). Etiquetas e carimbo em ExtraBold (800) ou Black (900), legenda em ExtraBold, marca do perfil em Bold (700). Fonte gratuita do Google Fonts. Como a Montserrat é larga, mantenha as frases das etiquetas curtas.

- **Etiqueta do termo-chave:** retângulo lilás de cantos arredondados, texto escuro em negrito e caixa alta, bem grande, no alto da tela.
- **Etiquetas brancas:** logo abaixo da lilás, levemente inclinadas (1 a 2 graus), texto escuro em negrito, uma frase curta em cada.
- **Balão de fala:** branco, com contorno escuro e rabinho apontando para quem fala. Serve para citações.
- **Carimbo vermelho:** placa clara, borda e texto vermelhos, girada cerca de 6 graus, com o verbo ou a palavra que resume a cena.
- **Legenda:** branca, em negrito, com contorno escuro, em pedaços de 2 a 4 palavras, na altura de 74% da tela, sobre a mesa.
- **Marca do perfil:** o @ do perfil, pequeno, na base da tela, em cinza-azulado.
- **Fechamento:** uma etiqueta branca com a chamada ("TREINE ISSO", "COMENTE ...") e a legenda embaixo.

## Roteiro

1. Escolha o tema: uma lei, um artigo, uma matéria ou um assunto de marketing.
2. Divida em 8 a 12 cenas, uma ideia por cena, de 5 a 10 segundos cada.
3. Em cada cena, escolha um termo-chave (o que vai na etiqueta lilás ou no carimbo) e de uma a três etiquetas brancas.
4. Escreva a fala em frases curtas, uma ideia por frase, sem exclamação e sem travessão.
5. Se o tema tem pares (termo e significado), faça uma cena de tabela-resumo antes do fechamento.
6. Mostre o roteiro cena a cena para a pessoa aprovar antes de gravar a voz.

## Exemplo de roteiro (formato dos arquivos)

`roteiro.json`, o que você aprova antes de gravar. Uma lista de cenas. O exemplo completo, sobre marketing digital (como era a IA há um ano e como é hoje), está em `exemplo-marketing-digital.json`.

```json
{
  "tema": "A evolução das IAs no marketing digital",
  "voz": "nome da voz escolhida",
  "cenas": [
    {
      "id": 1,
      "cenario": "escritorio",
      "fala": "Há um ano, usar IA no marketing era pedir um texto e torcer.",
      "termo_chave": "um ano atrás",
      "etiquetas": ["marketing digital", "só texto"]
    }
  ],
  "chamada_final": "Comente IA"
}
```

`tempos.json`, gerado por `narrar.py`, com o início e o fim de cada palavra falada, em segundos:

```json
{ "cena": 1, "palavras": [ { "w": "Há", "s": 0.00, "e": 0.18 }, { "w": "um", "s": 0.18, "e": 0.30 } ] }
```

A etiqueta entra em `s` da palavra que ela marca. O carimbo entra em `s` do termo-chave. A legenda troca de pedaço no `s` da primeira palavra do pedaço.

## Como rodar o teste curto

1. Gere só a cena 1 (voz, tempos, HTML) e veja a prévia no navegador.
2. Confira: a etiqueta pula na palavra certa, o carimbo bate junto com a voz, a legenda não cobre nada.
3. Só então gere as demais cenas e renderize o vídeo completo (por exemplo com `npx hyperframes render`).

## Os três scripts

1. `narrar.py`: lê o roteiro e gera um arquivo de áudio por cena, com uma voz de narração (ElevenLabs ou outra). Guarda também o tempo de cada palavra falada, que é o que faz as etiquetas pularem na hora certa. Peça o tempo por palavra à própria API ou use uma transcrição com marcação de tempo.
2. `construir.py`: lê o roteiro e os tempos e monta um `index.html` com uma composição por cena. O personagem e o cenário são SVG. Cada etiqueta e cada carimbo é um elemento com tempo de entrada igual ao da palavra. Pode ser renderizado com HyperFrames ou com outro motor que avance o relógio quadro a quadro.
3. `finalizar.py`: junta voz, trilha e efeitos e acelera o resultado final em 15%.

## Medidas do estilo

- Formato vertical 1080x1920, 30 quadros por segundo.
- **Etiqueta:** entra pulando, sobe 40 px com leve exagero (overshoot) em cerca de 0,3 s. Sai sozinha depois de 1,5 s, ou fica até o fim da cena se for o termo-chave.
- **Carimbo:** entra 1,6 vez maior e "bate" até o tamanho normal em 0,15 s, com um tremor curto. Fica na tela até o fim da cena.
- **Legenda:** contorno de 6 px, 2 a 4 palavras por vez.
- **Câmera:** nunca parada. Deriva de 2% de zoom por cena e corte seco entre uma cena e a outra.
- **Som:** trilha de suspense a menos 32 dB e um efeito curto só no momento do carimbo. Nada mais.

## Voz

- Use uma voz da biblioteca pronta do serviço de narração (por exemplo as vozes de narrador do ElevenLabs). Nunca use o clone da voz de uma pessoa real sem a autorização dela, e nunca a voz de quem é o dono do canal, para o vídeo não soar como outro conteúdo dele.
- Perfil: masculina, grave, calma, de narrador de documentário. Antes de gravar tudo, teste a mesma frase de 10 segundos em 2 ou 3 vozes e escolha uma. Anote o nome da voz escolhida no roteiro, para todas as cenas saírem com a mesma.
- Gravar sem exclamação e sem travessão no texto, para a leitura sair natural.
- Mesma voz, mesma velocidade e mesma configuração em todas as cenas.
- Acelerar o resultado final em 15% no `finalizar.py`.
- A gravação gasta crédito da conta de quem usa: avise o valor e peça o OK antes de gravar.

## Antes de entregar, confira

- A palavra do carimbo é a mesma que a voz fala na hora.
- Nenhuma etiqueta fica sobre a legenda.
- Só o fundo e o cenário estão azuis. Personagem, livros, dinheiro, etiquetas e carimbo estão com as cores originais.
- O rosto e o cabelo do personagem são diferentes do original, e os bracinhos aparecem.
- O texto e a legenda estão com a acentuação certa em português.
- Os fatos do tema foram conferidos em fonte confiável. O exemplo de marketing digital é ilustrativo e precisa de conferência antes de publicar.
- O vídeo tem entre 1min40 e 2min.

## Limites desta skill

Ela descreve o estilo, mas não traz os scripts. A primeira versão do estilo (em roxo) foi feita com esses três scripts, e eles não fazem parte deste pacote. Quem usa precisa pedir ao Claude para escrevê-los a partir desta receita, e testar um vídeo curto antes de fazer o completo.
