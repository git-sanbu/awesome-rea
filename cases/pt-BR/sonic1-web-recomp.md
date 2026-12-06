# O port de Sonic 1 para navegador documenta um teste de conexão do REA

[← Voltar para todos os casos](../../README.pt-BR.md) · Jogos

[English](../sonic1-web-recomp.md) · [简体中文](../zh-CN/sonic1-web-recomp.md) · [繁體中文](../zh-TW/sonic1-web-recomp.md) · [日本語](../ja/sonic1-web-recomp.md) · [한국어](../ko/sonic1-web-recomp.md) · [Español](../es/sonic1-web-recomp.md) · [Français](../fr/sonic1-web-recomp.md) · [Deutsch](../de/sonic1-web-recomp.md) · [Português (Brasil)](../pt-BR/sonic1-web-recomp.md) · [Русский](../ru/sonic1-web-recomp.md) · [العربية](../ar/sonic1-web-recomp.md) · [हिन्दी](../hi/sonic1-web-recomp.md)

Esta edição foi traduzida automaticamente da versão editorial em inglês. As citações originais permanecem no idioma de origem. Quando o texto não estiver claro, consulte o inglês e as fontes vinculadas.

- **Autor / atribuição:** lochesystem
- **Data de revisão da fonte:** 2026-12-06
- **Rever estado:** Fontes revisadas; os testes do autor não são executados de forma independente.
- **Alvo:** Sonic the Hedgehog para Mega Drive e Genesis

## A questão

O REA consegue se conectar ao Ghidra em um port de Sonic 1 para navegador?

## O que REA fez

O autor testou o REA 7.0.0. A verificação MCP encontrou as 274 ferramentas esperadas. O sistema negou a criação do socket Unix local da ponte com o Ghidra.

## Resultados relatados pelo autor

O projeto publica os resultados da verificação e um protótipo para navegador. O autor inspecionou a ROM diretamente no Ghidra e comparou algumas rotinas com o Unicorn.

## Limitações e reivindicações não verificadas

A conexão nativa do REA falhou no ambiente de teste. As comparações cobrem algumas rotinas. O catálogo analisou as evidências publicadas.

## O que aprender

Registrar separadamente a disponibilidade do MCP, o resultado da conexão nativa e a validação das rotinas.

## Evidência de uso de REA na fonte

A formatação do trecho é simplificada. Leia a fonte original para o contexto completo.

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## Fontes originais

- [Fonte primária/evidência fixada](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [Projeto / demonstração](https://github.com/lochesystem/sonic1-web-recomp)
- [Fonte adicional 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [Fonte adicional 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [Fonte adicional 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

Resumo editorial independente. O crédito pertence aos autores originais. O software alvo, os instaladores e a saída completa do descompilador não são redistribuídos aqui.

<!-- Gerado a partir de dados de catálogo; edite os arquivos de dados para atualizar esta nota. -->
