# SmashSet Forever: 일본 무료 게임과 저장 데이터 보존

[← 모든 케이스로 돌아가기](../../README.ko.md) · 게임

[English](../smashset-forever.md) · [简体中文](../zh-CN/smashset-forever.md) · [繁體中文](../zh-TW/smashset-forever.md) · [日本語](../ja/smashset-forever.md) · [한국어](../ko/smashset-forever.md) · [Español](../es/smashset-forever.md) · [Français](../fr/smashset-forever.md) · [Deutsch](../de/smashset-forever.md) · [Português (Brasil)](../pt-BR/smashset-forever.md) · [Русский](../ru/smashset-forever.md) · [العربية](../ar/smashset-forever.md) · [हिन्दी](../hi/smashset-forever.md)

이 버전은 편집 영어 버전에서 기계 번역되었습니다. 원래 인용문은 원어로 유지됩니다. 표현이 불분명할 경우 영어 및 링크된 소스를 참조하세요.

- **저자 / 저작자:** VFansss
- **소스 검토 날짜:** 2026-12-01
- **검토 상태:** 검토된 출처; 작성자 테스트는 독립적으로 다시 실행되지 않습니다.
- **대상:** 일본의 Windows용 무료 게임 SmashSet v2.3

## 질문

기존 저장 형식을 유지하면서 최신 플랫폼에서 게임을 실행하려면 어떻게 해야 할까?

## REA가 한 일

개발진은 REA와 Ghidra로 SmashSet.exe를 분석하고 타이밍, 입력, 게임 모드의 동작을 문서화했다.

## 저자 보고 결과

프로젝트는 C++20/SDL3 엔진과 원본 저장 형식 문서를 공개했다. v1.1.0은 Windows, macOS, Android용 빌드를 제공한다. 새 설정은 Forever.dat에 저장한다.

## 제한 사항 및 확인되지 않은 주장

빌드를 실행하려면 원본 게임 리소스가 필요하다. 출처에는 두 도구가 함께 언급된다. 이번 검토는 공개 자료에 한정했으며 빌드 실행과 저장 호환성 테스트는 하지 않았다.

## 무엇을 배울 것인가

원래 동작과 저장 형식을 문서화하고 새 설정은 별도로 보관한다.

## 소스의 REA 사용 증거

발췌 서식이 단순화되었습니다. 전체 내용을 보려면 원본 소스를 읽어보세요.

> used, alongside Ghidra, to study `SmashSet.exe` and write the behavioral specifications

## 원본 소스

- [주요 출처/고정된 증거](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools)
- [프로젝트/데모](https://github.com/VFansss/smashset-forever)
- [추가 소스 1](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/re/README.md)
- [추가 소스 2](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/SAVEDATA.md)
- [추가 소스 3](https://github.com/VFansss/smashset-forever/releases/tag/v1.1.0)

독립적인 편집 요약. 크레딧은 원저자에게 있습니다. 대상 소프트웨어, 설치 프로그램 및 전체 디컴파일러 출력은 여기에 재배포되지 않습니다.

<!-- 카탈로그 데이터에서 생성됩니다. 이 메모를 업데이트하려면 데이터 파일을 편집하세요. -->
