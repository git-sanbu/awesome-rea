# Solar Realms Elite: preservar un juego de tablón de anuncios de DOS

[← Volver a todos los casos](../../README.es.md) · Juegos

[English](../solar-realms-elite.md) · [简体中文](../zh-CN/solar-realms-elite.md) · [繁體中文](../zh-TW/solar-realms-elite.md) · [日本語](../ja/solar-realms-elite.md) · [한국어](../ko/solar-realms-elite.md) · [Español](../es/solar-realms-elite.md) · [Français](../fr/solar-realms-elite.md) · [Deutsch](../de/solar-realms-elite.md) · [Português (Brasil)](../pt-BR/solar-realms-elite.md) · [Русский](../ru/solar-realms-elite.md) · [العربية](../ar/solar-realms-elite.md) · [हिन्दी](../hi/solar-realms-elite.md)

Esta edición está traducida automáticamente de la versión editorial en inglés. Las citas originales permanecen en su idioma de origen. Cuando la redacción no esté clara, consulte el inglés y las fuentes vinculadas.

- **Autor / atribución:** formix
- **Fecha de revisión de la fuente:** 2026-12-02
- **Estado de revisión:** Fuentes revisadas; Las pruebas del autor no se vuelven a ejecutar de forma independiente.
- **Objetivo:** Solar Realms Elite 0.994b para DOS

## la pregunta

¿Cómo preservar en Linux un juego de tablón de anuncios cuyo código se perdió?

## Lo que hizo REA

REA usó su proveedor Ghidra para el examen inicial de SRE.EXE. La exportación completa se hizo directamente con Ghidra.

## Resultados informados por el autor

El responsable publicó una recreación en Rust, notas del formato de guardado y comparaciones con algunas sesiones del original en DOSBox.

## Limitaciones y afirmaciones no verificadas

Hay valores recuperados pendientes de confirmar. El responsable indica que falta probar una partida compartida de varios días. El catálogo revisó las fuentes públicas.

## que aprender

Documentar cada regla y contrastarla con partidas guardadas del original.

## Evidencia de uso de REA en la fuente

El formato de los extractos está simplificado. Lea la fuente original para conocer el contexto completo.

> REA ran the first analysis of `SRE.EXE` through its Ghidra provider

## Fuentes originales

- [Fuente primaria/evidencia fijada](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history)
- [Proyecto / demostración](https://github.com/formix/sre)
- [Fuente adicional 1](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/docs/game/verification.md)
- [Fuente adicional 2](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/TESTING.md)

Resumen editorial independiente. El crédito pertenece a los autores originales. El software de destino, los instaladores y el resultado completo del descompilador no se redistribuyen aquí.

<!-- Generado a partir de datos del catálogo; edite los archivos de datos para actualizar esta nota. -->
