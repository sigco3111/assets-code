# Bastionfall 합성 사운드·음악 엔진 (WebAudio, MIT)

Bastionfall(https://github.com/ChrisEdwards/bastionfall)의 코드입니다. Bastionfall의 소리 코드입니다. 타워 발사·피격·몬스터·UI 효과음과 배경음악 전량을 WebAudio로 실시간 합성합니다. 녹음 파일이 없습니다.

**라이선스: MIT.** 동봉 LICENSE.txt와 저작권 표기(Copyright (c) 2026 Chris Edwards)를 유지하세요.

## 내용 (zip)

- `src/audio.js` 효과음 합성·믹서 (649줄), `src/music.js` 코드 생성 음악 (694줄, 외부 의존 없음)
- `LICENSE` 원작 MIT 전문

## 활용 메모

- 한글판이 아닌 원작 영문 소스(커밋 7c6dd22)를 수록했습니다.
- audio.js 649줄+music.js 694줄: 효과음·배경음악 전량 실행 중 합성(음원 파일 없음). three 불필요. node --check 통과, 브라우저 재생은 미검증
- 출처: https://github.com/ChrisEdwards/bastionfall · 수집일: 2026-11-30
