# 웹 공룡 게임의 가속 규칙

[← 모든 케이스로 돌아가기](../../README.ko.md) · 공식 쇼케이스

[English](../dino-speed.md) · [简体中文](../zh-CN/dino-speed.md) · [繁體中文](../zh-TW/dino-speed.md) · [日本語](../ja/dino-speed.md) · [한국어](../ko/dino-speed.md) · [Español](../es/dino-speed.md) · [Français](../fr/dino-speed.md) · [Deutsch](../de/dino-speed.md) · [Português (Brasil)](../pt-BR/dino-speed.md) · [Русский](../ru/dino-speed.md) · [العربية](../ar/dino-speed.md) · [हिन्दी](../hi/dino-speed.md)

이 버전은 편집 영어 버전에서 기계 번역되었습니다. 원래 인용문은 원어로 유지됩니다. 표현이 불분명할 경우 영어 및 링크된 소스를 참조하세요.

- **저자 / 저작자:** REA (morluto/rea)
- **소스 검토 날짜:** 2026-12-23
- **검토 상태:** 검토된 출처; 작성자 테스트는 독립적으로 다시 실행되지 않습니다.
- **대상:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## 질문

속도가 13을 넘을 수 있을까?

## REA가 한 일

REA 4.1.0이 실행 중인 HTTP 페이지에서 index.js를 읽었다.

## 저자 보고 결과

초기 속도는 6이다. 충돌이 없고 속도가 13 미만이면 업데이트마다 0.001씩 더한다. 별도의 Playwright 측정에서 10,000회 업데이트 후 속도는 약 13.001이었다.

## 제한 사항 및 확인되지 않은 주장

wayou 웹 버전의 속도 규칙만 재현했다. chrome://dino/는 분석 대상에서 제외했다.

## 무엇을 배울 것인가

증가 전에 임계값을 비교하는지 확인한다.

## 소스의 REA 사용 증거

발췌 서식이 단순화되었습니다. 전체 내용을 보려면 원본 소스를 읽어보세요.

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## 원본 소스

- [주요 출처/고정된 증거](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [프로젝트/데모](https://rea.tools/examples/dino-lab/)
- [추가 소스 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [추가 소스 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

독립적인 편집 요약. 크레딧은 원저자에게 있습니다. 대상 소프트웨어, 설치 프로그램 및 전체 디컴파일러 출력은 여기에 재배포되지 않습니다.

<!-- 카탈로그 데이터에서 생성됩니다. 이 메모를 업데이트하려면 데이터 파일을 편집하세요. -->
