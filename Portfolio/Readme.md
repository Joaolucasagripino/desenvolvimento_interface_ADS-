# Portfólio pessoal de João Lucas Agripino

Portfólio demonstrativo desenvolvido para apresentar projetos nas áreas de desenvolvimento web, análise de dados e automação.

## Sobre o projeto

A página apresenta a apresentação profissional de João Lucas, estudante de Análise e Desenvolvimento de Sistemas, e uma lista de projetos organizada em cartões responsivos.

Os visitantes podem:

- Buscar projetos por nome, categoria, descrição ou tecnologias;
- Filtrar os projetos por categoria;
- Limpar os filtros aplicados;
- Visualizar o número de projetos encontrados;
- Consultar o conteúdo em diferentes tamanhos de tela.

## Tecnologias utilizadas

- HTML5 para estrutura semântica;
- CSS3 para identidade visual e responsividade;
- Bootstrap 5.3 para a grade e componentes de formulário;
- Vue.js 3 para estado, filtragem e renderização dinâmica;
- JavaScript para normalização dos termos de busca.

## Projetos apresentados

| Projeto | Categoria | Tecnologias |
|---|---|---|
| Calculadora de Média | Web | HTML · Bootstrap · Vue |
| Painel de evasão | Dados | Python · Pandas · Plotly |
| Organizador de acervo | Automação | Python · CSV |
| Vitrine de projetos | Web | HTML · CSS · JavaScript |
| Análise de atendimentos | Dados | Python · Pandas |
| Relatório semanal | Automação | Python · OpenPyXL |

## Funcionalidades

- Busca textual sem distinção entre maiúsculas e minúsculas;
- Busca sem considerar acentuação;
- Filtro combinado por texto e categoria;
- Estado vazio com mensagem de nenhum projeto encontrado;
- Botão para limpar os dois filtros;
- Atualização dinâmica da interface com propriedades computadas do Vue;

## Estrutura

```text
Portfolio/
├── Readme.md
index.html
```

## Como executar

Como o projeto utiliza HTML, CSS e JavaScript diretamente no navegador, não é necessário instalar dependências.

1. Faça o download ou clone deste repositório.
2. Abra o arquivo `index.html` em um navegador.

Também é possível iniciar um servidor local na raiz do projeto:

```bash
python -m http.server 5500
```

Depois, acesse `http://localhost:5500`.

## Responsividade e acessibilidade

- O layout utiliza classes responsivas do Bootstrap para adaptar os cartões em telas pequenas, médias e grandes;
- As áreas principais usam elementos semânticos como `header`, `main`, `section` e `footer`;
- Os controles possuem rótulos associados por meio dos atributos `for` e `id`;
- O status da busca utiliza `role="status"` para anunciar mudanças na quantidade de resultados;
- Um indicador de foco visível é aplicado aos elementos interativos;

## Autores

João Lucas Agripino

## Licença

Este projeto foi desenvolvido como demonstração acadêmica.
