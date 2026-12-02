# Solar Realms Elite: preservação de um jogo de BBS para DOS

[← Voltar para todos os casos](../../README.pt-BR.md) · Jogos

[English](../solar-realms-elite.md) · [简体中文](../zh-CN/solar-realms-elite.md) · [繁體中文](../zh-TW/solar-realms-elite.md) · [日本語](../ja/solar-realms-elite.md) · [한국어](../ko/solar-realms-elite.md) · [Español](../es/solar-realms-elite.md) · [Français](../fr/solar-realms-elite.md) · [Deutsch](../de/solar-realms-elite.md) · [Português (Brasil)](../pt-BR/solar-realms-elite.md) · [Русский](../ru/solar-realms-elite.md) · [العربية](../ar/solar-realms-elite.md) · [हिन्दी](../hi/solar-realms-elite.md)

Esta edição foi traduzida automaticamente da versão editorial em inglês. As citações originais permanecem no idioma de origem. Quando o texto não estiver claro, consulte o inglês e as fontes vinculadas.

- **Autor / atribuição:** formix
- **Data de revisão da fonte:** 2026-12-02
- **Rever estado:** Fontes revisadas; os testes do autor não são executados de forma independente.
- **Alvo:** Solar Realms Elite 0.994b para DOS

## A questão

Como preservar no Linux um jogo de BBS cujo código-fonte se perdeu?

## O que REA fez

O REA usou seu provedor Ghidra para a análise inicial do SRE.EXE. A exportação completa foi feita diretamente no Ghidra.

## Resultados relatados pelo autor

O mantenedor publicou uma reconstrução em Rust, notas sobre o formato de salvamento e comparações com sessões selecionadas do original no DOSBox.

## Limitações e reivindicações não verificadas

Alguns valores recuperados ainda precisam de confirmação. O mantenedor relata que falta testar uma partida compartilhada de vários dias. O catálogo revisou as fontes públicas.

## O que aprender

Documentar cada regra e conferi-la com arquivos salvos do original.

## Evidência de uso de REA na fonte

A formatação do trecho é simplificada. Leia a fonte original para o contexto completo.

> REA ran the first analysis of `SRE.EXE` through its Ghidra provider

## Fontes originais

- [Fonte primária/evidência fixada](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history)
- [Projeto / demonstração](https://github.com/formix/sre)
- [Fonte adicional 1](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/docs/game/verification.md)
- [Fonte adicional 2](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/TESTING.md)

Resumo editorial independente. O crédito pertence aos autores originais. O software alvo, os instaladores e a saída completa do descompilador não são redistribuídos aqui.

<!-- Gerado a partir de dados de catálogo; edite os arquivos de dados para atualizar esta nota. -->
