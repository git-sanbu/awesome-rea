# chkntfs: comprobar cómo se repara NTFS en Linux

[← Volver a todos los casos](../../README.es.md) · Aplicaciones

[English](../chkntfs.md) · [简体中文](../zh-CN/chkntfs.md) · [繁體中文](../zh-TW/chkntfs.md) · [日本語](../ja/chkntfs.md) · [한국어](../ko/chkntfs.md) · [Español](../es/chkntfs.md) · [Français](../fr/chkntfs.md) · [Deutsch](../de/chkntfs.md) · [Português (Brasil)](../pt-BR/chkntfs.md) · [Русский](../ru/chkntfs.md) · [العربية](../ar/chkntfs.md) · [हिन्दी](../hi/chkntfs.md)

Esta edición está traducida automáticamente de la versión editorial en inglés. Las citas originales permanecen en su idioma de origen. Cuando la redacción no esté clara, consulte el inglés y las fuentes vinculadas.

- **Autor / atribución:** aperkins81
- **Fecha de revisión de la fuente:** 2026-12-02
- **Estado de revisión:** Fuentes revisadas; Las pruebas del autor no se vuelven a ejecutar de forma independiente.
- **Objetivo:** ntfsfix y libntfs-3g.so.91

## la pregunta

¿Cómo puede un comprobador de NTFS para Linux verificar el comportamiento de las reparaciones?

## Lo que hizo REA

El autor usó REA 6.10.1 y Ghidra para estudiar los indicadores de volumen y el reinicio del diario en la biblioteca instalada, y los comparó con el código fuente original.

## Resultados informados por el autor

El autor publicó un comprobador en Rust con diagnósticos de solo lectura y documentó la validación con imágenes de prueba.

## Limitaciones y afirmaciones no verificadas

Los resultados se limitan a la compilación examinada y a las pruebas publicadas. El catálogo revisó las fuentes públicas.

## que aprender

Contrastar la implementación instalada con el código fuente original y validar las reparaciones con imágenes de prueba.

## Evidencia de uso de REA en la fuente

El formato de los extractos está simplificado. Lea la fuente original para conocer el contexto completo.

> REA (github.com/morluto/rea) + Ghidra decompiled
`ntfs_volume_write_flags` and `ntfs_logfile_reset` from the installed
`libntfs-3g.so.91`

## Fuentes originales

- [Fuente primaria/evidencia fijada](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy)
- [Proyecto / demostración](https://github.com/aperkins81/chkntfs)
- [Fuente adicional 1](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/docs/rea-findings.md)
- [Fuente adicional 2](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#build-and-test)

Resumen editorial independiente. El crédito pertenece a los autores originales. El software de destino, los instaladores y el resultado completo del descompilador no se redistribuyen aquí.

<!-- Generado a partir de datos del catálogo; edite los archivos de datos para actualizar esta nota. -->
