# Bastionfall 절차적 타워·몬스터 3D 모델 코드 (three.js, MIT)

Bastionfall(https://github.com/ChrisEdwards/bastionfall)의 코드입니다. Bastionfall의 타워 5종(궁수 탑·박격포·서리 첨탑·테슬라 코일·발리스타, 3단계 외형 변화)과 몬스터(오크·박쥐·바위 거신 등) 3D 모델을 three.js 코드로 만드는 빌더와, 모델이 쓰는 절차적 텍스처 생성기입니다.

**라이선스: MIT.** 동봉 LICENSE.txt와 저작권 표기(Copyright (c) 2026 Chris Edwards)를 유지하세요.

## 내용 (zip)

- `src/models.js` 타워·몬스터 빌더·애니메이션·썸네일 (575줄), `src/textures.js` 절차적 텍스처·셰이더 머티리얼 (324줄)
- `LICENSE` 원작 MIT 전문

## 활용 메모

- 한글판이 아닌 원작 영문 소스(커밋 7c6dd22)를 수록했습니다.
- models.js 575줄+textures.js 324줄: 모델·텍스처 파일 없이 코드로 생성. three 0.187 필요. node --check 통과, 단독 실행은 미검증(원작 게임에서는 렌더 확인)
- 출처: https://github.com/ChrisEdwards/bastionfall · 수집일: 2026-11-30
