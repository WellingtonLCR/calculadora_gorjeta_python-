# Calculadora de Gorjeta (Flask)

Guia prático para estudar a avaliação de **Programação para Internet (ILP951)** sem complicação.

Este projeto serve para revisar:
- criação de projeto Python com `venv`
- instalação e uso do Flask
- estrutura padrão de projeto Flask
- templates com Jinja2
- formulário com `POST`
- validação no back-end
- flash messages
- Bootstrap + CSS próprio
- Git e publicação no GitHub

---

## Objetivo da aplicação

A aplicação deve:
- receber o valor da conta
- receber a quantidade de pessoas
- receber o percentual de gorjeta
- calcular gorjeta, total e valor por pessoa
- classificar o pagador:
  - abaixo de `5%`: `Mão de vaca`
  - de `5%` até `15%`: `Legal`
  - acima de `15%`: `Generoso`

---

## Ordem certa para não se perder

Memorize esta sequência:

`pasta -> venv -> Flask -> estrutura -> base.html -> index.html -> rota GET/POST -> validação -> cálculo -> resultado.html -> CSS -> testes -> git/github`

Se fizer nessa ordem, a chance de travar cai bastante.

---

## Comandos essenciais no PowerShell

### Verificar se o Python está instalado

```powershell
python --version
```

### Criar o ambiente virtual

```powershell
python -m venv .venv
```

### Ativar o ambiente virtual

```powershell
.\.venv\Scripts\Activate.ps1
```

Se aparecer `(.venv)` no começo do terminal, deu certo.

### Se o PowerShell bloquear a ativação

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Depois feche e abra o terminal novamente.

### Instalar o Flask

```powershell
python -m pip install Flask
```

### Gerar o arquivo de dependências

```powershell
python -m pip freeze > requirements.txt
```

### Rodar a aplicação

```powershell
python app.py
```

### Desativar o ambiente virtual

```powershell
deactivate
```

---

## O que significa cada coisa

### `cd`

Serve para entrar em uma pasta.

Exemplo:

```powershell
cd C:\Users\Dablio\Desktop\calculadora_gorjeta_python-
cd .\calculadora_gorjeta\
```

### `venv`

É um ambiente virtual. Ele cria um Python separado só para aquele projeto.

Isso evita:
- misturar bibliotecas entre projetos
- instalar Flask no lugar errado
- bagunçar o Python da máquina

### `pip`

É o gerenciador de pacotes do Python. Ele instala bibliotecas, como o Flask.

### `requirements.txt`

Guarda as dependências do projeto para outra pessoa conseguir instalar tudo depois.

---

## Passo a passo completo para a prova

## 1. Criar a pasta do projeto

Escolha um nome simples e claro.

Exemplo:

```text
calculadora_gorjeta
```

Abra essa pasta no VS Code.

---

## 2. Abrir o terminal na pasta certa

Confirme que você está dentro da pasta do projeto antes de criar arquivos.

Se criar o projeto na pasta errada, depois tudo fica confuso.

---

## 3. Criar e ativar o `venv`

Comandos:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

O mais importante aqui é lembrar:
- primeiro cria
- depois ativa
- só depois instala o Flask

---

## 4. Instalar Flask

```powershell
python -m pip install Flask
```

Depois gere o `requirements.txt`:

```powershell
python -m pip freeze > requirements.txt
```

---

## 5. Criar o `.gitignore`

Crie um arquivo chamado `.gitignore` com este conteúdo:

```gitignore
.venv/
venv/
__pycache__/
*.pyc
```

Isso impede que arquivos desnecessários sejam enviados ao GitHub.

---

## 6. Inicializar o Git

```powershell
git init
```

Primeiro commit sugerido:

```powershell
git add .
git commit -m "chore: cria estrutura inicial do projeto"
```

Se ainda não houver quase nada, tudo bem. O importante é mostrar organização.

---

## 7. Criar a estrutura padrão Flask

Estrutura mínima:

```text
calculadora_gorjeta/
  app.py
  requirements.txt
  .gitignore
  templates/
    base.html
    index.html
    resultado.html
  static/
    css/
      styles.css
    js/
```

Se quiser manter pasta vazia no Git, use `.gitkeep`.

---

## 8. Montar o `app.py`

Seu arquivo principal deve:
- importar o Flask
- criar a aplicação
- configurar `SECRET_KEY`
- criar a rota principal
- validar dados
- calcular os resultados
- renderizar templates

Coisas que não podem faltar:

```python
from flask import Flask, flash, redirect, render_template, request, session, url_for

app = Flask(__name__)
app.config["SECRET_KEY"] = "uma-chave-de-estudo"
```

