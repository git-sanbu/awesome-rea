# La adaptación web de Sonic 1 documenta una prueba de conexión de REA

[← Volver a todos los casos](../../README.es.md) · Juegos

[English](../sonic1-web-recomp.md) · [简体中文](../zh-CN/sonic1-web-recomp.md) · [繁體中文](../zh-TW/sonic1-web-recomp.md) · [日本語](../ja/sonic1-web-recomp.md) · [한국어](../ko/sonic1-web-recomp.md) · [Español](../es/sonic1-web-recomp.md) · [Français](../fr/sonic1-web-recomp.md) · [Deutsch](../de/sonic1-web-recomp.md) · [Português (Brasil)](../pt-BR/sonic1-web-recomp.md) · [Русский](../ru/sonic1-web-recomp.md) · [العربية](../ar/sonic1-web-recomp.md) · [हिन्दी](../hi/sonic1-web-recomp.md)

Esta edición está traducida automáticamente de la versión editorial en inglés. Las citas originales permanecen en su idioma de origen. Cuando la redacción no esté clara, consulte el inglés y las fuentes vinculadas.

- **Autor / atribución:** lochesystem
- **Fecha de revisión de la fuente:** 2026-12-06
- **Estado de revisión:** Fuentes revisadas; Las pruebas del autor no se vuelven a ejecutar de forma independiente.
- **Objetivo:** Sonic the Hedgehog para Mega Drive y Genesis

## la pregunta

¿Puede REA conectarse a Ghidra para adaptar Sonic 1 al navegador?

## Lo que hizo REA

El autor probó REA 7.0.0. La comprobación de MCP detectó las 274 herramientas esperadas. El sistema denegó el socket Unix local del puente de Ghidra.

## Resultados informados por el autor

El proyecto publica los resultados y un prototipo para navegador. El autor examinó la ROM directamente con Ghidra y comparó algunas rutinas con Unicorn.

## Limitaciones y afirmaciones no verificadas

La conexión nativa de REA falló en el sistema de prueba. Las comparaciones cubren algunas rutinas. El catálogo revisó las pruebas publicadas.

## que aprender

Registrar por separado la disponibilidad de MCP, el resultado de la conexión nativa y la validación de las rutinas.

## Evidencia de uso de REA en la fuente

El formato de los extractos está simplificado. Lea la fuente original para conocer el contexto completo.

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## Fuentes originales

- [Fuente primaria/evidencia fijada](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [Proyecto / demostración](https://github.com/lochesystem/sonic1-web-recomp)
- [Fuente adicional 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [Fuente adicional 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [Fuente adicional 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

Resumen editorial independiente. El crédito pertenece a los autores originales. El software de destino, los instaladores y el resultado completo del descompilador no se redistribuyen aquí.

<!-- Generado a partir de datos del catálogo; edite los archivos de datos para actualizar esta nota. -->
