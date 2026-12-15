# Aula 03 — Branches e Merge

## Objetivos

- Entender branches e a referência HEAD.
- Criar uma branch, registrar alterações e publicá-la.
- Integrar mudanças por merge e verificar o histórico.

## Pré-requisito

Concluir a aula 02: preencher `01-git-github/minha-evolucao.md` com suas próprias palavras, incluindo um exemplo de mensagem de commit, registrar o segundo commit e publicar na main. Não inclua dados pessoais sensíveis.

## Prática

Na cópia local do laboratorio-dev, confira `git status`. Se estiver limpa, execute:

```bash
git switch main
git pull --ff-only origin main
git switch -c feat/primeira-pagina
git branch
```

Crie `01-git-github/pratica-branches/index.html`, com um título, uma apresentação breve e uma meta de aprendizado. Salve o arquivo.

```bash
git status
git add 01-git-github/pratica-branches/index.html
git diff --staged
git commit -m "feat: adicionar primeira pagina de estudos"
git push -u origin feat/primeira-pagina
```

Compare a branch com a main, confira o conteúdo publicado e, apenas neste exercício de laboratório, faça o merge local:

```bash
git switch main
git pull --ff-only origin main
git merge --no-ff feat/primeira-pagina -m "merge: integrar primeira pagina de estudos"
git log --oneline --graph --all -10
git push origin main
git status
```

Se aparecer conflito ou erro, interrompa e analise a mensagem antes de continuar. Não use force push. Em projetos de equipe, prefira pull requests e revisão antes de integrar alterações.

## Critérios de conclusão

- Branch de funcionalidade criada e publicada.
- Arquivo HTML autoral e commit descritivo.
- Merge registrado na main e publicado.
- Histórico gráfico conferido.
- Explicar a diferença entre branch, commit e merge.
