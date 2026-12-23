# Velocidade do dinossauro na versão web

[← Voltar para todos os casos](../../README.pt-BR.md) · Vitrines oficiais

[English](../dino-speed.md) · [简体中文](../zh-CN/dino-speed.md) · [繁體中文](../zh-TW/dino-speed.md) · [日本語](../ja/dino-speed.md) · [한국어](../ko/dino-speed.md) · [Español](../es/dino-speed.md) · [Français](../fr/dino-speed.md) · [Deutsch](../de/dino-speed.md) · [Português (Brasil)](../pt-BR/dino-speed.md) · [Русский](../ru/dino-speed.md) · [العربية](../ar/dino-speed.md) · [हिन्दी](../hi/dino-speed.md)

Esta edição foi traduzida automaticamente da versão editorial em inglês. As citações originais permanecem no idioma de origem. Quando o texto não estiver claro, consulte o inglês e as fontes vinculadas.

- **Autor / atribuição:** REA (morluto/rea)
- **Data de revisão da fonte:** 2026-12-23
- **Rever estado:** Fontes revisadas; os testes do autor não são executados de forma independente.
- **Alvo:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## A questão

A velocidade pode passar de 13?

## O que REA fez

O REA 4.1.0 leu index.js na página HTTP em execução.

## Resultados relatados pelo autor

A velocidade começa em 6. Sem colisão, cada atualização soma 0,001 se a velocidade estiver abaixo de 13. Uma medição separada com Playwright registrou cerca de 13,001 após 10.000 atualizações.

## Limitações e reivindicações não verificadas

A reconstrução abrange apenas a regra de velocidade da versão web de wayou. O estudo excluiu chrome://dino/.

## O que aprender

Confira se a comparação ocorre antes do incremento.

## Evidência de uso de REA na fonte

A formatação do trecho é simplificada. Leia a fonte original para o contexto completo.

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## Fontes originais

- [Fonte primária/evidência fixada](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [Projeto / demonstração](https://rea.tools/examples/dino-lab/)
- [Fonte adicional 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [Fonte adicional 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

Resumo editorial independente. O crédito pertence aos autores originais. O software alvo, os instaladores e a saída completa do descompilador não são redistribuídos aqui.

<!-- Gerado a partir de dados de catálogo; edite os arquivos de dados para atualizar esta nota. -->
