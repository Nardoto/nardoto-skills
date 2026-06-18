---
name: Buscar MCP
description: Acha qual MCP conectar pra fazer o que você precisa
---

ROTEIRO DE COLETA - Antes de executar, faça estas perguntas ao usuário (se ele ainda não forneceu as respostas):
O que você quer fazer? (ex: gerar narração, criar música, publicar nas redes, achar imagens stock)

INSTRUÇÕES:
O usuário quer descobrir qual MCP (integração externa) usar para uma tarefa.
Use SOMENTE a lista "[MCPs disponiveis no Nardoto Studio]" que está no seu contexto (não invente MCPs).
1. Entenda o que a pessoa quer fazer (gerar imagem/voz/música/vídeo, publicar, organizar produção, etc.). Se não estiver claro, pergunte em 1 frase.
2. Recomende 1 ou 2 MCPs da lista que melhor resolvem, explicando em 1 linha por que cada um serve.
3. Para CADA recomendado, emita um bloco clicável ```nardoto-mcp``` com name, mcpId, category, pricing (e "installed":true se já estiver instalado) — isso vira um botão que abre o Marketplace.
4. Diga em 1 frase como usar depois de conectar (pedir em português normal no chat).
Seja direto. Não liste todos os MCPs — só os que resolvem a necessidade.