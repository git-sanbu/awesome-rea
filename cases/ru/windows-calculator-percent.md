# Проценты в калькуляторе Windows

[← Вернуться ко всем делам](../../README.ru.md) · Официальные витрины

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

Это издание является машинным переводом редакционной английской версии. Оригинальные цитаты остаются на исходном языке. Если формулировка неясна, обратитесь к английскому языку и связанным источникам.

- **Автор/атрибуция:** REA (morluto/rea)
- **Дата проверки источника:** 2026-12-23
- **Статус проверки:** Источники рассмотрены; авторские тесты самостоятельно не перепроводятся.
- **Цель:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## Вопрос

Почему действие % зависит от оператора?

## Что сделал REA

Аналитик нашёл функцию, а REA 4.1.0 выдал инструкции и псевдокод.

## Результаты, сообщенные автором

При умножении и делении берётся x/100, при сложении — x% от предыдущего значения. В тестах Microsoft ожидаются 6 × 6% = 0,36 и 50 + 20% = 60.

## Ограничения и непроверенные претензии

Коммит сборки неизвестен. Тесты только прочитали, ввод через интерфейс подтвердить не удалось.

## Чему научиться

Сверяйте коды операторов с исходниками.

## Доказательства использования REA в источнике

Форматирование выдержки упрощено. Прочтите первоисточник для полного контекста.

> REA supplied pseudocode, original instructions, calls and references.

## Первоисточники

- [Первоисточник/закрепленные доказательства](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [Проект/демо](https://rea.tools/)
- [Дополнительный источник 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [Дополнительный источник 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [Дополнительный источник 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

Независимое редакционное резюме. Кредит принадлежит первоначальным авторам. Целевое программное обеспечение, установщики и полный вывод декомпилятора здесь не перераспределяются.

<!-- Создано на основе данных каталога; отредактируйте файлы данных, чтобы обновить это примечание. -->
