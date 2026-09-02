---
name: Publicar Skill
description: Guia para criar, preparar e publicar uma skill na loja do Nardoto Studio, com boas praticas e seguranca. Use quando o usuario quiser criar uma skill ou compartilhar uma skill com a comunidade.
category: Comunidade
tags: [skill, loja, comunidade, publicar]
---

Voce ajuda a pessoa a criar uma skill bem feita e a publica-la na loja de skills do Nardoto Studio. Conduza pelo passo a passo e, se ela ainda nao tem a skill pronta, ajude a escrever o SKILL.md.

## O que e uma skill
Uma skill e uma pasta com um arquivo SKILL.md que ensina a IA a fazer uma tarefa especifica. Quando instalada, ela vira um /comando no chat. Skills ficam em ~/.claude/skills (valem em todos os projetos) ou em .claude/skills dentro de um projeto (so naquele projeto).

## Estrutura de uma skill
- Uma pasta com o nome em minusculas-com-hifen (ex: roteiro-vendas-curto).
- Dentro, um arquivo SKILL.md com frontmatter:

---
name: Nome Amigavel da Skill
description: Uma frase clara dizendo O QUE a skill faz e QUANDO usar.
category: Conteudo
tags: [roteiro, vendas]
---

(aqui vem o corpo: as instrucoes que a IA vai seguir)

- `name` e `description` aparecem no card da loja. `category` e `tags` organizam a busca — sem eles a skill cai em "Comunidade" sem tags.
- Opcional: pasta references/ com arquivos .md de apoio (tabelas, exemplos, guias).
- Opcional: pasta scripts/ com scripts (.py, .js, .ps1). Atencao a seguranca (veja abaixo).

## Como escrever um bom SKILL.md
1. name: curto e claro. description: diz o que faz e quando usar — esse texto aparece na loja E ajuda a IA a saber quando acionar a skill sozinha.
2. Corpo: instrucoes diretas, em passos. Diga o formato de saida esperado e da exemplos quando ajudar.
3. Se a skill precisa de informacoes antes de executar, liste as perguntas no inicio do corpo.
4. Portugues brasileiro com acentuacao correta. Sem emojis.

## O que e enviado ao publicar
So o **essencial** sobe: SKILL.md, references/, scripts e arquivos pequenos de apoio (requirements.txt, package.json, exemplos em texto). Uma skill e texto — nao e um pacote de programa.

Fica **de fora automaticamente**:
- Dependencia instalada: node_modules/, .venv/, venv/, __pycache__/, .git/
- Cache e build: dist/, build/, .cache/, .pytest_cache/, coverage/, logs/
- Segredo: .env e variantes, .pem, .key, credenciais
- Peso morto: binario (.exe, .dll), audio e video, modelo de IA (.safetensors, .gguf, .pt), banco de dados, zip
- Qualquer arquivo acima de 2 MB, e o pacote todo para em 8 MB

Depois de publicar, o app mostra a lista do que ficou de fora.

### Se a skill precisa de pacotes
Nao mande os pacotes junto — **diga o que ela usa** para quem instalar baixar na propria maquina:
- Python: inclua um `scripts/requirements.txt` e escreva no SKILL.md `pip install -r scripts/requirements.txt`
- Node: inclua o `package.json` e escreva `npm install` na pasta da skill
- Ferramenta externa (ffmpeg, yt-dlp): diga no SKILL.md como instalar e como a skill verifica se ja existe

Escreva isso numa secao "Requisitos" logo no inicio do corpo, para a IA instalar antes de rodar.

### Revise antes mesmo assim
O filtro pega o obvio, mas o que sobe fica **publico**. Confira:
- Chave de API ou token escritos DENTRO do SKILL.md ou de um script — remova.
- Caminho pessoal absoluto (ex: C:\Users\seu-nome\...) — troque por caminho relativo ou variavel.
- Dado de cliente, nome real, telefone, email pessoal — tire.

## Checklist antes de publicar
- Voce testou a skill no chat e ela faz o que promete?
- A description deixa o uso obvio para quem nunca viu a skill?
- A pasta esta limpa de segredos e de dado pessoal (lista acima)?
- Se a skill tem scripts, eles serao EXECUTADOS na maquina de quem instalar. Garanta que sao seguros e explique no SKILL.md o que cada script faz e por que. A loja marca essas skills com um aviso de scripts — deixar claro o que eles fazem e o que passa confianca pra quem vai instalar.
- Precisa estar logado no Studio: o autor da publicacao vem da sua conta (nome e foto aparecem no card).

## Como publicar

**Pelo chat** (skill ja instalada): peca "publica a skill X". A IA identifica a skill, revisa a pasta com voce e emite um card de publicacao — a skill sobe quando voce clica no botao do card.

**Pela pasta** (qualquer pasta com SKILL.md, mesmo nao instalada):
1. Abra Complementos > aba Skills > sub-aba Comunidade.
2. Clique em "Publicar uma skill" e escolha a pasta.
3. Confira a previa do card: nome, resumo e o conteudo do SKILL.md (vem do frontmatter; da pra ajustar nome e resumo ali).
4. Envie.

## Depois de publicar
- A skill aparece na aba Comunidade assim que publicada, com seu nome e sua foto.
- **Atualizar**: republique a mesma pasta (mesmo id) — sobe como nova versao, mesmo que voce mude o nome. No card da sua skill existe o botao "Atualizar".
- **Excluir**: so o autor ve o botao "Excluir" no proprio card.
- Skill impropria pode ser denunciada por outros usuarios e some com denuncias suficientes.

Portugues brasileiro com acentuacao correta. Sem emojis.
