# SmashSet Forever: preservação de um jogo gratuito japonês e seus arquivos salvos

[← Voltar para todos os casos](../../README.pt-BR.md) · Jogos

[English](../smashset-forever.md) · [简体中文](../zh-CN/smashset-forever.md) · [繁體中文](../zh-TW/smashset-forever.md) · [日本語](../ja/smashset-forever.md) · [한국어](../ko/smashset-forever.md) · [Español](../es/smashset-forever.md) · [Français](../fr/smashset-forever.md) · [Deutsch](../de/smashset-forever.md) · [Português (Brasil)](../pt-BR/smashset-forever.md) · [Русский](../ru/smashset-forever.md) · [العربية](../ar/smashset-forever.md) · [हिन्दी](../hi/smashset-forever.md)

Esta edição foi traduzida automaticamente da versão editorial em inglês. As citações originais permanecem no idioma de origem. Quando o texto não estiver claro, consulte o inglês e as fontes vinculadas.

- **Autor / atribuição:** VFansss
- **Data de revisão da fonte:** 2026-12-01
- **Rever estado:** Fontes revisadas; os testes do autor não são executados de forma independente.
- **Alvo:** SmashSet v2.3, um jogo gratuito japonês para Windows

## A questão

Como rodar o jogo em plataformas atuais e manter o formato original dos arquivos salvos?

## O que REA fez

A equipe usou REA e Ghidra para estudar SmashSet.exe e documentar a temporização, os controles e os modos de jogo.

## Resultados relatados pelo autor

O projeto publica um motor em C++20/SDL3 e documenta o formato original dos arquivos salvos. A versão v1.1.0 oferece pacotes para Windows, macOS e Android. As novas configurações ficam em Forever.dat.

## Limitações e reivindicações não verificadas

Os pacotes exigem os recursos do jogo original. A fonte credita as duas ferramentas em conjunto. A revisão se limitou às fontes públicas, sem executar os pacotes ou testar a compatibilidade dos arquivos salvos.

## O que aprender

Documentar o comportamento e o formato de salvamento originais e guardar as novas configurações separadamente.

## Evidência de uso de REA na fonte

A formatação do trecho é simplificada. Leia a fonte original para o contexto completo.

> used, alongside Ghidra, to study `SmashSet.exe` and write the behavioral specifications

## Fontes originais

- [Fonte primária/evidência fixada](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools)
- [Projeto / demonstração](https://github.com/VFansss/smashset-forever)
- [Fonte adicional 1](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/re/README.md)
- [Fonte adicional 2](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/SAVEDATA.md)
- [Fonte adicional 3](https://github.com/VFansss/smashset-forever/releases/tag/v1.1.0)

Resumo editorial independente. O crédito pertence aos autores originais. O software alvo, os instaladores e a saída completa do descompilador não são redistribuídos aqui.

<!-- Gerado a partir de dados de catálogo; edite os arquivos de dados para atualizar esta nota. -->
