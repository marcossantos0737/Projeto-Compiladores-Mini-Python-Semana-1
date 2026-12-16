# Mini-Python — Projeto de Compiladores

## Sobre o Projeto

A **Mini-Python** é uma linguagem de programação simplificada, baseada na sintaxe da linguagem Python, desenvolvida como parte de um projeto acadêmico da parte de Compiladores.

O objetivo é implementar um compilador capaz de reconhecer e processar algoritmos estruturados básicos, utilizando uma versão reduzida da linguagem Python.

O projeto busca demonstrar as principais etapas do processo de compilação, desde a análise léxica até a geração de código intermediário.

## Integrantes

- Marcos
- Mateus
- Lucas Santos

## Objetivo

Desenvolver um compilador para a Mini-Python, capaz de interpretar um conjunto limitado de instruções e identificar erros sintáticos e semânticos.

## Funcionalidades da Linguagem

A Mini-Python terá suporte aos seguintes recursos:

- **Variáveis:** criação e atribuição de valores.
- **Tipos de dados:** números inteiros, números decimais, textos e booleanos.
- **Entrada de dados:** comando `read()`.
- **Saída de dados:** comando `print()`.
- **Operações aritméticas:** adição, subtração, multiplicação e divisão.
- **Operações relacionais:** maior, menor, igual e diferente.
- **Operações lógicas:** `and`, `or` e `not`.
- **Estruturas condicionais:** `if` e `else`.
- **Estruturas de repetição:** `while`.

## Limitações

Para manter o projeto dentro do escopo definido pelo professor, a Mini-Python não oferecerá suporte a:

- Funções.
- Vetores e matrizes.
- Classes e objetos.
- Ponteiros.
- Alocação dinâmica manual.

## Etapas do Projeto

| Entrega | Descrição | Data |
|---|---|---|
| 1 | Definição da gramática (EBNF) | 16/12/2026 |
| 2 | Analisador léxico (Scanner) | 16/12/2026 |
| 3 | Analisador sintático (Parser) | 23/12/2026 |
| 4 | Analisador semântico | 06/01/2027 |
| 5 | Geração de código intermediário e apresentação | 13/01/2027 |

## Organização do Repositório

```text
Mini-Python/
│
├── README.md
│
├── docs/
│   └── GRAMATICA_MINI_PYTHON.md
│
├── src/
│   └── Código-fonte do compilador
│
└── tests/
    └── Testes unitários
```

## Documentação

A documentação da gramática formal da Mini-Python, desenvolvida utilizando EBNF, está disponível em:

`docs/GRAMATICA_MINI_PYTHON.md`

O documento apresenta as regras sintáticas da linguagem, a precedência dos operadores e exemplos de códigos válidos e inválidos.

## Tecnologias e Ferramentas

- Linguagem de implementação: Python.
- Controle de versão: Git e GitHub.
- Testes unitários: PyTest.

## Considerações Finais

Este projeto tem como finalidade aplicar na prática os conceitos estudados de Compiladores, desenvolvendo uma linguagem simplificada e seu respectivo compilador.

A implementação será realizada gradualmente, seguindo as etapas e os requisitos estabelecidos.
