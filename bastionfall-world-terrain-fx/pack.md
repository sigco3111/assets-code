# Bastionfall 하늘섬 헥스 월드·지형·이펙트 코드 (three.js, MIT)

Bastionfall(https://github.com/ChrisEdwards/bastionfall)의 코드입니다. Bastionfall의 떠 있는 하늘섬 월드 코드입니다. 헥스 좌표·경로, 고도 지형, 나무·바위·구름 배치, 파티클 이펙트, 블룸·후처리를 포함합니다.

**라이선스: MIT.** 동봉 LICENSE.txt와 저작권 표기(Copyright (c) 2026 Chris Edwards)를 유지하세요.

## 내용 (zip)

- `src/hex.js`, `src/config.js`, `src/path.js`, `src/terrain.js`, `src/world.js`, `src/fx.js`, `src/post.js` (합계 약 2,400줄)
- `LICENSE` 원작 MIT 전문

## 활용 메모

- 한글판이 아닌 원작 영문 소스(커밋 7c6dd22)를 수록했습니다.
- 헥스 좌표·경로·지형·월드·파티클·후처리 코드 전체. three 0.187 필요. world.js는 models.js·textures.js(bastionfall-tower-monster-models 팩)를 import. node --check 통과, 단독 실행은 미검증
- 출처: https://github.com/ChrisEdwards/bastionfall · 수집일: 2026-11-30
