# SmashSet Forever: preservar un juego gratuito japonés y sus partidas

[← Volver a todos los casos](../../README.es.md) · Juegos

[English](../smashset-forever.md) · [简体中文](../zh-CN/smashset-forever.md) · [繁體中文](../zh-TW/smashset-forever.md) · [日本語](../ja/smashset-forever.md) · [한국어](../ko/smashset-forever.md) · [Español](../es/smashset-forever.md) · [Français](../fr/smashset-forever.md) · [Deutsch](../de/smashset-forever.md) · [Português (Brasil)](../pt-BR/smashset-forever.md) · [Русский](../ru/smashset-forever.md) · [العربية](../ar/smashset-forever.md) · [हिन्दी](../hi/smashset-forever.md)

Esta edición está traducida automáticamente de la versión editorial en inglés. Las citas originales permanecen en su idioma de origen. Cuando la redacción no esté clara, consulte el inglés y las fuentes vinculadas.

- **Autor / atribución:** VFansss
- **Fecha de revisión de la fuente:** 2026-12-01
- **Estado de revisión:** Fuentes revisadas; Las pruebas del autor no se vuelven a ejecutar de forma independiente.
- **Objetivo:** SmashSet v2.3, un juego gratuito japonés para Windows

## la pregunta

¿Cómo ejecutar el juego en plataformas actuales y conservar el formato original de guardado?

## Lo que hizo REA

Los responsables usaron REA y Ghidra para estudiar SmashSet.exe y documentar los tiempos, los controles y los modos de juego.

## Resultados informados por el autor

El proyecto publica un motor en C++20/SDL3 y documenta el formato original de guardado. La versión v1.1.0 ofrece compilaciones para Windows, macOS y Android. Los ajustes nuevos se guardan en Forever.dat.

## Limitaciones y afirmaciones no verificadas

Las compilaciones requieren los recursos originales del juego. La fuente atribuye el trabajo a ambas herramientas. La revisión se limitó a las fuentes públicas, sin ejecutar las compilaciones ni probar la compatibilidad de las partidas.

## que aprender

Documentar el comportamiento y el formato de guardado originales y almacenar los ajustes nuevos por separado.

## Evidencia de uso de REA en la fuente

El formato de los extractos está simplificado. Lea la fuente original para conocer el contexto completo.

> used, alongside Ghidra, to study `SmashSet.exe` and write the behavioral specifications

## Fuentes originales

- [Fuente primaria/evidencia fijada](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools)
- [Proyecto / demostración](https://github.com/VFansss/smashset-forever)
- [Fuente adicional 1](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/re/README.md)
- [Fuente adicional 2](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/SAVEDATA.md)
- [Fuente adicional 3](https://github.com/VFansss/smashset-forever/releases/tag/v1.1.0)

Resumen editorial independiente. El crédito pertenece a los autores originales. El software de destino, los instaladores y el resultado completo del descompilador no se redistribuyen aquí.

<!-- Generado a partir de datos del catálogo; edite los archivos de datos para actualizar esta nota. -->
