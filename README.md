# Educador Financeiro Inteligente - Especificação de IA e Engenharia de Prompt

Especificação funcional e engenharia de prompt para um assistente de educação financeira voltado a estudantes universitários, desenvolvida para o desafio do Santander Bootcamp na plataforma DIO.

> **Escopo do repositório:** Este repositório é exclusivamente documental (contém apenas este `README.md`, sem código executável). A interface web prototipada a partir desta proposta está no repositório [planej-ai](https://github.com/Rafael-Boaro/planej-ai), construído em React, TypeScript e Tailwind CSS 4 (com serviço de insights simulado localmente).

## Contexto e Problema

Estudantes universitários que começam a administrar a própria renda lidam com receitas enxutas, custos recorrentes (mensalidades, transporte compartilhado, assinaturas) e dificuldade para poupar para metas de médio prazo. Conteúdos financeiros tradicionais costumam usar jargão excessivo e ficar distantes da rotina estudantil.

Este documento registra o prompt criado no desafio **"Desenvolvendo Seu Educador Financeiro Inteligente com IA Generativa"** (Santander Bootcamp / DIO) para especificar o comportamento, o tom de voz e as funcionalidades de um educador financeiro acessível.

## Solução Proposta

```text
Necessidade do desafio (público universitário + restrições de linguagem e escopo)
  -> Prompt funcional estruturado (persona + 3 funcionalidades + regras de formato)
  -> Saída conceitual do LLM (proposta de produto e sugestões de interface)
  -> Prototipagem front-end em React no repositório planej-ai
```

## Problemas Resolvidos e Desafios Técnicos

| Problema ou Desafio | Solução Adotada no Prompt | Resultado / Benefício |
|---|---|---|
| Linguagem financeira técnica demais para iniciantes | Instrução explícita para evitar termos técnicos sem explicação e adotar tom amigável e direto | Recomendações compreensíveis para estudantes |
| Respostas longas e genéricas sem aplicação prática | Exigência de listas de passos curtos, exemplos práticos e pequenas tabelas para orçamentos | Formato objetivo e fácil de consultar |
| Falta de ponte entre ideação e desenvolvimento web | Inclusão de etapa final pedindo sugestões para transformar a proposta em um front-end interativo | Origem direta dos requisitos prototipados em `planej-ai` |

## Diretrizes Cobertas pelo Prompt

O prompt literal abaixo direciona o modelo em quatro pontos:

1. **Tom de voz e formato:** comunicação amigável, direta e encorajadora, com passos curtos, exemplos práticos e pequenas tabelas para números e orçamentos, sem jargão financeiro sem explicação.
2. **Calculadora de rateio de despesas diárias:** apoio para dividir custos compartilhados entre estudantes (como van ou carona).
3. **Simulador de metas e opções conservadoras:** comparação didática entre alternativas como caixinhas de bancos digitais, CDB, LCI e LCA para metas de médio prazo (por exemplo, compra de um veículo).
4. **Painel simples de categorização de gastos:** organização visual das despesas recorrentes do mês e sugestões de conversão para um projeto front-end interativo.

## Especificação do Prompt Operacional

```text
Atue como um especialista em educação financeira digital.

Crie a proposta de um Educador Financeiro Inteligente para jovens estudantes universitários que estão aprendendo a gerenciar sua própria renda.

O sistema deve ajudar o usuário a organizar o orçamento mensal, controlar despesas recorrentes (como assinaturas, mensalidades e transporte) e estruturar um plano de poupança realista para objetivos de médio prazo, como a compra de um veículo.

As principais funcionalidades devem incluir:
- Calculadora inteligente para rateio de despesas diárias (útil para dividir custos de van ou carona com amigos).
- Simulador de metas que recomenda onde guardar o dinheiro (comparando opções seguras como caixinhas, CDB, LCI ou LCA).
- Painel de controle simples que categoriza os gastos do mês de forma visual.

A comunicação deve ser amigável, direta e encorajadora, com uma linguagem próxima ao dia a dia do estudante.

As respostas devem seguir o formato de listas de passos curtos, exemplos práticos e pequenas tabelas quando envolverem números ou orçamentos.

Evite termos técnicos do mercado financeiro sem a devida explicação e respostas excessivamente longas ou genéricas.

Ao final, apresente sugestões criativas para transformar essa ideia em um projeto frontend interativo.
```

## Arquitetura e Tecnologias

| Camada | Tecnologia / Conceito | Papel na Solução |
|---|---|---|
| Motor generativo | Large Language Models (LLMs) | Geração da proposta funcional e sugestões de interface |
| Engenharia de prompts | Definição de persona, restrição de linguagem e formato de saída | Controle do tom didático e da estrutura das respostas |
| Implementação derivada | React 19, TypeScript, Vite, Tailwind CSS 4 | Protótipo front-end desenvolvido no repositório [planej-ai](https://github.com/Rafael-Boaro/planej-ai) |

## Como Utilizar

1. Copie o bloco da seção **Especificação do Prompt Operacional**.
2. Envie o prompt no modelo de linguagem de sua preferência (ChatGPT, Gemini ou Claude) para obter a proposta estruturada ou adaptá-la a outro perfil de estudante.
3. Para consultar o protótipo de interface construído a partir desta especificação, acesse [Rafael-Boaro/planej-ai](https://github.com/Rafael-Boaro/planej-ai).

## Resultados e Limitações Conhecidas

- **Resultados verificados:** especificação de prompt consolidada e utilizada como ponto de partida conceitual para a prototipagem da interface em [planej-ai](https://github.com/Rafael-Boaro/planej-ai) (onde regras como limite de 50% para gastos fixos e referência a reserva de 100% do CDI foram incorporadas nos cartões de insights simulados).
- **Limitações conhecidas:**
  - Repositório exclusivamente documental: não contém código-fonte, integração com API de LLM nem registro literal de uma resposta gerada pelo modelo.
  - O protótipo derivado (`planej-ai`) atualmente simula a geração de insights localmente, sem chamada real à API do Gemini.
