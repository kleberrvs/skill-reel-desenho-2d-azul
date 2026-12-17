---
name: reel-desenho-2d-azul
description: Cria reels verticais (1080x1920, cerca de 2 minutos) de desenho 2D chapado em azul, com narração em off, etiquetas que pulam na palavra falada e um carimbo vermelho no termo-chave. Use quando a pessoa pedir um reel explicativo narrado sobre uma lei, artigo ou matéria, no estilo "desenho 2D narrado".
---

# Reel de desenho 2D narrado, em azul

Estilo de vídeo curto e explicativo. Um personagem desenhado num cenário chapado, uma voz narrando em off, e a tela marcando com etiquetas e carimbo as palavras que importam. Esta skill é a receita do estilo. Ela não traz código pronto: quem usa escreve os três scripts descritos abaixo, seguindo as medidas daqui.

## O que o vídeo tem

- Formato vertical 1080x1920, 30 quadros por segundo, cerca de 1min50.
- Desenho chapado (cores lisas, sem degradê pesado, sem textura), tudo feito em código HTML e SVG, sem imagem gerada por IA.
- Um personagem fixo (um homem de camisa e gravata, por exemplo) num escritório à noite, com janela, mesa, luminária e quadro na parede.
- Narração em off, uma voz masculina grave e calma, gravada por cena.
- Etiquetas que pulam no alto da tela no momento em que a palavra é falada.
- Um carimbo vermelho que marca o termo principal da cena (por exemplo o verbo do crime).
- Legenda branca com contorno escuro, em pedaços curtos.
- Trilha de suspense bem baixa e um efeito sonoro só no termo-chave.
- Fechamento com uma chamada para comentar uma palavra-chave.

## Paleta azul

| Uso | Cor |
| --- | --- |
| Fundo da noite | `#0B1B3A` |
| Parede e cenário escuro | `#122A57` |
| Cenário médio (mesa, estante) | `#1E4FA3` |
| Personagem e objetos | `#3B82F6` |
| Luz da janela e luminária | `#BFDBFE` |
| Contorno da legenda | `#06122B` |
| Texto da legenda e das etiquetas | `#FFFFFF` |
| Carimbo do termo-chave | `#D62828` |
| Botão e chamada final | `#F97316` |

Regra: tudo é azul, menos o carimbo (vermelho) e a chamada final (laranja). Assim o olho vai direto ao que importa. Se a pessoa quiser outra cor base, troque só as quatro primeiras linhas da tabela e mantenha o vermelho e o laranja.

## Roteiro

1. Escolha o tema: uma lei, um artigo ou uma matéria. Exemplo: crimes contra a administração pública.
2. Divida em 8 a 12 cenas, uma ideia por cena, de 8 a 14 segundos cada.
3. Em cada cena, escolha um termo-chave (o que vai receber o carimbo) e de duas a quatro palavras para virar etiqueta.
4. Escreva a fala de cada cena em frases curtas, uma ideia por frase.
5. Mostre o roteiro cena a cena para a pessoa aprovar antes de gravar a voz.

## Exemplo de roteiro (formato dos arquivos)

`roteiro.json`, o que você aprova antes de gravar. Uma lista de cenas:

```json
{
  "tema": "Crimes contra a administração pública",
  "voz": "nome da voz escolhida",
  "cenas": [
    {
      "id": 1,
      "fala": "Quem cuida do dinheiro de todos e desvia para si mesmo comete peculato.",
      "termo_chave": "peculato",
      "etiquetas": ["servidor público", "dinheiro público"]
    }
  ],
  "chamada_final": "Comente SIMULADO"
}
```

`tempos.json`, gerado por `narrar.py`, com o início e o fim de cada palavra falada, em segundos:

```json
{ "cena": 1, "palavras": [ { "w": "Quem", "s": 0.00, "e": 0.28 }, { "w": "cuida", "s": 0.28, "e": 0.61 } ] }
```

A etiqueta entra em `s` da palavra que ela marca. O carimbo entra em `s` do `termo_chave`. A legenda troca de pedaço no `s` da primeira palavra do pedaço.

