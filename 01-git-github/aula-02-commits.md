# Aula 02 — Commits e histórico

## Objetivos

- Diferenciar alterações locais, staging e commits.
- Inspecionar alterações com `git diff` e `git diff --staged`.
- Criar commits com mensagens claras e publicar no GitHub.

## Exercício

Na cópia local do laboratório, execute `git status` e, se estiver limpa, `git pull --ff-only origin main`. Crie o arquivo `01-git-github/minha-evolucao.md` no VS Code e escreva, com suas palavras, a diferença entre Git e GitHub, a função de um commit e um objetivo de aprendizado.

```bash
git status
git add 01-git-github/minha-evolucao.md
git diff --staged
git commit -m "docs: registrar fundamentos de Git e GitHub"
git log --oneline -5
git push origin main
```

Depois, edite o mesmo arquivo e acrescente um exemplo de mensagem de commit. Use `git diff`, prepare a alteração e registre outro commit com uma mensagem adequada. Publique e confira o histórico.

## Critérios de conclusão

- Dois commits feitos pelo estudante.
- Mensagens descritivas e conteúdo autoral.
- Arquivo publicado no GitHub.
- Histórico conferido e árvore de trabalho limpa.

Não inclua credenciais ou informações pessoais sensíveis em arquivos públicos.
