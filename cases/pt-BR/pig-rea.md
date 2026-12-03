# pig-rea: um ambiente do REA com versão fixa para o PiG

[← Voltar para todos os casos](../../README.pt-BR.md) · Ferramentas e integrações

[English](../pig-rea.md) · [简体中文](../zh-CN/pig-rea.md) · [繁體中文](../zh-TW/pig-rea.md) · [日本語](../ja/pig-rea.md) · [한국어](../ko/pig-rea.md) · [Español](../es/pig-rea.md) · [Français](../fr/pig-rea.md) · [Deutsch](../de/pig-rea.md) · [Português (Brasil)](../pt-BR/pig-rea.md) · [Русский](../ru/pig-rea.md) · [العربية](../ar/pig-rea.md) · [हिन्दी](../hi/pig-rea.md)

Esta edição foi traduzida automaticamente da versão editorial em inglês. As citações originais permanecem no idioma de origem. Quando o texto não estiver claro, consulte o inglês e as fontes vinculadas.

- **Autor / atribuição:** Pi-in-Go
- **Data de revisão da fonte:** 2026-12-03
- **Rever estado:** Fontes revisadas; os testes do autor não são executados de forma independente.
- **Alvo:** PiG com REA 6.8.0 e uma versão fixa do Node.js

## A questão

Como manter a mesma versão do ambiente do REA em uma integração local?

## O que REA fez

A extensão em Go extrai o ambiente incorporado e registra o servidor MCP local do REA.

## Resultados relatados pelo autor

O projeto publica a extensão e um painel que mostra os resultados das ferramentas. Um teste de integração usa um modelo simulado por script para verificar se o REA responde a uma consulta de estado da sessão.

## Limitações e reivindicações não verificadas

O teste verifica a conexão sem abrir um alvo de análise. O catálogo revisou o código-fonte e as definições dos testes.

## O que aprender

Fixar as versões das dependências e exibir a versão em uso e os resultados das chamadas.

## Evidência de uso de REA na fonte

A formatação do trecho é simplificada. Leia a fonte original para o contexto completo.

> m.err = ext.RegisterMcpServer(serverName, m.serverConfig())

## Fontes originais

- [Fonte primária/evidência fixada](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go)
- [Projeto / demonstração](https://github.com/Pi-in-Go/pig-rea)
- [Fonte adicional 1](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea-dashboard/README.md)
- [Fonte adicional 2](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/tests/harness.test.mjs#L91-L115)
- [Fonte adicional 3](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/rea.lock.json)

Resumo editorial independente. O crédito pertence aos autores originais. O software alvo, os instaladores e a saída completa do descompilador não são redistribuídos aqui.

<!-- Gerado a partir de dados de catálogo; edite os arquivos de dados para atualizar esta nota. -->
