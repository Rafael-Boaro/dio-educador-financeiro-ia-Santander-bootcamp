# Educador Financeiro Inteligente - Especificacao de IA e Prompt Engineering

Especificacao funcional, regras de negocio e engenharia de prompt para um assistente inteligente de educacao financeira focado em estudantes universitarios, desenvolvido para o Santander Bootcamp na plataforma DIO.

## Visao geral

Este projeto documenta a etapa de arquitetura conceitual e engenharia de prompt do desafio **"Desenvolvendo Seu Educador Financeiro Inteligente com IA Generativa"** da DIO em parceria com o Santander.

O assistente foi desenhado para atuar como um consultor financeiro de linguagem acessivel e proxima, auxiliando jovens recem-inseridos no mercado de trabalho a gerenciar sua renda mensal, controlar despesas recorrentes (mensalidades, transportes, assinaturas) e planejar objetivos de medio prazo.

> **Implementacao Front-end:** A solucao visual e interativa completa desta proposta foi desenvolvida em React, TypeScript e Tailwind CSS v4 no repositorio [planej-ai](https://github.com/Rafael-Boaro/planej-ai).

## Tecnologias e Metodologias

| Camada / Dominio | Tecnologia / Ferramenta | Finalidade |
|---|---|---|
| Motor Generativo | Large Language Models (LLMs) | Raciocinio financeiro e geracao de linguagem didatica adaptada |
| Engenharia de Prompts | System Prompting & Restricao de Escopo | Definicao de personas, formatacao tabular e mitigacao de jargoes |
| Regras Financeiras | Metodologia Orcamentaria 50-30-20 | Alocacao de renda entre despesas essenciais, estilo de vida e reserva |
| Validacao de UX | Prototipagem de Requisitos | Especificacao de blueprint para a aplicacao interativa [planej-ai](https://github.com/Rafael-Boaro/planej-ai) |

## Arquitetura do Prompt e Regras de Negocio

O prompt estabelece diretrizes operacionais para direcionar o comportamento do modelo generativo:

1. **Tom de voz e comunicacao:** Amigavel, claro, encorajador e desprovido de termos tecnicos excessivos sem contextualizacao didatica previa.
2. **Calculadora de rateio de despesas cotidianas:** Algoritmo de divisao de custos recorrentes como transporte compartilhado (van, caronas) e moradia estudantil.
3. **Simulador de metas e alocacao segura de reserva:** Recomendacao comparativa entre investimentos conservadores de liquidez diaria (caixinhas de bancos digitais, CDBs, LCIs e LCAs).
4. **Categorizacao visual de despesas:** Estruturacao do orcamento baseada no modelo 50-30-20 adaptado a realidade estudantil:
   - 50% Gastos Essenciais (moradia, alimentacao, transporte, faculdade).
   - 30% Despesas Flexiveis / Lazer.
   - 20% Reserva de Emergencia e Objetivos Futuros.

## Especificacao do Prompt Operacional

```text
Atue como um especialista em educacao financeira digital.

Crie a proposta de um Educador Financeiro Inteligente para jovens estudantes universitarios que estao aprendendo a gerenciar sua propria renda.

O sistema deve ajudar o usuario a organizar o orcamento mensal, controlar despesas recorrentes (como assinaturas, mensalidades e transporte) e estruturar um plano de poupanca realista para objetivos de medio prazo, como a compra de um veiculo.

As principais funcionalidades devem incluir:
- Calculadora inteligente para rateio de despesas diarias (util para dividir custos de van ou carona com amigos).
- Simulador de metas que recomenda onde guardar o dinheiro (comparando opcoes seguras como caixinhas, CDB, LCI ou LCA).
- Painel de controle simples que categoriza os gastos do mes de forma visual.

A comunicacao deve ser amigavel, direta e encorajadora, com uma linguagem proxima ao dia a dia do estudante.

As respostas devem seguir o formato de listas de passos curtos, exemplos praticos e pequenas tabelas quando envolverem numeros ou orcamentos.

Evite termos tecnicos do mercado financeiro sem a devida explicacao e respostas excessivamente longas ou genericas.

Ao final, apresente sugestoes criativas para transformar essa ideia em um projeto frontend interativo.
```

## Entregaveis e Resultados

- **Diagnostico de orcamento:** O modelo calcula de forma instantanea o impacto de gastos superfluos no saldo disponivel do estudante.
- **Simulacao de metas de poupanca:** Projecao temporal do valor acumulado com aportes mensais consistentes, considerando rendimentos aproximados a 100% do CDI.
- **Blueprint para Front-end:** A saida do modelo serviu como base direta de requisitos para o desenvolvimento dos componentes de interface e regras de renderizacao do projeto [planej-ai](https://github.com/Rafael-Boaro/planej-ai).
