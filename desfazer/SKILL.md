---
name: Desfazer
description: Desfaz a última mudança
---

O usuário quer desfazer a última mudança feita. Processo:
1. Identifique qual foi a última ação (Write, Edit, ou Bash)
2. Se foi um Edit: reverta a mudança no arquivo
3. Se foi um Write: delete o arquivo criado ou restaure a versão anterior
4. Se foi um Bash: informe que comandos shell não podem ser desfeitos automaticamente
Confirme com o usuário antes de desfazer.