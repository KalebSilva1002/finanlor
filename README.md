# FinanLor

O FinanLor é a fintech que estou criando no curso da FIAP. A ideia é ser um app simples para a pessoa organizar o dinheiro dela: ver o saldo, as receitas, as despesas e para onde o dinheiro está indo no mês.

Este repositório é a parte do front-end do projeto. Por enquanto tem a **tela Home (Dashboard)**, feita a partir do protótipo que eu fiz no Figma.

## O que tem na tela

- Header fixo com o logo, o seletor de mês, a barra de pesquisa, as notificações e o perfil
- Cards com o saldo atual, as receitas do mês, as despesas do mês e o resultado do mês
- Gráfico de barras com as receitas e despesas dos últimos 6 meses
- Gráfico de rosca com as despesas separadas por categoria
- Tabela com as últimas movimentações
- Ações rápidas para adicionar receita ou despesa
- Dica do dia
- Categorias em foco
- Dock no rodapé para navegar entre as telas

A página é responsiva e funciona no celular, no tablet e no computador.

## Tecnologias

- HTML
- CSS
- Tailwind CSS (pelo CDN)

Não usei JavaScript, é só HTML e CSS.

## Como abrir

É só abrir o arquivo `pages/telaHome.html` no navegador.

Precisa estar com internet, porque o Tailwind e a fonte (Nunito Sans) são carregados online.

## Estrutura das pastas

```
finanlor_project/
├── img/          -> logo e ícones
├── pages/        -> telaHome.html
└── styles/
    ├── styles.css    -> fonte e variáveis de cores
    └── telaHome.css  -> estilo da tela home
```

## Autor

**Kaleb Bastos Braz da Silva**
Turma 1TDSOT - FIAP
