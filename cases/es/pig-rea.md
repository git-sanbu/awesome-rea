# pig-rea: un entorno de REA con versión fija para PiG

[← Volver a todos los casos](../../README.es.md) · Herramientas e integraciones

[English](../pig-rea.md) · [简体中文](../zh-CN/pig-rea.md) · [繁體中文](../zh-TW/pig-rea.md) · [日本語](../ja/pig-rea.md) · [한국어](../ko/pig-rea.md) · [Español](../es/pig-rea.md) · [Français](../fr/pig-rea.md) · [Deutsch](../de/pig-rea.md) · [Português (Brasil)](../pt-BR/pig-rea.md) · [Русский](../ru/pig-rea.md) · [العربية](../ar/pig-rea.md) · [हिन्दी](../hi/pig-rea.md)

Esta edición está traducida automáticamente de la versión editorial en inglés. Las citas originales permanecen en su idioma de origen. Cuando la redacción no esté clara, consulte el inglés y las fuentes vinculadas.

- **Autor / atribución:** Pi-in-Go
- **Fecha de revisión de la fuente:** 2026-12-03
- **Estado de revisión:** Fuentes revisadas; Las pruebas del autor no se vuelven a ejecutar de forma independiente.
- **Objetivo:** PiG con REA 6.8.0 y una versión fija de Node.js

## la pregunta

¿Cómo mantener la misma versión de REA en una integración local?

## Lo que hizo REA

La extensión en Go desempaqueta el entorno integrado y registra el servidor MCP local de REA.

## Resultados informados por el autor

El proyecto publica la extensión y un panel que muestra los resultados de las herramientas. La prueba de integración usa un modelo simulado mediante un script para comprobar que REA responde a una consulta de estado de sesión.

## Limitaciones y afirmaciones no verificadas

La prueba comprueba la conexión sin abrir un objetivo de análisis. El catálogo revisó el código y las definiciones de las pruebas.

## que aprender

Fijar las versiones de las dependencias del entorno y mostrar la versión activa y los resultados de las llamadas.

## Evidencia de uso de REA en la fuente

El formato de los extractos está simplificado. Lea la fuente original para conocer el contexto completo.

> m.err = ext.RegisterMcpServer(serverName, m.serverConfig())

## Fuentes originales

- [Fuente primaria/evidencia fijada](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go)
- [Proyecto / demostración](https://github.com/Pi-in-Go/pig-rea)
- [Fuente adicional 1](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea-dashboard/README.md)
- [Fuente adicional 2](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/tests/harness.test.mjs#L91-L115)
- [Fuente adicional 3](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/rea.lock.json)

Resumen editorial independiente. El crédito pertenece a los autores originales. El software de destino, los instaladores y el resultado completo del descompilador no se redistribuyen aquí.

<!-- Generado a partir de datos del catálogo; edite los archivos de datos para actualizar esta nota. -->
