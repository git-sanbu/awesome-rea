# Solar Realms Elite: DOS 전자게시판 게임 보존

[← 모든 케이스로 돌아가기](../../README.ko.md) · 게임

[English](../solar-realms-elite.md) · [简体中文](../zh-CN/solar-realms-elite.md) · [繁體中文](../zh-TW/solar-realms-elite.md) · [日本語](../ja/solar-realms-elite.md) · [한국어](../ko/solar-realms-elite.md) · [Español](../es/solar-realms-elite.md) · [Français](../fr/solar-realms-elite.md) · [Deutsch](../de/solar-realms-elite.md) · [Português (Brasil)](../pt-BR/solar-realms-elite.md) · [Русский](../ru/solar-realms-elite.md) · [العربية](../ar/solar-realms-elite.md) · [हिन्दी](../hi/solar-realms-elite.md)

이 버전은 편집 영어 버전에서 기계 번역되었습니다. 원래 인용문은 원어로 유지됩니다. 표현이 불분명할 경우 영어 및 링크된 소스를 참조하세요.

- **저자 / 저작자:** formix
- **소스 검토 날짜:** 2026-12-02
- **검토 상태:** 검토된 출처; 작성자 테스트는 독립적으로 다시 실행되지 않습니다.
- **대상:** DOS용 Solar Realms Elite 0.994b

## 질문

소스 코드가 사라진 전자게시판 게임을 Linux에서 어떻게 보존할 수 있을까?

## REA가 한 일

REA는 Ghidra 프로바이더로 SRE.EXE를 처음 분석했다. 전체 내보내기에는 Ghidra를 직접 사용했다.

## 저자 보고 결과

관리자는 Rust 리메이크와 저장 형식 문서를 공개하고 DOSBox에서 실행한 원본의 일부 결과와 비교했다.

## 제한 사항 및 확인되지 않은 주장

복원한 값 중 일부는 확인되지 않았다. 관리자는 여러 날에 걸친 공동 플레이 테스트를 아직 수행하지 않았다고 밝혔다. 이 카탈로그는 공개 자료를 검토했다.

## 무엇을 배울 것인가

각 규칙을 문서화하고 원본 저장 데이터와 대조한다.

## 소스의 REA 사용 증거

발췌 서식이 단순화되었습니다. 전체 내용을 보려면 원본 소스를 읽어보세요.

> REA ran the first analysis of `SRE.EXE` through its Ghidra provider

## 원본 소스

- [주요 출처/고정된 증거](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history)
- [프로젝트/데모](https://github.com/formix/sre)
- [추가 소스 1](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/docs/game/verification.md)
- [추가 소스 2](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/TESTING.md)

독립적인 편집 요약. 크레딧은 원저자에게 있습니다. 대상 소프트웨어, 설치 프로그램 및 전체 디컴파일러 출력은 여기에 재배포되지 않습니다.

<!-- 카탈로그 데이터에서 생성됩니다. 이 메모를 업데이트하려면 데이터 파일을 편집하세요. -->
