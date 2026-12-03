# pig-rea: PiG에 버전을 고정한 REA 런타임 패키징

[← 모든 케이스로 돌아가기](../../README.ko.md) · 도구 및 통합

[English](../pig-rea.md) · [简体中文](../zh-CN/pig-rea.md) · [繁體中文](../zh-TW/pig-rea.md) · [日本語](../ja/pig-rea.md) · [한국어](../ko/pig-rea.md) · [Español](../es/pig-rea.md) · [Français](../fr/pig-rea.md) · [Deutsch](../de/pig-rea.md) · [Português (Brasil)](../pt-BR/pig-rea.md) · [Русский](../ru/pig-rea.md) · [العربية](../ar/pig-rea.md) · [हिन्दी](../hi/pig-rea.md)

이 버전은 편집 영어 버전에서 기계 번역되었습니다. 원래 인용문은 원어로 유지됩니다. 표현이 불분명할 경우 영어 및 링크된 소스를 참조하세요.

- **저자 / 저작자:** Pi-in-Go
- **소스 검토 날짜:** 2026-12-03
- **검토 상태:** 검토된 출처; 작성자 테스트는 독립적으로 다시 실행되지 않습니다.
- **대상:** PiG, REA 6.8.0, 버전을 고정한 Node.js

## 질문

로컬 통합에서 REA 런타임 버전을 어떻게 일관되게 유지할까?

## REA가 한 일

Go 확장이 내장 런타임의 압축을 풀고 REA의 로컬 MCP 서버를 등록한다.

## 저자 보고 결과

프로젝트는 확장과 도구 호출 결과를 표시하는 대시보드를 공개했다. 통합 테스트는 스크립트로 모델을 모의해 REA가 세션 상태 조회에 응답하는지 확인한다.

## 제한 사항 및 확인되지 않은 주장

테스트는 분석 대상을 열지 않고 연결을 확인한다. 이 카탈로그에서는 소스와 테스트 정의를 검토했다.

## 무엇을 배울 것인가

런타임 의존성 버전을 고정하고 현재 버전과 호출 결과를 표시한다.

## 소스의 REA 사용 증거

발췌 서식이 단순화되었습니다. 전체 내용을 보려면 원본 소스를 읽어보세요.

> m.err = ext.RegisterMcpServer(serverName, m.serverConfig())

## 원본 소스

- [주요 출처/고정된 증거](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go)
- [프로젝트/데모](https://github.com/Pi-in-Go/pig-rea)
- [추가 소스 1](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea-dashboard/README.md)
- [추가 소스 2](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/tests/harness.test.mjs#L91-L115)
- [추가 소스 3](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/rea.lock.json)

독립적인 편집 요약. 크레딧은 원저자에게 있습니다. 대상 소프트웨어, 설치 프로그램 및 전체 디컴파일러 출력은 여기에 재배포되지 않습니다.

<!-- 카탈로그 데이터에서 생성됩니다. 이 메모를 업데이트하려면 데이터 파일을 편집하세요. -->
