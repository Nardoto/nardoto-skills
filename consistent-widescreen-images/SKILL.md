---
name: consistent-widescreen-images
description: Gera sequencias de imagens 16:9 com consistencia de ate 3 personagens usando a skill nativa `consistent_widescreen_images` do plugin "science" do Antigravity. Esta skill aqui e um wrapper de instrucoes — ela ensina como instalar pre-requisitos e acionar a skill nativa. Use quando o usuario pedir multiplas imagens 16:9 com mesmo personagem (ex: "5 cenas do profeta Elias em poses diferentes mantendo o rosto").
---

# Consistent Widescreen Images (wrapper)

Esta skill **nao gera imagens diretamente**. Ela orienta voce (a IA) e o usuario a usar a skill nativa `consistent_widescreen_images` que vem com o plugin **science** do Antigravity. A skill nativa gera 1:1 e faz crop pra 16:9 via Python — mantendo personagens consistentes entre frames usando imagens de referencia.

## Quando usar

- Usuario pede multiplas imagens com mesmo personagem ("5 cenas do mesmo personagem em poses diferentes")
- Usuario pede imagens em formato **16:9 / widescreen** especificamente
- Usuario quer consistencia visual (rosto, roupa, tracos) entre varias geracoes

Se o usuario pediu **uma unica imagem** sem requisito de consistencia, NAO precisa desta skill — peca direto pro Antigravity ou Codex (eles geram nativo) e pronto.

## Pre-requisitos no PC do usuario

A skill nativa do Antigravity usa Python + Pillow pra o crop. O usuario precisa ter os dois instalados.

### 1. Python 3.10+

**Windows**: instalacao mais facil:
```powershell
winget install Python.Python.3.12
```

