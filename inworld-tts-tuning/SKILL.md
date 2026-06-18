---
name: inworld-tts-tuning
description: Ajusta a extensão Inworld TTS do Nardoto Studio, incluindo geração de texto longo, adaptação com IA, streaming e vozes. Use quando alterar ou depurar fluxos de TTS Inworld.
---

# Skill: Inworld TTS Tuning

Ajusta e melhora a extensao Inworld TTS do Nardoto Studio. Cobre: geracao de texto longo unificado, SRT sincronizado, tags de narracao, e integracao com Veo3.

## Quando usar

- Usuario quer ajustar a extensao Inworld TTS
- Problemas com SRT desincronizado ou mal formatado
- Ajustar blocos de SRT (tamanho, timing, cobertura)
- Melhorar a funcao "Adaptar com IA" (tags de narracao)
- Problemas com ffmpeg, concatenacao de audio, ou chunking
- Qualquer bug ou melhoria na extensao Inworld TTS

## Arquivo principal

`nardoto-extensions-source/nardoto-inworld-tts/panel.html` (~3100 linhas, tudo inline)

## Arquitetura

### Modos de geracao

| Modo | Textarea | Funcao |
|------|----------|--------|
| Individual | `txt-single` | `generateSingle()` |
| Lote | `txt-batch` | `generateBatch()` -> `generateUnified()` se unificar marcado |
| Dialogo | `txt-dialog` | `parseDialog()` -> `generateDialog()` -> `generateUnifiedDialog()` se unificar marcado |

### Texto longo: fluxo unificado

1. `splitForTTS(text, 1900)` - divide texto em chunks de max 1900 chars
2. `runParallel(blocks, fn)` - gera TTS em paralelo (9 concorrentes)
3. Cada chunk: API `/tts/v1/voice` com `timestampType: 'WORD'`
4. `getAudioDurationFromB64(b64, mime)` - duracao real via Audio API
5. `extractWordsFromTimestampInfo(tsInfo, offsetMs)` - parseia timestamps da API
6. `buildSrtFromTimestamps(allWords)` - SRT blocos max 8s (Veo3)
7. `buildSrtDetailed(allWords)` - SRT detalhado por frase
8. `audio:concat-files` - junta audios via ffmpeg (opcional)
9. `cleanupTempFiles(paths)` - limpa chunks temporarios

### API Inworld: formato dos timestamps

```json
{
  "timestampInfo": {
    "wordAlignment": {
      "words": ["Hello", "world"],
      "wordStartTimeSeconds": [0.0, 0.5],
      "wordEndTimeSeconds": [0.45, 0.95]
    }
  }
}
```

Sao 3 arrays paralelos. A funcao `extractWordsFromTimestampInfo` converte para `[{word, startMs, endMs}]`.

### SRT: dois formatos gerados

| Arquivo | Formato | Uso |
|---------|---------|-----|
| `*-XXXX.srt` | Blocos max 8s, zero gaps, cobertura 100% | Veo3, sincronizacao video |
| `*-XXXX-detailed.srt` | Frases curtas ~80 chars | Legenda de leitura |

### SRT blocos 8s: logica (`buildSrtFromTimestamps`)

- Vai adicionando palavras ao bloco atual
- Verifica se a proxima palavra faria o bloco passar de 8s
- Se sim: fecha bloco, proximo comeca onde este terminou
- Zero gaps: `endMs` de um bloco = `startMs` do proximo
- Cobertura 100%: do inicio ao fim do audio

### Adaptar com IA (Claude)

Funcao `adaptTextWithAI(textareaId)`:
- Usa `claude:prompt-stream` com Sonnet 4.5
- Prompt instrui inserir tags Inworld TTS: `[emotion]`, `*emphasis*`, `<break time="Xs" />`, `[breathe]`, `[sigh]`, etc
- Streaming via `nardoto.ipc.on('claude:response')` (requer WidgetHost com ipc.on)
- Fallback com animacao se streaming nao disponivel

### Tags Inworld TTS disponiveis

| Tag | Tipo | Posicao |
|-----|------|---------|
| `[happy] [sad] [angry] [surprised] [fearful] [disgusted]` | Emocao | Inicio da frase |
| `[laughing] [whispering]` | Estilo | Inicio da frase |
| `[sigh] [breathe] [clear_throat] [cough] [laugh] [yawn]` | Vocalizacao | Inline |
| `*word*` | Enfase | Inline (asteriscos simples) |
| `<break time="Xs" />` | Pausa | Inline (0.5s a 10s, max 20/request) |
| `/fonetica/` | IPA pronuncia | Inline |

Emocoes e vocalizacoes sao experimentais e focadas em ingles.

### FFmpeg

- Necessario para concatenar chunks em audio unico
- Se nao instalado: audios salvos individualmente + SRT gerado normalmente
- Botao "Instalar ffmpeg" roda `winget install Gyan.FFmpeg`
- Handler: `audio:concat-files` em `src/ipc-handlers/voice-audio.js`

## Dependencias no main process

| Canal IPC | Arquivo | Uso |
|-----------|---------|-----|
| `web:fetch` | preload | Chamadas API Inworld |
| `audio:concat-files` | voice-audio.js | Juntar audios via ffmpeg |
| `audio:generate-silence` | voice-audio.js | Pausas no dialogo |
| `cleanup-temp-file` | remotion/render.js | Limpar chunks temp |
| `claude:prompt-stream` | ai-cli-handlers.js | Adaptar com IA |
| `claude:response` | (listen) | Streaming do Claude |

## Problemas comuns e solucoes

### SRT desincronizado
- Verificar se `extractWordsFromTimestampInfo` esta parseando os 3 arrays paralelos
- Verificar se `realDurationMs` esta sendo calculado via `getAudioDurationFromB64`
- Console log: `[Inworld SRT] Parsing X words` = timestamps da API funcionando
- Console log: `[Inworld SRT] timestampInfo is null` = caindo no fallback

### ffmpeg nao encontrado
- Extensao mostra botao "Instalar ffmpeg"
- Audios individuais + SRT sao salvos independente do ffmpeg
- Apos instalar, reiniciar o app

### Adaptar com IA nao mostra resultado
- Verificar se Claude CLI esta autenticado (config panel)
- WidgetHost precisa de ipc.on suporte (adicionado em WidgetHost.tsx)
- Fallback: animacao de loading ate resultado final
