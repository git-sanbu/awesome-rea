# crashlens lê registros de falhas no Linux com o REA

[← Voltar para todos os casos](../../README.pt-BR.md) · Ferramentas e integrações

[English](../crashlens.md) · [简体中文](../zh-CN/crashlens.md) · [繁體中文](../zh-TW/crashlens.md) · [日本語](../ja/crashlens.md) · [한국어](../ko/crashlens.md) · [Español](../es/crashlens.md) · [Français](../fr/crashlens.md) · [Deutsch](../de/crashlens.md) · [Português (Brasil)](../pt-BR/crashlens.md) · [Русский](../ru/crashlens.md) · [العربية](../ar/crashlens.md) · [हिन्दी](../hi/crashlens.md)

Esta edição foi traduzida automaticamente da versão editorial em inglês. As citações originais permanecem no idioma de origem. Quando o texto não estiver claro, consulte o inglês e as fontes vinculadas.

- **Autor / atribuição:** mingleiw
- **Data de revisão da fonte:** 2026-12-07
- **Rever estado:** Fontes revisadas; os testes do autor não são executados de forma independente.
- **Alvo:** Despejos de memória do Linux e executáveis correspondentes

## A questão

Como gerar um relatório com evidências rastreáveis a partir de uma falha registrada?

## O que REA fez

A CLI chama o REA para ler os dados da falha e a estrutura do binário.

## Resultados relatados pelo autor

O autor publicou um relatório de exemplo sobre uma falha nativa que distingue observações, cálculos e hipóteses.

## Limitações e reivindicações não verificadas

O exemplo cobre uma falha específica. O catálogo conferiu o código-fonte e o relatório.

## O que aprender

Vincular o diagnóstico às evidências registradas e sinalizar as hipóteses.

## Evidência de uso de REA na fonte

A formatação do trecho é simplificada. Leia a fonte original para o contexto completo.

> crashlens is built on [REA](https://github.com/morluto/rea)

## Fontes originais

- [Fonte primária/evidência fixada](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#how-it-works)
- [Projeto / demonstração](https://github.com/mingleiw/crashlens)
- [Fonte adicional 1](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/src/rea.ts#L167-L183)
- [Fonte adicional 2](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#whats-in-a-report)
- [Fonte adicional 3](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/docs/images/report.png)

Resumo editorial independente. O crédito pertence aos autores originais. O software alvo, os instaladores e a saída completa do descompilador não são redistribuídos aqui.

<!-- Gerado a partir de dados de catálogo; edite os arquivos de dados para atualizar esta nota. -->
