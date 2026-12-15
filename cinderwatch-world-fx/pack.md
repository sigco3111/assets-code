# Cinderwatch 절차적 지형·텍스처·바이옴·날씨·이펙트 생성 코드 (three.js)

타워 디펜스 신더워치(Cinderwatch)에서 재사용 가능한 부분만 떼어 낸 코드 팩입니다. 원작은 모델·텍스처·음원 파일 없이 전부 코드로 생성합니다.

**라이선스: MIT (Copyright (c) 2026 kevintngo).** 저작권 표기와 MIT 전문을 유지하면 사용할 수 있습니다(zip 안 LICENSE.txt). three.js(MIT)는 데모용으로 vendor/ 에 동봉했습니다.

## 내용
이미지 파일 없이 코드로 만드는 64px 디테일 텍스처 11층(흙·바위·석조·목재·자갈·금속·슬레이트·천·뼈·초가), 길·개울·발판 배치 생성, 5개 바이옴(재의 고개·서리·늪·불씨·사막) 지형과 소품·식생, 불꽃·연기·불씨·폭발·번개 FX, 날씨 입자(눈·비·재·반딧불·모래), 동적 조명과 도트 풍 후처리 렌더러.

- 범위: src/10-gfx 29-biome 30-layout 31-terrain 32-props 33-flora 40-fx 41-weather (+ 00-util 20-post 렌더 기반) 약 2,600행
- 동봉: demo.html(원작 없이 단독 실행), INTEGRATION.md(연결 방법), LICENSE.txt

## 확인한 것 / 확인하지 못한 것
- **확인**: 헤드리스 Chrome(소프트웨어 WebGL, 2026-12-15)에서 원작 게임 로직 없이 독립 실행: 5개 바이옴 전부 보드 생성·렌더 실행(오류 0), 5종 모두 스크린샷으로 육안 확인(ember 포함), 폭발 FX 확인, 바이옴 전환 시 재생성 정상.
- **미확인**: 실제 기기(모바일 GPU)의 성능, 다른 게임에 넣은 통합. 원작 규칙·UI·AI는 포함하지 않았고, 이 팩은 완성 에셋이 아니라 이식 작업이 필요한 코드 모듈입니다. 아직 어떤 게임에도 적용하지 않았습니다.

## 출처
- 원작(MIT): https://github.com/kevintngo/cinderwatch
- 한글판 포크: https://github.com/sigco3111/cinderwatch (수록 src 파일은 한글판 f4e90b4 기준, 한글 문자열 포함)
- 수집일: 2026-12-15 · 파일: cinderwatch-world-fx.zip
