# Sonic 1 웹 이식 프로젝트의 REA 연결 테스트

[← 모든 케이스로 돌아가기](../../README.ko.md) · 게임

[English](../sonic1-web-recomp.md) · [简体中文](../zh-CN/sonic1-web-recomp.md) · [繁體中文](../zh-TW/sonic1-web-recomp.md) · [日本語](../ja/sonic1-web-recomp.md) · [한국어](../ko/sonic1-web-recomp.md) · [Español](../es/sonic1-web-recomp.md) · [Français](../fr/sonic1-web-recomp.md) · [Deutsch](../de/sonic1-web-recomp.md) · [Português (Brasil)](../pt-BR/sonic1-web-recomp.md) · [Русский](../ru/sonic1-web-recomp.md) · [العربية](../ar/sonic1-web-recomp.md) · [हिन्दी](../hi/sonic1-web-recomp.md)

이 버전은 편집 영어 버전에서 기계 번역되었습니다. 원래 인용문은 원어로 유지됩니다. 표현이 불분명할 경우 영어 및 링크된 소스를 참조하세요.

- **저자 / 저작자:** lochesystem
- **소스 검토 날짜:** 2026-12-06
- **검토 상태:** 검토된 출처; 작성자 테스트는 독립적으로 다시 실행되지 않습니다.
- **대상:** Mega Drive 및 Genesis용 Sonic the Hedgehog

## 질문

Sonic 1을 웹으로 이식할 때 REA를 Ghidra에 연결할 수 있을까?

## REA가 한 일

작성자는 REA 7.0.0을 테스트했다. MCP 검사에서 예상한 도구 274개가 모두 확인됐으나 호스트가 Ghidra 브리지의 로컬 Unix 소켓 생성을 거부했다.

## 저자 보고 결과

프로젝트는 검사 결과와 브라우저 프로토타입을 공개했다. 작성자는 Ghidra에서 ROM을 직접 살펴보고 Unicorn으로 일부 루틴을 비교했다.

## 제한 사항 및 확인되지 않은 주장

테스트 호스트에서 REA의 네이티브 연결이 실패했다. 비교는 일부 루틴을 대상으로 했다. 이 카탈로그는 공개 자료를 검토했다.

## 무엇을 배울 것인가

MCP 가용성, 네이티브 연결 결과, 루틴 검증을 각각 기록한다.

## 소스의 REA 사용 증거

발췌 서식이 단순화되었습니다. 전체 내용을 보려면 원본 소스를 읽어보세요.

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## 원본 소스

- [주요 출처/고정된 증거](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [프로젝트/데모](https://github.com/lochesystem/sonic1-web-recomp)
- [추가 소스 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [추가 소스 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [추가 소스 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

독립적인 편집 요약. 크레딧은 원저자에게 있습니다. 대상 소프트웨어, 설치 프로그램 및 전체 디컴파일러 출력은 여기에 재배포되지 않습니다.

<!-- 카탈로그 데이터에서 생성됩니다. 이 메모를 업데이트하려면 데이터 파일을 편집하세요. -->
