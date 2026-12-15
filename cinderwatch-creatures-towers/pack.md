# Cinderwatch 절차적 몬스터 27종·보스 6종·타워 4종 생성 코드 (three.js)

타워 디펜스 신더워치(Cinderwatch)에서 재사용 가능한 부분만 떼어 낸 코드 팩입니다. 원작은 모델·텍스처·음원 파일 없이 전부 코드로 생성합니다.

**라이선스: MIT (Copyright (c) 2026 kevintngo).** 저작권 표기와 MIT 전문을 유지하면 사용할 수 있습니다(zip 안 LICENSE.txt). three.js(MIT)는 데모용으로 vendor/ 에 동봉했습니다.

## 내용
모델·텍스처 파일 없이 코드로 조립하는 해골·쥐·슬라임·박쥐·거미·늑대·망령·골렘·트롤 등 몬스터 27종(보스 6종: 해골 거인·오우거·서리 요툰·거미 여왕·용암 거신·파묻힌 왕)과 궁수·대포·폭풍 첨탑·경비 초소 타워 4종(3단계 업그레이드), 보병, 투사체, 파편 연출. PartBatch 인스턴싱 리그와 Soup 메시 조립기 포함.

- 범위: src/50-rig.js 51-bestiary.js 60-towers.js 61-monsters.js (핵심 1,300여 행) + 실행에 필요한 엔진 파일 10개(00-util 10-gfx 20-post 29-biome 30-layout 31-terrain 32-props 33-flora 40-fx 41-weather)
- 동봉: demo.html(원작 없이 단독 실행), INTEGRATION.md(연결 방법), LICENSE.txt

## 확인한 것 / 확인하지 못한 것
- **확인**: 헤드리스 Chrome(소프트웨어 WebGL, 2026-12-15)에서 원작 UI·AI·웨이브·오디오 없이 독립 실행: 생성 보드 위에 타워 8기 배치, 몬스터 27종 전부 소환·구동(예외 0), 타워 3단계 업그레이드, 처치 49마리, 효과음 훅 호출 확인. 페이지 오류 0건.
- **미확인**: 실제 기기(모바일 GPU)의 성능, 다른 게임에 넣은 통합. 원작 규칙·UI·AI는 포함하지 않았고, 이 팩은 완성 에셋이 아니라 이식 작업이 필요한 코드 모듈입니다. 아직 어떤 게임에도 적용하지 않았습니다.

## 출처
- 원작(MIT): https://github.com/kevintngo/cinderwatch
- 한글판 포크: https://github.com/sigco3111/cinderwatch (수록 src 파일은 한글판 f4e90b4 기준, 한글 문자열 포함)
- 수집일: 2026-12-15 · 파일: cinderwatch-creatures-towers.zip
