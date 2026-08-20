---
id: conformance-20260820-001
title: Bootstrap Official SDK Conformance
status: proposed
created_at: 2026-08-20T12:10:00+09:00
updated_at: 2026-08-20T12:10:00+09:00
owners:
  - conformance
initiative: phase-0-native-sdk-validation
depends_on:
  - gateway-20260820-001
supersedes: []
affected_repos:
  - conformance
  - gateway
---

# Bootstrap Official SDK Conformance

## 목적

공식 Gemini와 OpenAI SDK가 Base URL 및 API Key 변경만으로 실행 중인 Gateway를 호출하는지 자동 검증할 기반을 만든다.

## 배경

Native protocol 호환성은 Gateway 내부 handler 테스트만으로 증명할 수 없다. 실제 공식 SDK 버전과 언어 런타임을 고정한 외부 black-box 테스트가 필요하다.

## 범위

- Python 및 JavaScript 테스트 실행 구조
- SDK 버전 고정
- Gateway readiness 대기
- Mock provider 기반 deterministic CI
- Gemini Python 및 OpenAI Python/JavaScript smoke test 골격
- 선택적 live-provider test 분리

## 제외 범위

- Gateway 내부 패키지 import
- 실제 이미지 품질 평가
- 모든 SDK 버전 matrix
- LLM, video, audio protocol

## SDK 및 Gateway 계약

- Gateway readiness: `GET /health/ready`
- Gemini와 OpenAI 공개 endpoint는 Gateway의 후속 protocol 계획에서 확정한다.
- 이 계획은 Gateway 계약이 준비되기 전 구현을 시작하지 않는다.

## 보안 고려사항

- Live credential은 CI secret으로만 주입한다.
- 요청 기록과 fixture에서 인증 header 및 query key를 제거한다.
- Fork PR에서는 live-provider test를 실행하지 않는다.

## 테스트 계획

- Mock provider 성공, 오류, timeout fixture
- Python and JavaScript install/test commands
- Gateway의 실제 HTTP interface만 사용

## 완료 조건

- [ ] 고정된 Python/JavaScript 환경에서 테스트 실행 가능
- [ ] Gateway readiness 대기와 명확한 timeout 제공
- [ ] Gemini Python SDK smoke test 통과
- [ ] OpenAI Python 및 JavaScript SDK smoke test 통과
- [ ] Fixture와 로그에 credential이 없음
- [ ] CI에서 mock test가 재현 가능하게 통과

## 검증 증거

아직 구현 전.

## 후속 작업

- SDK 버전 compatibility matrix
- Live-provider scheduled test
- Error and streaming conformance
