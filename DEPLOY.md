# Como Ativar seu Portfólio Campeão no GitHub

Você tem agora dois formatos de altíssimo nível criados com base nos seus commits e projetos reais:

1. **GitHub Profile README (`README.md`)**: Para aparecer diretamente na sua página inicial do GitHub (`https://github.com/galshub`).
2. **Web Portfolio Interativo (`index.html`)**: Para hospedar gratuitamente no GitHub Pages (`https://galshub.github.io`).

---

## Opção A: Ativar como Perfil Oficial do GitHub (`github.com/galshub`)

O GitHub possui um recurso especial: quando você cria um repositório público com o mesmo nome do seu usuário (`galshub/galshub`), o arquivo `README.md` desse repositório se torna a vitrine principal do seu perfil.

Execute no seu terminal:

```bash
cd /Users/andrecerciari/pessoal/galshub_portfolio

# 1. Iniciar repositório git local
git init
git add README.md
git commit -m "feat: initial champion github profile readme for @galshub"
git branch -M main

# 2. Criar o repositório público galshub/galshub e fazer push direto via gh cli:
gh repo create galshub/galshub --public --source=. --remote=origin --push
```

Pronto! Ao acessar `https://github.com/galshub`, seu perfil exibirá imediatamente a página com as métricas, os 3 pilares, os diagramas e as evidências reais de código.

---

## Opção B: Publicar o Site Interativo no GitHub Pages (`galshub.github.io`)

Se desejar ter um site de portfólio completo online com domínio gratuito:

```bash
cd /Users/andrecerciari/pessoal/galshub_portfolio

# Criar o repositório para o Pages
gh repo create galshub/galshub.github.io --public --source=. --remote=origin --push
```
O site estará disponível instantaneamente em `https://galshub.github.io`.