Ou baixar o instalador em [python.org/downloads](https://www.python.org/downloads/). **IMPORTANTE**: marcar a opcao "Add Python to PATH" durante a instalacao.

**macOS**:
```bash
brew install python@3.12
```

Verificar instalacao:
```bash
python --version
```
Deve imprimir `Python 3.10.x` ou maior.

### 2. Biblioteca Pillow (PIL)

```bash
pip install pillow
```

Verificar:
```bash
python -c "from PIL import Image; print(Image.__version__)"
```

### 3. Plugin "science" do Antigravity ativo

O plugin **science** do Antigravity expoe a skill `consistent_widescreen_images`. Se nao estiver ativo, o agente Antigravity nao vai conhece-la.

Pra verificar: abra o Antigravity (`agy` no terminal embutido do Studio) e pergunte "voce tem acesso a skill consistent_widescreen_images?". Se ele disser nao, peca pro usuario habilitar o plugin science nas configuracoes do Antigravity.

## Fluxo recomendado

### Passo 1: Registrar personagens

Crie ou edite `<projeto>/characters.json` com a descricao fisica de cada personagem que vai aparecer nas imagens:

```json
{
  "ELIAS": {
    "description": "Profeta judeu cerca de 50 anos, barba grisalha longa, manto marrom rustico de la, sandalias de couro, olhos azuis intensos",
    "reference_image": "outputs/refs/elias-ref.png"
  },
  "JEZABEL": {
    "description": "Rainha de Israel, 30 anos, cabelos negros longos, vestes purpura ornamentadas, joias de ouro, expressao altiva",
    "reference_image": "outputs/refs/jezabel-ref.png"
  }
}
```

A `reference_image` (opcional mas recomendado) e usada pela skill pra manter consistencia de rosto entre frames. Se nao tem foto ainda, gere a primeira com a skill mesma e use ela como referencia das proximas.

### Passo 2: Spawnar uma lane Antigravity com a instrucao certa

Quando construir o `initialPrompt` da lane (no `.orch.json` da skill **orquestrar**), inclua a instrucao explicita pra usar a skill nativa:

```text
Use a skill `consistent_widescreen_images` pra gerar uma imagem 16:9 do personagem ELIAS (descricao em characters.json) em cena de oracao no Monte Carmelo, ceu carregado, vento forte. Use a imagem de referencia em characters.json pra manter o rosto consistente. Salve em outputs/elias-cena-1.png. Ao terminar, responda apenas ###STEP_DONE###.
```

A skill nativa do Antigravity vai:
1. Gerar a imagem 1:1 com Imagen + prompt em "zoom out" (deixa espaco vertical pra crop)
2. Rodar `crop_helper.py` no PNG resultante pra cortar 16:9 centralizado
3. Salvar no caminho que voce especificou

### Passo 3: Use multiplas lanes em paralelo

Pra 5 cenas com o mesmo personagem, spawn 5 lanes (use a skill **orquestrar** pra isso). Cada lane gera 1 cena independente. Tempo total ~= tempo de 1 cena (paralelismo).

## Exemplo concreto (combinando com a skill orquestrar)

Imagine que o usuario pediu: "gere 5 imagens 16:9 do profeta Elias em momentos diferentes da historia dele, mantendo o rosto consistente".

Voce, IA do chat:

1. **Cria** `<projeto>/characters.json` com a descricao do Elias.
2. **Cria** `<projeto>/orchestrations/elias-5-cenas.orch.json` com 5 lanes Antigravity:

```json
{
  "name": "elias-5-cenas",
  "workspaceDir": "<absoluto>",
  "lanes": [
    { "id": "cena-1-oracao",   "provider": "agy", "args": ["--dangerously-skip-permissions"],
      "initialPrompt": "Use a skill consistent_widescreen_images pra gerar imagem 16:9 do personagem ELIAS (ver characters.json) em oracao no Monte Carmelo. Salve em outputs/elias-1.png. Responda ###STEP_DONE### ao terminar.",
      "waitFor": { "files": [{ "path": "outputs/elias-1.png", "minSizeBytes": 50000, "stableForMs": 1500 }], "timeoutMs": 600000 } },
    { "id": "cena-2-fuga",     "provider": "agy", "args": ["--dangerously-skip-permissions"],
      "initialPrompt": "Use a skill consistent_widescreen_images pra gerar imagem 16:9 do personagem ELIAS fugindo de Jezabel pelo deserto. Salve em outputs/elias-2.png. Responda ###STEP_DONE### ao terminar.",
      "waitFor": { "files": [{ "path": "outputs/elias-2.png", "minSizeBytes": 50000, "stableForMs": 1500 }], "timeoutMs": 600000 } }
    // ...mais 3 cenas
  ],
  "concurrency": { "maxParallel": 5, "staggerMs": 800 }
}
```

3. **Avisa o usuario**: "Pronto. Du-clique em `orchestrations/elias-5-cenas.orch.json` no FileTree do Studio. As 5 imagens vao ser geradas em paralelo, todas com o rosto do Elias consistente."

## Limitacoes conhecidas

- **Max 3 personagens** na mesma imagem (limite da skill nativa).
- **Plugin science precisa estar habilitado** — sem isso, o Antigravity nao reconhece `consistent_widescreen_images`.
- **Python tem que estar no PATH** — `winget install Python.Python.3.12` cuida disso no Windows; instalacao manual exige marcar "Add to PATH".
- A skill nativa gera 1:1 e CORTA pra 16:9, entao o prompt **precisa** instruir o modelo a deixar espaco no topo/baixo da imagem. A propria skill cuida desse prompt internamente, mas se voce escrever um prompt muito restritivo isso pode quebrar.

## Erros comuns

- **"agy nao conhece a skill consistent_widescreen_images"** → plugin science nao esta habilitado, ou Antigravity em versao antiga.
- **"crop_helper.py: command not found"** → Python nao esta no PATH. Reinstale com a opcao "Add to PATH" marcada.
- **"ModuleNotFoundError: No module named 'PIL'"** → falta Pillow. Rode `pip install pillow`.
