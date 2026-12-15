# Cinderwatch WebAudio 합성 효과음 31종·환경음·생성형 음악 코드

타워 디펜스 신더워치(Cinderwatch)에서 재사용 가능한 부분만 떼어 낸 코드 팩입니다. 원작은 모델·텍스처·음원 파일 없이 전부 코드로 생성합니다.

**라이선스: MIT (Copyright (c) 2026 kevintngo).** 저작권 표기와 MIT 전문을 유지하면 사용할 수 있습니다(zip 안 LICENSE.txt). three.js(MIT)는 데모용으로 vendor/ 에 동봉했습니다.

## 내용
녹음 파일 없이 Web Audio API로 효과음 31종(활·대포·폭발·번개·검격·몬스터 울음·뿔나팔·UI 등), 불·바람 환경음, 긴장도에 따라 변하는 드론·피아노·팀파니 음악을 실시간 합성합니다. 외부 의존 0, 파일 1개(IIFE `const AU`).

- 범위: src/80-audio.js (620행) 단독
- 동봉: demo.html(원작 없이 단독 실행), INTEGRATION.md(연결 방법), LICENSE.txt

## 확인한 것 / 확인하지 못한 것
- **확인**: 헤드리스 Chrome(2026-12-15)에서 원작 밖 독립 페이지로 실행: 31종 효과음 전부 무음 아님(최소 피크 0.058), 12초 환경음+음악(피크 0.542) 오류 0건, 음소거 시 출력 0. 측정 기록은 test/capture.html. 출력 샘플의 피크/RMS/파형으로 확인한 것이며 사람이 귀로 들은 음질 검증은 아님.
- **미확인**: 실제 기기(모바일 GPU)의 성능, 다른 게임에 넣은 통합. 원작 규칙·UI·AI는 포함하지 않았고, 이 팩은 완성 에셋이 아니라 이식 작업이 필요한 코드 모듈입니다. 아직 어떤 게임에도 적용하지 않았습니다.

## 출처
- 원작(MIT): https://github.com/kevintngo/cinderwatch
- 한글판 포크: https://github.com/sigco3111/cinderwatch (수록 src 파일은 한글판 f4e90b4 기준, 한글 문자열 포함)
- 수집일: 2026-12-15 · 파일: cinderwatch-audio-synth.zip