### Por que `SECRET_KEY`?

Porque `flash()` e `session` precisam dela.

Se esquecer isso, pode dar erro mesmo com o resto certo.

---

## 9. Fazer a rota principal com `GET` e `POST`

Exemplo de ideia:

```python
@app.route("/", methods=["GET", "POST"])
```

### `GET`

Serve para abrir a página e mostrar o formulário.

### `POST`

Serve para enviar os dados do formulário para o servidor processar.

Se esquecer `POST`, o formulário não funciona como esperado.

---

## 10. Fazer o template base

O `base.html` deve ter:
- estrutura HTML5 completa
- Bootstrap via CDN
- navbar
- área de conteúdo com bloco Jinja2
- rodapé
- bloco de scripts
- flash messages

Pontos para decorar:
- `{% block content %}{% endblock %}`
- `{{ url_for('static', filename='css/styles.css') }}`
- bloco de mensagens com `get_flashed_messages`

---

## 11. Fazer a página inicial com formulário

O `index.html` deve herdar o `base.html`:

```html
{% extends "base.html" %}
```

O formulário precisa ter:
- `method="post"`
- `label`
- `id`
- `name`
- `placeholder`
- `required`

Campos:
- valor da conta
- quantidade de pessoas
- percentual de gorjeta

### Regra importante

O valor de `name` no HTML deve bater com o nome usado em `request.form.get(...)`.

Exemplo:

```html
<input name="valor_conta" />
```

```python
request.form.get("valor_conta")
```

Se os nomes forem diferentes, o Python não recebe o valor certo.

---

## 12. Validar no servidor

Mesmo usando `required` no HTML, a prova pede validação no back-end.

Valide nesta ordem:

1. Campo vazio
2. Conversão para número
3. Regras de negócio

### Regras da prova

- valor da conta: maior que zero
- quantidade de pessoas: inteiro maior que zero
- percentual de gorjeta: maior ou igual a zero

### O que fazer em caso de erro

- guardar mensagens em uma lista
- usar `flash()` para mostrar cada erro
- renderizar o formulário novamente
- manter os dados já digitados

Isso é um ponto forte da avaliação porque mostra cuidado com a experiência do usuário.

---

## 13. Repreencher o formulário quando der erro

Monte um dicionário com os dados digitados.

Exemplo de ideia:

```python
form_data = {
    "valor_conta": "",
    "quantidade_pessoas": "",
    "percentual_gorjeta": "",
}
```

Depois use os valores no template:

```html
value="{{ form_data.valor_conta }}"
```

Assim o usuário não perde tudo quando digita algo errado.

---

## 14. Fazer os cálculos

Fórmulas:

```text
valor_gorjeta = valor_conta * (percentual / 100)
total = valor_conta + valor_gorjeta
valor_por_pessoa = total / quantidade_pessoas
```

Mostre sempre com duas casas decimais.

Se você usar `Decimal`, melhor ainda para valores monetários.

---

## 15. Fazer a classificação correta

Regra exata:

- `< 5` -> `Mão de vaca`
- `>= 5` e `<= 15` -> `Legal`
- `> 15` -> `Generoso`

Muito cuidado com `5` e `15`.

Na prova:
- `5%` é `Legal`
- `15%` é `Legal`

---

## 16. Decidir como mostrar o resultado

Você pode:
- renderizar direto na mesma rota
- ou usar outra rota de resultado

Seu projeto atual usa uma solução boa:
- calcula no `POST`
- salva o resultado na `session`
- redireciona para `/resultado`

Isso segue o padrão `PRG`:

`Post -> Redirect -> Get`

Vantagem:
- evita reenviar formulário ao atualizar a página

---

## 17. Criar a página de resultado

O `resultado.html` deve mostrar:
- valor da gorjeta
- total com gorjeta
- valor por pessoa
- classificação

Use Bootstrap para organizar:
- cards
- badge
- alert
- grid

Também coloque um botão para voltar e fazer novo cálculo.

---

## 18. Criar o CSS personalizado

A prova pede CSS próprio além do Bootstrap.

No mínimo, faça:
- um estilo para a navbar
- um estilo para o rodapé
- um estilo diferente para cada classificação

Exemplo de categorias:
- `.mao-de-vaca`
- `.legal`
- `.generoso`

Lembre de carregar o CSS depois do Bootstrap.

---

## 19. Testar antes de entregar

Teste estes casos:

### Caso válido

```text
Conta: 100
Pessoas: 2
Gorjeta: 10
```

