# Porcentagens na Calculadora do Windows

[← Voltar para todos os casos](../../README.pt-BR.md) · Vitrines oficiais

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

Esta edição foi traduzida automaticamente da versão editorial em inglês. As citações originais permanecem no idioma de origem. Quando o texto não estiver claro, consulte o inglês e as fontes vinculadas.

- **Autor / atribuição:** REA (morluto/rea)
- **Data de revisão da fonte:** 2026-12-23
- **Rever estado:** Fontes revisadas; os testes do autor não são executados de forma independente.
- **Alvo:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## A questão

Por que o cálculo de % depende do operador?

## O que REA fez

Um analista localizou a função e o REA 4.1.0 forneceu instruções e pseudocódigo.

## Resultados relatados pelo autor

Multiplicação e divisão usam x/100. A soma usa x% do valor anterior. Os testes da Microsoft esperam 6 × 6% = 0,36 e 50 + 20% = 60.

## Limitações e reivindicações não verificadas

O commit da compilação é desconhecido. Os testes foram apenas lidos e a entrada pela interface gráfica ficou sem confirmação.

## O que aprender

Confira os IDs dos operadores no código-fonte.

## Evidência de uso de REA na fonte

A formatação do trecho é simplificada. Leia a fonte original para o contexto completo.

> REA supplied pseudocode, original instructions, calls and references.

## Fontes originais

- [Fonte primária/evidência fixada](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [Projeto / demonstração](https://rea.tools/)
- [Fonte adicional 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [Fonte adicional 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [Fonte adicional 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

Resumo editorial independente. O crédito pertence aos autores originais. O software alvo, os instaladores e a saída completa do descompilador não são redistribuídos aqui.

<!-- Gerado a partir de dados de catálogo; edite os arquivos de dados para atualizar esta nota. -->
