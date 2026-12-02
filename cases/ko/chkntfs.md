# chkntfs: Linux에서 NTFS 복구 동작 확인

[← 모든 케이스로 돌아가기](../../README.ko.md) · 응용

[English](../chkntfs.md) · [简体中文](../zh-CN/chkntfs.md) · [繁體中文](../zh-TW/chkntfs.md) · [日本語](../ja/chkntfs.md) · [한국어](../ko/chkntfs.md) · [Español](../es/chkntfs.md) · [Français](../fr/chkntfs.md) · [Deutsch](../de/chkntfs.md) · [Português (Brasil)](../pt-BR/chkntfs.md) · [Русский](../ru/chkntfs.md) · [العربية](../ar/chkntfs.md) · [हिन्दी](../hi/chkntfs.md)

이 버전은 편집 영어 버전에서 기계 번역되었습니다. 원래 인용문은 원어로 유지됩니다. 표현이 불분명할 경우 영어 및 링크된 소스를 참조하세요.

- **저자 / 저작자:** aperkins81
- **소스 검토 날짜:** 2026-12-02
- **검토 상태:** 검토된 출처; 작성자 테스트는 독립적으로 다시 실행되지 않습니다.
- **대상:** ntfsfix와 libntfs-3g.so.91

## 질문

Linux용 NTFS 검사 도구는 복구 동작을 어떻게 검증할 수 있을까?

## REA가 한 일

작성자는 REA 6.10.1과 Ghidra로 설치된 라이브러리의 볼륨 플래그와 저널 초기화 처리를 분석하고 업스트림 소스와 대조했다.

## 저자 보고 결과

작성자는 읽기 전용 진단을 지원하는 Rust 검사 도구를 공개하고 테스트 이미지에서 진행한 검증을 보고했다.

## 제한 사항 및 확인되지 않은 주장

결과의 범위는 조사한 빌드와 공개한 테스트 시나리오다. 이 카탈로그는 공개 자료를 검토했다.

## 무엇을 배울 것인가

설치된 구현을 업스트림 소스와 대조하고 테스트 이미지에서 복구 동작을 검증한다.

## 소스의 REA 사용 증거

발췌 서식이 단순화되었습니다. 전체 내용을 보려면 원본 소스를 읽어보세요.

> REA (github.com/morluto/rea) + Ghidra decompiled
`ntfs_volume_write_flags` and `ntfs_logfile_reset` from the installed
`libntfs-3g.so.91`

## 원본 소스

- [주요 출처/고정된 증거](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy)
- [프로젝트/데모](https://github.com/aperkins81/chkntfs)
- [추가 소스 1](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/docs/rea-findings.md)
- [추가 소스 2](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#build-and-test)

독립적인 편집 요약. 크레딧은 원저자에게 있습니다. 대상 소프트웨어, 설치 프로그램 및 전체 디컴파일러 출력은 여기에 재배포되지 않습니다.

<!-- 카탈로그 데이터에서 생성됩니다. 이 메모를 업데이트하려면 데이터 파일을 편집하세요. -->
