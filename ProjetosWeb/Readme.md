# Projetos Web

Esta pasta reúne as práticas de HTML, CSS e JavaScript desenvolvidas na disciplina **Desenvolvimento de Interface**.

## Projetos

### MinhaPrimeiraPagina

Página HTML inicial criada como exercício de estrutura básica da web.

Arquivos principais:

- `index.html` — estrutura da página;
- `style.css` — estilos;
- `script.js` — comportamento JavaScript;
- `cage.jpg` — imagem utilizada na página.

### Aula 01 — JavaScript

Introdução prática à linguagem JavaScript e integração com páginas HTML.

Conteúdo encontrado nesta pasta:

- scripts básicos executados no console;
- laboratório de cálculo com dois números;
- laboratório de verificação de média de notas;
- captura de telas dos exercícios.

Pastas:

- `lab01_aula01` — primeiro laboratório;
- `lab02-aula01` — laboratório integrado;
- `lab03-aula01` — calculadora de média;
- `script` — exemplo de HTML com JavaScript.

### Aula 02 — JavaScript

Prática de leitura de dados, validação e estruturas condicionais.

O laboratório `lab01_aula02` apresenta um **verificador de idade**:

- impede idade vazia;
- aceita somente números inteiros entre 0 e 120;
- informa se a pessoa é menor ou maior de idade.

Também existe o laboratório `lab02-aula02`, com arquivos HTML, JavaScript e evidência visual da atividade.

### Aula 03 — JavaScript

Aplicação para cálculo e classificação da média de um estudante.

Arquivos:

- `index.html` — formulário com nome e três notas;
- `style.css` — apresentação da interface;
- `script.js` — leitura, validação, cálculo e classificação;
- `registro-de-teste.md` — tabela de casos de teste;
- `verificacao1.png` e `verificacao2.png` — evidências.

A classificação segue os seguintes critérios:

| Média | Situação |
|---:|---|
| Maior ou igual a 7 | Aprovado |
| Maior ou igual a 5 | Recuperação |
| Menor que 5 | Reprovado |

A aplicação valida campos vazios e impede notas menores que 0 ou maiores que 10.

## Como executar

Selecione uma pasta que contenha um arquivo `index.html` e abra-o em um navegador moderno.

```bash
# Exemplo no Windows
start index.html
```

Também é possível usar a extensão Live Server no VS Code.
