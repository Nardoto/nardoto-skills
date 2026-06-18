---
name: audio-drama-script
description: Cria roteiros de áudio drama no formato multi-vozes do Nardoto Studio. Use quando o usuário pedir roteiro narrado, narração com personagens, TTS com múltiplas vozes, divisão de personagens, stems ou história dramatizada.
---

# Skill: Audio Drama Script Writer

Escreve roteiros para audio drama no formato multi-vozes do NardotoStudio.

## Quando usar

- Usuario pede para criar roteiro de audio drama
- Usuario menciona "escreve um roteiro", "cria narracao", "historia narrada"
- Usuario quer gerar TTS com multiplas vozes
- Usuario menciona "divisao de personagens", "stems", "multi-vozes"

## Formato Obrigatorio

Cada linha deve seguir:

```
[PERSONAGEM] "Texto da fala aqui"
```

**Regras:**
1. Nome em MAIUSCULAS entre colchetes `[NOME]`
2. Texto entre aspas duplas `"..."`
3. Uma fala por linha
4. Linhas com `#` sao comentarios (ignoradas)
5. Linhas em branco sao ignoradas

## Personagens e Vozes Gemini TTS

| Personagem | Cor UI | Voz Sugerida | Descricao da Voz |
|------------|--------|--------------|------------------|
| NARRADOR | #3B82F6 (azul) | Charon | Informativo, grave |
| JESUS | #F59E0B (dourado) | Puck | Vibrante, medio |
| MULHER | #EC4899 (rosa) | Kore | Firme, medio |
| DISCIPULOS | #10B981 (verde) | Fenrir | Excitado, medio-grave |
| PROTAGONISTA | #8B5CF6 (roxo) | Sulafat | Quente, medio |
| ANTAGONISTA | #EF4444 (vermelho) | Algieba | Suave, grave |

**Todas as 30 vozes disponiveis:**
- Agudas: Zephyr, Leda, Laomedeia, Achernar
- Medias: Puck, Kore, Aoede, Callirrhoe, Autonoe, Despina, Erinome, Rasalgethi, Gacrux, Pulcherrima, Vindemiatrix, Sadaltager, Sulafat
- Medias-graves: Fenrir, Orus, Iapetus, Umbriel, Alnilam, Schedar, Achird, Zubenelgenubi
- Graves: Charon, Enceladus, Algieba, Algenib, Sadachbia

## Exemplo 1: Historia Biblica

```
# Jesus e a Mulher Samaritana (Joao 4:1-42)
# Audio Drama - Multi-Vozes

[NARRADOR] "Jesus, cansado da viagem, sentou-se junto ao poco de Jaco."

[NARRADOR] "Era quase meio-dia quando uma mulher samaritana veio tirar agua."

[JESUS] "Da-me de beber."

[NARRADOR] "A mulher ficou surpresa, pois judeus nao falavam com samaritanos."

[MULHER] "Como tu, sendo judeu, pedes de beber a mim, que sou samaritana?"

[JESUS] "Se tu conhecesses o dom de Deus e quem e que te pede agua, tu lhe pedirias, e ele te daria agua viva."

[MULHER] "Senhor, tu nao tens com que tirar, e o poco e fundo. Onde tens essa agua viva?"

[JESUS] "Todo o que beber desta agua tornara a ter sede. Mas quem beber da agua que eu lhe der nunca mais tera sede."

[MULHER] "Senhor, da-me dessa agua!"

[JESUS] "Vai, chama teu marido e volta aqui."

[MULHER] "Nao tenho marido."

[JESUS] "Bem disseste. Porque cinco maridos ja tiveste, e o que agora tens nao e teu marido."

[MULHER] "Senhor, vejo que es profeta!"

[NARRADOR] "Nesse momento, os discipulos chegaram."

[DISCIPULOS] "Mestre, come alguma coisa."

[JESUS] "Tenho uma comida que vos nao conheceis."

[MULHER] "Vinde ver um homem que me disse tudo o que tenho feito! Nao sera este o Cristo?"

[NARRADOR] "E muitos samaritanos creram nele."
```

## Exemplo 2: Cena Dramatica

```
# O Encontro - Cena de Suspense

[NARRADOR] "A noite estava silenciosa. Demasiado silenciosa."

[PROTAGONISTA] "Voce veio."

[ANTAGONISTA] "Eu sempre cumpro minhas promessas."

[NARRADOR] "Um lampejo de luz atravessou a escuridao."

[PROTAGONISTA] "Onde esta ela?"

[ANTAGONISTA] "Primeiro... o dinheiro."

[NARRADOR] "O vento soprou forte, trazendo consigo o cheiro de perigo."

[PROTAGONISTA] "Nao confio em voce."

[ANTAGONISTA] "Voce nao tem escolha."
```

## Saida Gerada

Quando processado pelo NardotoStudio (aba SRT > Vozes):

1. **master.srt** - Todas as falas COM nome (para referencia)
2. **narrador.srt** - Falas do narrador (SEM nome, para TTS)
3. **jesus.srt** - Falas de Jesus (SEM nome, para TTS)
4. **mulher.srt** - Falas da mulher (SEM nome, para TTS)
5. E assim por diante...

Cada SRT tera os timings calculados automaticamente (12 chars/segundo).

## Fluxo de Trabalho

1. Escreva o roteiro no formato `[PERSONAGEM] "fala"`
2. Cole na aba SRT > Vozes do NardotoStudio
3. Clique "PROCESSAR ROTEIRO"
4. Mapeie as vozes para cada personagem
5. Clique "Inserir no CapCut" para criar tracks separadas
6. Ou "Salvar SRTs" para exportar os arquivos

## Dicas de Escrita

- Narrador conecta as cenas e da contexto
- Dialogos curtos (max 2-3 frases por fala)
- Use pausas naturais entre falas
- Varie entre narracao e dialogo
- Evite falas muito longas (max 150 caracteres)
- Use "..." para pausas dramaticas
- MAIUSCULAS no texto para enfase
