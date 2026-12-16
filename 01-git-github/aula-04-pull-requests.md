# Aula 04 — Pull Requests e colaboração

## Objetivos
- Diferenciar push, pull request e merge.
- Trabalhar com branch de funcionalidade, descrição, revisão e testes.
- Incorporar feedback à mesma pull request.

## Fluxo
main → branch → alteração → commit → push → pull request → revisão → merge.

## Atividade prática
1. Confirme a branch e o estado local com `git branch --show-current` e `git status`. Preserve arquivos não rastreados que não pertencem à atividade.
2. Na main, sem alterações rastreadas pendentes, execute `git pull --ff-only origin main`.
3. Crie `feat/objetivos-aprendizado` com `git switch -c feat/objetivos-aprendizado`.
4. No arquivo `01-git-github/pratica-branches/index.html`, acrescente antes de `</main>` uma seção com um título e três objetivos reais de aprendizado. Use HTML semântico e teste no navegador.
5. Confira `git diff`, prepare apenas o HTML com `git add 01-git-github/pratica-branches/index.html`, confira `git diff --staged` e registre `git commit -m "feat: adicionar objetivos de aprendizado"`.
6. Publique com `git push -u origin feat/objetivos-aprendizado`.
7. Abra uma pull request no GitHub com base main e compare feat/objetivos-aprendizado. Título: feat: adicionar objetivos de aprendizado. Descreva a motivação, as mudanças e os testes realmente realizados.
8. Não faça merge ainda. Compartilhe o número ou link da PR para revisão. Se houver feedback, faça alterações na mesma branch, commit e push. A PR será atualizada automaticamente.
9. Após revisão e testes, integre a PR, depois sincronize sua main local.

## Critérios
- Branch independente e commit descritivo.
- PR com base e compare corretos, descrição objetiva e testes honestamente relatados.
- Revisão das alterações e tratamento do feedback.
- Merge apenas depois da validação.
- Não incluir credenciais, arquivos temporários nem configurações locais desnecessárias.

## Vocabulário
Pull request: proposta de integração de alterações.
Base branch: destino da integração.
Head/compare branch: origem das alterações.
Code review: revisão de código.
Request changes: solicitar alterações.
Approve: aprovar.
Merge: integrar alterações.

Em uma equipe, a revisão normalmente é feita por outra pessoa com acesso adequado. Neste laboratório, o assistente pode analisar a PR e fornecer feedback, mas uma revisão formal por outra conta pode não estar disponível.