## Como rodar o teste curto

1. Gere só a cena 1 (voz, tempos, HTML) e veja a prévia no navegador.
2. Confira: a etiqueta pula na palavra certa, o carimbo bate junto com a voz, a legenda não cobre nada.
3. Só então gere as demais cenas e renderize o vídeo completo (por exemplo com `npx hyperframes render`).

## Os três scripts

1. `narrar.py`: lê o roteiro e gera um arquivo de áudio por cena, com uma voz de narração (ElevenLabs ou outra). Guarda também o tempo de cada palavra falada, que é o que faz as etiquetas pularem na hora certa. Peça o tempo por palavra à própria API ou use uma transcrição com marcação de tempo.
2. `construir.py`: lê o roteiro e os tempos e monta um `index.html` com uma composição por cena. O personagem e o cenário são SVG. Cada etiqueta e cada carimbo é um elemento com tempo de entrada igual ao da palavra. Pode ser renderizado com HyperFrames ou com outro motor que avance o relógio quadro a quadro.
3. `finalizar.py`: junta voz, trilha e efeitos e acelera o resultado final em 15%.

## Medidas do estilo

- **Etiqueta:** cápsula arredondada, texto branco em negrito, fundo azul `#1E4FA3`. Fica no alto da tela (entre y 200 e 420). Entra pulando: sobe 40 px com leve exagero (overshoot) em cerca de 0,3 s. Sai sozinha depois de 1,5 s.
- **Carimbo:** retângulo girado cerca de 6 graus, borda grossa e texto em caixa alta, em vermelho `#D62828`. Entra "batendo": começa 1,6 vezes maior e encolhe até 1,0 em 0,15 s, com um tremor curto. Fica na tela até o fim da cena.
- **Legenda:** branca, contorno escuro de 6 px, centralizada em y 1400, atrás das etiquetas, em pedaços de 2 a 4 palavras que trocam no tempo da fala.
- **Câmera:** nunca parada. Deriva lenta de 2% de zoom por cena, e um corte seco entre uma cena e a outra.
- **Personagem:** respira (sobe e desce 4 px), pisca a cada 3 a 5 segundos. A boca não precisa acompanhar a fala, porque a voz é em off.
- **Som:** trilha de suspense a menos 32 dB, efeito sonoro curto só no momento do carimbo, nada mais.

## Voz

- Use uma voz da biblioteca pronta do serviço de narração (por exemplo as vozes de narrador do ElevenLabs). Nunca use o clone da voz de uma pessoa real sem a autorização dela, e nunca a voz de quem é o dono do canal, para o vídeo não soar como outro conteúdo dele.
- Perfil: masculina, grave, calma, de narrador de documentário. Antes de gravar tudo, teste a mesma frase de 10 segundos em 2 ou 3 vozes e escolha uma. Anote o nome da voz escolhida no roteiro, para todas as cenas saírem com a mesma.
- Gravar sem exclamação e sem travessão no texto, para a leitura sair natural.
- Mesma voz, mesma velocidade e mesma configuração em todas as cenas.
- Acelerar o resultado final em 15% no `finalizar.py`.
- A gravação gasta crédito da conta de quem usa: avise o valor e peça o OK antes de gravar.

## Fechamento

A última cena não tem carimbo. Mostra uma chamada de uma palavra para comentar (por exemplo "Comente SIMULADO"), em laranja `#F97316`, e termina.

## Antes de entregar, confira

- A palavra do carimbo é a mesma que a voz fala na hora.
- Nenhuma etiqueta fica sobre a legenda.
- O vermelho do carimbo continua saltando sobre o azul.
- O texto e a legenda estão com a acentuação certa em português.
- O vídeo tem entre 1min40 e 2min.

## Limites desta skill

Ela descreve o estilo, mas não traz os scripts. A primeira versão do estilo (em roxo) foi feita com esses três scripts, e eles não fazem parte deste pacote. Quem usa precisa pedir ao Claude para escrevê-los a partir desta receita, e testar um vídeo curto antes de fazer o completo.