Resultado esperado:
- gorjeta: `10.00`
- total: `110.00`
- por pessoa: `55.00`
- classificação: `Legal`

### Outros testes obrigatórios

- percentual abaixo de `5`
- percentual entre `5` e `15`
- percentual acima de `15`
- campo vazio
- texto no lugar de número
- pessoas igual a `0`
- pessoas negativa
- tela menor para conferir responsividade

---

## 20. Publicar no GitHub

Checklist:
- confirmar `.gitignore`
- confirmar `requirements.txt`
- fazer commits por etapa
- criar repositório remoto
- conectar remoto
- enviar com `git push`

Comandos comuns:

```powershell
git add .
git commit -m "feat: adiciona calculadora de gorjeta"
git branch -M main
git remote add origin URL_DO_REPOSITORIO
git push -u origin main
```

---

## Arquivos mais importantes deste projeto

- `app.py`: lógica principal da aplicação
- `templates/base.html`: estrutura base com Bootstrap
- `templates/index.html`: formulário
- `templates/resultado.html`: exibição dos resultados
- `static/css/styles.css`: personalização visual
- `requirements.txt`: dependências
- `.gitignore`: arquivos que não devem ir para o GitHub

---

## O que fazer na prova

- criar o projeto com calma
- ativar o `venv` antes de instalar qualquer coisa
- montar a estrutura primeiro
- fazer a base HTML antes do formulário
- validar no back-end
- usar `flash` para mensagens
- testar um caso válido antes de testar erros
- fazer commits pequenos se o professor observar versionamento

---

## O que não fazer na prova

- não instalar Flask sem ativar o `venv`
- não esquecer o `name` dos inputs
- não esquecer `method="post"` no formulário
- não esquecer `methods=["GET", "POST"]` na rota
- não confiar só no `required` do HTML
- não esquecer `SECRET_KEY` se usar `flash` ou `session`
- não enviar `.venv` para o GitHub
- não fazer tudo de uma vez sem testar
- não errar os limites de `5%` e `15%`

---

## Erros comuns e como resolver rápido

### O CSS não aparece

Verifique:

```html
<link rel="stylesheet" href="{{ url_for('static', filename='css/styles.css') }}">
```

### O formulário não envia

Verifique:
- se existe `method="post"` no `<form>`
- se a rota aceita `POST`

### O valor chega vazio no Python

Verifique se o `name` do input está correto.

### Flash message não aparece

Verifique:
- `SECRET_KEY`
- bloco de flash no `base.html`

### Template não carrega

Verifique se o arquivo está dentro da pasta `templates/`.

---

## Checklist final de autoavaliação

- [ ] criei e ativei o `venv`
- [ ] instalei Flask
- [ ] gerei `requirements.txt`
- [ ] criei `.gitignore`
- [ ] organizei `templates/` e `static/`
- [ ] fiz `base.html`
- [ ] fiz o formulário em `index.html`
- [ ] usei `POST`
- [ ] validei os três campos no servidor
- [ ] mantive os dados digitados em caso de erro
- [ ] calculei gorjeta, total e valor por pessoa
- [ ] classifiquei corretamente
- [ ] estilizei com Bootstrap
- [ ] adicionei CSS próprio
- [ ] testei casos válidos e inválidos
- [ ] conferi se `.venv` não foi para o GitHub

---

## Cálculos de referência

| Conta | Pessoas | Gorjeta (%) | Valor Gorjeta | Total | Por Pessoa | Classificação |
|---|---:|---:|---:|---:|---:|---|
| 100,00 | 2 | 10 | 10,00 | 110,00 | 55,00 | Legal |
| 200,00 | 4 | 3 | 6,00 | 206,00 | 51,50 | Mão de vaca |
| 150,00 | 3 | 20 | 30,00 | 180,00 | 60,00 | Generoso |
| 80,00 | 1 | 5 | 4,00 | 84,00 | 84,00 | Legal |
| 300,00 | 5 | 15 | 45,00 | 345,00 | 69,00 | Legal |

---

## Resumo de 30 segundos antes da prova

Se bater nervosismo, pense assim:

1. criar pasta e abrir no VS Code
2. criar e ativar `.venv`
3. instalar Flask
4. criar estrutura Flask
5. fazer `base.html`
6. fazer formulário
7. fazer rota com `GET` e `POST`
8. validar
9. calcular
10. mostrar resultado
11. testar
12. GitHub

Se quiser, a próxima melhoria útil é montar um arquivo separado com uma **cola ultra rápida de prova**, em uma página só, com comandos e estrutura mínima para você bater o olho em menos de 1 minuto.
