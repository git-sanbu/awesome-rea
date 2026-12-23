# Velocidad del dinosaurio en la web

[← Volver a todos los casos](../../README.es.md) · Vitrinas oficiales

[English](../dino-speed.md) · [简体中文](../zh-CN/dino-speed.md) · [繁體中文](../zh-TW/dino-speed.md) · [日本語](../ja/dino-speed.md) · [한국어](../ko/dino-speed.md) · [Español](../es/dino-speed.md) · [Français](../fr/dino-speed.md) · [Deutsch](../de/dino-speed.md) · [Português (Brasil)](../pt-BR/dino-speed.md) · [Русский](../ru/dino-speed.md) · [العربية](../ar/dino-speed.md) · [हिन्दी](../hi/dino-speed.md)

Esta edición está traducida automáticamente de la versión editorial en inglés. Las citas originales permanecen en su idioma de origen. Cuando la redacción no esté clara, consulte el inglés y las fuentes vinculadas.

- **Autor / atribución:** REA (morluto/rea)
- **Fecha de revisión de la fuente:** 2026-12-23
- **Estado de revisión:** Fuentes revisadas; Las pruebas del autor no se vuelven a ejecutar de forma independiente.
- **Objetivo:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## la pregunta

¿Puede superar 13?

## Lo que hizo REA

REA 4.1.0 leyó index.js en la página HTTP en ejecución.

## Resultados informados por el autor

La velocidad empieza en 6. Sin colisión y por debajo de 13, aumenta 0,001 por actualización. Una prueba aparte con Playwright registró unos 13,001 tras 10 000 actualizaciones.

## Limitaciones y afirmaciones no verificadas

Solo se reconstruyó la regla de velocidad de la versión web de wayou. Se excluyó chrome://dino/.

## que aprender

Comprueba si la comparación precede al incremento.

## Evidencia de uso de REA en la fuente

El formato de los extractos está simplificado. Lea la fuente original para conocer el contexto completo.

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## Fuentes originales

- [Fuente primaria/evidencia fijada](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [Proyecto / demostración](https://rea.tools/examples/dino-lab/)
- [Fuente adicional 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [Fuente adicional 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

Resumen editorial independiente. El crédito pertenece a los autores originales. El software de destino, los instaladores y el resultado completo del descompilador no se redistribuyen aquí.

<!-- Generado a partir de datos del catálogo; edite los archivos de datos para actualizar esta nota. -->
