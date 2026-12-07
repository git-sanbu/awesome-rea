# crashlens의 REA 기반 Linux 충돌 기록 분석

[← 모든 케이스로 돌아가기](../../README.ko.md) · 도구 및 통합

[English](../crashlens.md) · [简体中文](../zh-CN/crashlens.md) · [繁體中文](../zh-TW/crashlens.md) · [日本語](../ja/crashlens.md) · [한국어](../ko/crashlens.md) · [Español](../es/crashlens.md) · [Français](../fr/crashlens.md) · [Deutsch](../de/crashlens.md) · [Português (Brasil)](../pt-BR/crashlens.md) · [Русский](../ru/crashlens.md) · [العربية](../ar/crashlens.md) · [हिन्दी](../hi/crashlens.md)

이 버전은 편집 영어 버전에서 기계 번역되었습니다. 원래 인용문은 원어로 유지됩니다. 표현이 불분명할 경우 영어 및 링크된 소스를 참조하세요.

- **저자 / 저작자:** mingleiw
- **소스 검토 날짜:** 2026-12-07
- **검토 상태:** 검토된 출처; 작성자 테스트는 독립적으로 다시 실행되지 않습니다.
- **대상:** Linux 코어 덤프와 해당 실행 파일

## 질문

저장된 충돌 기록을 근거를 추적할 수 있는 보고서로 만들려면?

## REA가 한 일

CLI는 REA를 호출해 충돌 기록과 바이너리 레이아웃을 읽는다.

## 저자 보고 결과

작성자는 관찰값, 계산값, 가설을 구분한 네이티브 충돌 보고서 예시를 공개했다.

## 제한 사항 및 확인되지 않은 주장

예시는 특정 충돌을 다룬다. 이 카탈로그는 소스와 보고서를 검토했다.

## 무엇을 배울 것인가

진단을 기록된 근거와 연결하고 가설을 표시한다.

## 소스의 REA 사용 증거

발췌 서식이 단순화되었습니다. 전체 내용을 보려면 원본 소스를 읽어보세요.

> crashlens is built on [REA](https://github.com/morluto/rea)

## 원본 소스

- [주요 출처/고정된 증거](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#how-it-works)
- [프로젝트/데모](https://github.com/mingleiw/crashlens)
- [추가 소스 1](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/src/rea.ts#L167-L183)
- [추가 소스 2](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#whats-in-a-report)
- [추가 소스 3](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/docs/images/report.png)

독립적인 편집 요약. 크레딧은 원저자에게 있습니다. 대상 소프트웨어, 설치 프로그램 및 전체 디컴파일러 출력은 여기에 재배포되지 않습니다.

<!-- 카탈로그 데이터에서 생성됩니다. 이 메모를 업데이트하려면 데이터 파일을 편집하세요. -->
