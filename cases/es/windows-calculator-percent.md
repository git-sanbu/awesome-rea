# Porcentajes en la Calculadora de Windows

[← Volver a todos los casos](../../README.es.md) · Vitrinas oficiales

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

Esta edición está traducida automáticamente de la versión editorial en inglés. Las citas originales permanecen en su idioma de origen. Cuando la redacción no esté clara, consulte el inglés y las fuentes vinculadas.

- **Autor / atribución:** REA (morluto/rea)
- **Fecha de revisión de la fuente:** 2026-12-23
- **Estado de revisión:** Fuentes revisadas; Las pruebas del autor no se vuelven a ejecutar de forma independiente.
- **Objetivo:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## la pregunta

¿Por qué cambia el cálculo de % según el operador?

## Lo que hizo REA

Un analista localizó la función y REA 4.1.0 devolvió instrucciones y pseudocódigo.

## Resultados informados por el autor

Al multiplicar o dividir se usa x/100 y al sumar, el x% del valor anterior. Las pruebas de Microsoft esperan 6 × 6% = 0,36 y 50 + 20% = 60.

## Limitaciones y afirmaciones no verificadas

Se desconoce el commit de compilación. Solo se leyeron las pruebas y quedó pendiente verificar la entrada gráfica.

## que aprender

Contrasta los identificadores de operador con el código fuente.

## Evidencia de uso de REA en la fuente

El formato de los extractos está simplificado. Lea la fuente original para conocer el contexto completo.

> REA supplied pseudocode, original instructions, calls and references.

## Fuentes originales

- [Fuente primaria/evidencia fijada](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [Proyecto / demostración](https://rea.tools/)
- [Fuente adicional 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [Fuente adicional 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [Fuente adicional 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

Resumen editorial independiente. El crédito pertenece a los autores originales. El software de destino, los instaladores y el resultado completo del descompilador no se redistribuyen aquí.

<!-- Generado a partir de datos del catálogo; edite los archivos de datos para actualizar esta nota. -->
