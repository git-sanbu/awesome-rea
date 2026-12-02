# chkntfs: verificando o comportamento de reparos do NTFS no Linux

[← Voltar para todos os casos](../../README.pt-BR.md) · Aplicativos

[English](../chkntfs.md) · [简体中文](../zh-CN/chkntfs.md) · [繁體中文](../zh-TW/chkntfs.md) · [日本語](../ja/chkntfs.md) · [한국어](../ko/chkntfs.md) · [Español](../es/chkntfs.md) · [Français](../fr/chkntfs.md) · [Deutsch](../de/chkntfs.md) · [Português (Brasil)](../pt-BR/chkntfs.md) · [Русский](../ru/chkntfs.md) · [العربية](../ar/chkntfs.md) · [हिन्दी](../hi/chkntfs.md)

Esta edição foi traduzida automaticamente da versão editorial em inglês. As citações originais permanecem no idioma de origem. Quando o texto não estiver claro, consulte o inglês e as fontes vinculadas.

- **Autor / atribuição:** aperkins81
- **Data de revisão da fonte:** 2026-12-02
- **Rever estado:** Fontes revisadas; os testes do autor não são executados de forma independente.
- **Alvo:** ntfsfix e libntfs-3g.so.91

## A questão

Como um verificador NTFS para Linux pode confirmar o comportamento dos reparos?

## O que REA fez

O autor usou REA 6.10.1 e Ghidra para estudar os sinalizadores de volume e a reinicialização do diário na biblioteca instalada. Depois, comparou as conclusões com o código-fonte original.

## Resultados relatados pelo autor

O autor publicou um verificador em Rust com diagnósticos em modo somente leitura e relatou a validação em imagens de teste.

## Limitações e reivindicações não verificadas

Os resultados se limitam à compilação examinada e aos cenários de teste publicados. O catálogo revisou as fontes públicas.

## O que aprender

Comparar a implementação instalada com o código-fonte original e validar reparos em imagens de teste.

## Evidência de uso de REA na fonte

A formatação do trecho é simplificada. Leia a fonte original para o contexto completo.

> REA (github.com/morluto/rea) + Ghidra decompiled
`ntfs_volume_write_flags` and `ntfs_logfile_reset` from the installed
`libntfs-3g.so.91`

## Fontes originais

- [Fonte primária/evidência fixada](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy)
- [Projeto / demonstração](https://github.com/aperkins81/chkntfs)
- [Fonte adicional 1](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/docs/rea-findings.md)
- [Fonte adicional 2](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#build-and-test)

Resumo editorial independente. O crédito pertence aos autores originais. O software alvo, os instaladores e a saída completa do descompilador não são redistribuídos aqui.

<!-- Gerado a partir de dados de catálogo; edite os arquivos de dados para atualizar esta nota. -->
