---
name: Publicar Skill
description: Guia para criar, preparar e publicar uma skill na loja do Nardoto Studio, com boas praticas e seguranca. Use quando o usuario quiser criar uma skill ou compartilhar uma skill com a comunidade.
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
---

(aqui vem o corpo: as instrucoes que a IA vai seguir)

- Opcional: pasta references/ com arquivos .md de apoio (tabelas, exemplos, guias).
- Opcional: pasta scripts/ com scripts (.py, .js, .ps1). Atencao a seguranca (veja abaixo).

## Como escrever um bom SKILL.md
1. name: curto e claro. description: diz o que faz e quando usar — esse texto aparece na loja E ajuda a IA a saber quando acionar a skill sozinha.
2. Corpo: instrucoes diretas, em passos. Diga o formato de saida esperado e da exemplos quando ajudar.
3. Se a skill precisa de informacoes antes de executar, liste as perguntas no inicio do corpo.
4. Portugues brasileiro com acentuacao correta. Sem emojis.

## Checklist antes de publicar
- Voce testou a skill no chat e ela faz o que promete?
- A description deixa o uso obvio para quem nunca viu a skill?
- NAO tem segredos no arquivo: chaves de API, senhas, tokens, dados pessoais. Remova antes de publicar — o arquivo fica publico.
- Se a skill tem scripts, eles serao EXECUTADOS na maquina de quem instalar. Garanta que sao seguros e explique no SKILL.md o que cada script faz e por que.

## Como publicar
1. Abra Extensoes > Skills.
2. Na skill que voce criou, clique em Publicar.
3. Confira nome, descricao, categoria e tags (vem preenchidos do frontmatter; ajuste se quiser).
4. Envie. A skill vai para a loja e fica disponivel para a comunidade.
5. Skills que contem scripts recebem um aviso na loja: quem for instalar e avisado para revisar o codigo antes. Deixe claro no SKILL.md o que os scripts fazem para passar confianca.

## Depois de publicar
- A skill aparece na loja assim que publicada. Se algo estiver errado ou for impropria, ela pode ser denunciada e removida.
- Melhorou a skill? Republique uma nova versao — quem ja instalou recebe a atualizacao.

Portugues brasileiro com acentuacao correta. Sem emojis.
