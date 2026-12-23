# Windows 계산기의 백분율 계산

[← 모든 케이스로 돌아가기](../../README.ko.md) · 공식 쇼케이스

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

이 버전은 편집 영어 버전에서 기계 번역되었습니다. 원래 인용문은 원어로 유지됩니다. 표현이 불분명할 경우 영어 및 링크된 소스를 참조하세요.

- **저자 / 저작자:** REA (morluto/rea)
- **소스 검토 날짜:** 2026-12-23
- **검토 상태:** 검토된 출처; 작성자 테스트는 독립적으로 다시 실행되지 않습니다.
- **대상:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## 질문

연산자에 따라 % 계산이 달라지는 이유는 무엇인가?

## REA가 한 일

분석가가 함수를 찾고 REA 4.1.0이 명령어와 의사 코드를 제공했다.

## 저자 보고 결과

곱셈과 나눗셈은 x/100을, 덧셈은 이전 값의 x%를 사용한다. Microsoft 테스트의 기댓값은 6 × 6% = 0.36과 50 + 20% = 60이다.

## 제한 사항 및 확인되지 않은 주장

빌드에 쓰인 커밋은 알 수 없다. 테스트는 읽기만 했고 GUI 입력 확인은 완료하지 못했다.

## 무엇을 배울 것인가

소스 코드에서 연산자 ID를 대조한다.

## 소스의 REA 사용 증거

발췌 서식이 단순화되었습니다. 전체 내용을 보려면 원본 소스를 읽어보세요.

> REA supplied pseudocode, original instructions, calls and references.

## 원본 소스

- [주요 출처/고정된 증거](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [프로젝트/데모](https://rea.tools/)
- [추가 소스 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [추가 소스 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [추가 소스 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

독립적인 편집 요약. 크레딧은 원저자에게 있습니다. 대상 소프트웨어, 설치 프로그램 및 전체 디컴파일러 출력은 여기에 재배포되지 않습니다.

<!-- 카탈로그 데이터에서 생성됩니다. 이 메모를 업데이트하려면 데이터 파일을 편집하세요. -->
