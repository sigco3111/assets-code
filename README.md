# assets-code

재사용 가능한 게임 코드 모듈 (렌더링·이펙트·캐릭터 도구·합성음향 엔진 등). 소스 코드 형태 팩.
전체 목록·라이선스·귀속: [game-asset-catalog](https://github.com/sigco3111/game-asset-catalog/blob/main/catalog.csv)

## 수록 팩

### Solar 절차적 행성 월드 코드
- 파일: `solar-painted-world/solar-painted-world.zip` (JavaScript 17개: 대기 산란 하늘·지형·풀·나무·꽃·호수·달·태양계·나무 그림자 커버맵·행성 표면 걷기)
- 제작: Patch (@blendi) / 라이선스: MIT / 원본: https://patch.gg/games/blendi/solar
- 비고: 외부 텍스처·모델 없이 코드로 그린 구형 소행성 월드. 게임 결합 참고용 원본, three import

### Solar 우주선 비행·자동조종·조종석 코드
- 파일: `solar-ship-flight/solar-ship-flight.zip` (JavaScript 4개: 뉴턴 비행·자동조종·조종석 다이얼/착륙 글라스·통합 입력)
- 제작: Patch (@blendi) / 라이선스: MIT / 원본: https://patch.gg/games/blendi/solar
- 비고: 게임 결합 참고용 원본, three import

### Solar 펜 스트로크 레터링·인쇄 코드
- 파일: `solar-hand-lettering/solar-hand-lettering.zip` (JavaScript 3개: 획 단위 손글씨 엔진·선박 인쇄물(차트/다이얼)·키 안내 타일)
- 제작: Patch (@blendi) / 라이선스: MIT / 원본: https://patch.gg/games/blendi/solar
- 비고: 폰트 파일 없이 문자를 코드 획으로 그림. 영문 대문자 위주. 참고용 원본

### Solar 합성 사운드 엔진
- 파일: `solar-sound-engine/solar-sound-engine.zip` (JavaScript 1개: 바람·엔진·발소리·환경음 전량 WebAudio 합성 sound.js)
- 제작: Patch (@blendi) / 라이선스: MIT / 원본: https://patch.gg/games/blendi/solar
- 비고: 녹음 없이 코드만으로 동작(원작 ?bare). Sonniss 녹음은 재배포 금지로 미포함. 참고용 원본

### Starember Field Render Modules
- 파일: `starember-field-render/starember-field-render.zip` (TypeScript 9개: 툰 셰이딩·외곽선, 昼夜 하늘, 물, 풀, 파티클 이펙트, 지형·노이즈, 지오메트리·수학 유틸)
- 제작: weit0529 / 라이선스: MIT / 원본: https://github.com/weit0529/gamedemo_by_Fable5.2
- 비고: 코드 전용. 원본 LICENSE 제외 대상(설정그림·아바타·회사 로고) 미포함

### Starember Field Procedural Character Toolkit
- 파일: `starember-field-char-toolkit/starember-field-char-toolkit.zip` (TypeScript 9개: 절차적 캐릭터 파츠·리그·스프링본·애니메이션·표정 텍스처)
- 제작: weit0529 / 라이선스: MIT / 원본: https://github.com/weit0529/gamedemo_by_Fable5.2
- 비고: 범용 기구만 수록. 특정 캐릭터 조립(roster.ts)·회사 엠블럼(logos.ts)은 권리 문제로 미수록

### Everyday Game 라이더·드리프트 절차적 3D 코드
- 파일: `everyday-game-rider-3d/14-everyday-game-rider-3d.zip` (JavaScript 7개: Three.js 절차적 도시·차량·스쿠터 라이더·신호등·날씨 셰이더, 차량 생성기 makeCar)
- 제작: zhgarylu / 라이선스: 알 수 없음 / 원본: https://github.com/zhgarylu/everyday-game
- 비고: 원작·포크 모두 LICENSE 없음(2026-11-20 확인). 재사용 허락 미확인, 사용 전 원작자 확인 필요. 권리자 요청 시 즉시 내림

### Everyday Game 절차적 3D 코드 11종 (Three.js)
- 파일: `everyday-game-canvas-2d/34-everyday-game-canvas-2d.zip` (JavaScript 11개: 방어탑 9종·전동차·노점·거위·가구 등 Three.js 절차적 3D, 캔버스 2D는 텍스처 생성용)
- 제작: zhgarylu / 라이선스: 알 수 없음 / 원본: https://github.com/zhgarylu/everyday-game
- 비고: 원작·포크 모두 LICENSE 없음(2026-11-20 확인). 재사용 허락 미확인, 사용 전 원작자 확인 필요. 권리자 요청 시 즉시 내림

### Cadle WebAudio 합성 음향 엔진
- 파일: `cadle-webaudio-synth/cadle-webaudio-synth.zip` (JavaScript 5개: 합성 기본기 synth.js, 총기·폭발 전량 합성 레시피 sfx.js, 생성 악곡 music.js, 환경음 ambient.js, 엔진 Audio.js)
- 제작: Ian Cadle (Humpalumps) / 라이선스: MIT / 원본: https://github.com/Humpalumps/Cadle
- 비고: 녹음 음원 없이 모든 음향을 실행 중 합성. 원작 NOTICE의 녹음 테이크(재배포 금지)는 미포함, 코드만 MIT로 수록

### Klarbase 절차적 섬 월드 생성 코드
- 파일: `klarbase-procedural-world/klarbase-procedural-world.zip` (JavaScript 14개: 월드·지형·바이옴·나무·소품·동물 절차적 생성, 약 3,500행)
- 제작: TanmoyP and Klarbase contributors / 라이선스: MIT / 원본: https://github.com/TanmoyP/klarbase
- 비고: 모델·텍스처·오디오 파일 없이 코드로 섬 월드를 생성(원작 README 확인). 게임 결합 상태 참고용

### Lowpoly Tree Generator 절차적 나무 생성 코드
- 파일: `lowpoly-tree-generator/lowpoly-tree-generator.zip` (JavaScript 7모듈: CSG 용접 트렁크·뿌리·가지, 클러스터 캐노피, 아키타입 6종, 덩굴 옵션, GLB 내보내기)
- 제작: Rand Monster contributors / 라이선스: MIT / 원본: https://github.com/pajama-studio/lowpoly-tree-generator
- 비고: three·three-bvh-csg·three-mesh-bvh 의존(모두 MIT). node --test 21개 통과(2026-11-23). 생성 샘플은 assets-3d-lowpoly-2 lowpoly-tree-samples

### Geometry Painter 표면 페인팅·절차적 3D 코드
- 파일: `geometry-painter-threejs/geometry-painter-threejs.zip` (TypeScript 24개: 표면 스트로크 페인팅 모드 시스템, 크리스탈·용암균열·오로라·발광산호 4모드, BVH 피킹·리샘플·컬링 배관, 단일 메커니즘 데모 10종)
- 제작: mohamedachrefelouafi / 라이선스: MIT / 원본: https://github.com/achrefelouafi/GeometryPainterThreeJS
- 비고: 모델·텍스처 없는 코드 전용(WebGPU, WebGL2 폴백). npm run build 통과, WebGL2 렌더 확인(2026-11-23)

### Procedural Animals 절차적 동물 24종 코드 (three.js)
- 파일: `procedural-animals-threejs/procedural-animals-threejs.zip` (JavaScript 239파일 + 타입 선언: SDF 몸 조각·자동 리그/스킨·털/깃털/비늘·IK 보행/액션, 24종 6바디플랜, bake CLI 포함)
- 제작: Majid Manzarpour and procedural-animals contributors / 라이선스: MIT / 원본: https://github.com/majidmanzarpour/threejs-procedural-animals
- 비고: 모델·텍스처·애니메이션 클립 없는 코드 전용(실행 시 생성). node tools/test.mjs 24종 통과(2026-11-23). 베이크 샘플 6종은 assets-3d-lowpoly-2 procedural-animal-samples

### Elemental Sandbox 스킬 VFX 코드 모듈 (Three.js·GLSL)
- 파일: `elemental-sandbox-ability-vfx/elemental-sandbox-ability-vfx.zip` (JavaScript·GLSL src 전체(archive 제외): 스킬 7종(Pyre·ElectricalSphere·Portal·FirePortal·Kraken·Earth·AetherRing)·기반/매니저·GLSL 머티리얼 17종·이펙트/파티클 라이브러리)
- 제작: mohamedachrefelouafi / 라이선스: MIT / 원본: https://github.com/achrefelouafi/LinearAbilityExtThreeJS
- 비고: 참고용 원본 코드. MIT 전문 동봉. Mixamo FBX·diffuse.png(재배포 금지), textures.glb(출처 불명)는 제외

### Ultra Elements 원소 주문 VFX 코드 39종 (Three.js·WebGL2)
- 파일: `ultra-elements-spell-vfx/ultra-elements-spell-vfx.zip` (JavaScript/GLSL: 원소 주문 29모듈·폼 포함 39종, FLIP 유체·연소 솔버·레이마칭 볼륨·중력 렌즈, elements.js 어댑터, spells.json 411설정)
- 제작: Humpalumps (Ultra Elements), 데모 어댑트: Patch / 라이선스: MIT / 원본: https://github.com/Humpalumps/ultra-elements
- 비고: 텍스처·모델·사운드 없이 전량 코드 생성. three 0.186.1 고정, 주문 로딩은 Vite import.meta.glob. MIT 전문 동봉

### AbilityCasting 시네마틱 주문 VFX 코드 9종 (Three.js·GLSL)
- 파일: `abilitycasting-spell-vfx/abilitycasting-spell-vfx.zip` (JavaScript·GLSL src 전체(archive 제외): 주문 9종(Abyssal Maw·Chains of Penance·Dragonfire Circle·Stormheart Gyroscope·Amethyst Verdict·Astral Tome·Wildroot Reliquary·Starbreaker Lance·Astral Fang)·기반/매니저·GPU 파티클·GLSL 머티리얼·래그돌·포스트 체인·조준 인디케이터·VFX 에디터)
- 제작: mohamedachrefelouafi / 라이선스: MIT / 원본: https://github.com/achrefelouafi/AbilityCastingThreeJS
- 비고: 참고용 원본 코드. MIT 전문 동봉. Mixamo FBX·diffuse.png(재배포 금지), Sketchfab 모델 dragon·gyroscope(원라이선스 불명), 출처 미확인 텍스처는 제외. npm run build 통과(2026-11-23). 자작 모델은 assets-3d-lowpoly-2 abilitycasting-models

### 00GameDevs 마법 VFX Starter 5종 (Three.js·WebGL2)
- 파일: `00gamedevs-vfx-starter/00gamedevs-vfx-starter.zip`
- 제작: 00GameDevs (@00vchannel) / 라이선스: MIT / 원본: https://patch.gg/00vchannel/00gamedevs-vfx-starter
- 비고: 마법 VFX 5모듈 원본: 암흑 사슬 폭발·공간 참격·블랙홀·황금 사슬 비·성유물 강림. 외부 텍스처·모델·음원 없음. three 0.187.0/WebGL2 필요. MIT 고지·통합 가이드·SHA256 매니페스트·실행 샘플 동봉. npm build 및 5종 렌더/생명주기 확인. Patch helper·브랜드·게임 아트 제외. 모바일 성능 미검증.

### Long Wind 절차적 환경 생성 코드 (Three.js)
- 파일: `long-wind-env-gen/long-wind-env-gen.zip` (JavaScript 70파일: 지형·풀·죽림·마을·하늘·날씨 절차적 생성, world+levels+fx+core)
- 제작: jbang2004 / 라이선스: MIT / 원본: https://github.com/jbang2004/long-wind (한글판: https://github.com/sigco3111/long-wind)
- 비고: 모델·텍스처 없이 환경 전량을 코드로 생성. 캐릭터·전투·UI 코드와 검술 포즈 데이터는 제외. world/citizens.js(군중 배치)는 제외된 character 모듈 의존으로 미수록. 나머지 모듈 import는 팩 안에서 닫히고 외부 의존은 three.js뿐. MIT 전문 LICENSE.txt 동봉. 참고용 원본 코드

### Long Wind WebAudio 음악·효과음 합성 코드
- 파일: `long-wind-audio-synth/long-wind-audio-synth.zip` (JavaScript 17파일: 합성 엔진·전통 악기 톤·생성 악곡·검술 효과음·환경음·날씨음·군중·음성·IR + 실행 의존 core 5종)
- 제작: jbang2004 / 라이선스: MIT / 원본: https://github.com/jbang2004/long-wind (한글판: https://github.com/sigco3111/long-wind)
- 비고: 녹음 음원 없이 전량 합성(원작 저장소 오디오 파일 0개). 실행에 필요한 core 모듈 5종(bus·globals·wind·noise·glsl, 모두 MIT)을 core/에 동봉. 외부 의존은 three.js(audio.js)뿐. MIT 전문 LICENSE.txt 동봉. 참고용 원본 코드

### Cold Smoke 절차적 인체 생성 코드 (Human)
- 파일: `cold-smoke-human-body/cold-smoke-human-body.zip` (JavaScript 11파일+빌드 스크립트: 체형 파라미터→59본 스켈레톤·근육 볼륨·서피스넷 메쉬·LBS/DQS 스키닝·모션 클립 샘플링)
- 제작: Huisky / 라이선스: MIT / 원본: https://github.com/huiskylabs/cold-smoke
- 비고: 모델·텍스처 파일 0개, 인체 전량 코드 생성. ANSUR II 등 공개 피팅 상수만 내장(원시 데이터 미포함), 09a MakeHuman 참조 몸은 CC0. 실제 영상 기반 모캡 데이터는 권리 확인 보류로 미수록(없어도 동작). Node 단독 실행으로 몸 메쉬 12,986정점·참조 몸 13,380정점·모션 샘플링 확인(2026-11-24), 브라우저·게임 연결 미검증. MIT 전문 LICENSE.txt 동봉. 참고용 원본 코드

### Cold Smoke WebAudio 음악·효과음 합성 코드
- 파일: `cold-smoke-audio-synth/cold-smoke-audio-synth.zip` (JavaScript 2파일+실행 의존 core 2종: 합성 효과음·5레이어 생성형 어댑티브 음악)
- 제작: Huisky / 라이선스: MIT / 원본: https://github.com/huiskylabs/cold-smoke
- 비고: 녹음 음원 0개 전량 합성, Web Audio 전용. Sound는 게임 상태를 매 프레임 입력받는 구조라 통합 어댑터 필요(INTEGRATION.md 동봉), Music은 거의 독립. 브라우저 단독 실행 미검증. MIT 전문 LICENSE.txt 동봉. 참고용 원본 코드

### Cold Smoke SDF 메쉬 생성 코드 (Surface Nets)
- 파일: `cold-smoke-sdf-mesher/cold-smoke-sdf-mesher.zip` (JavaScript 1파일: SDF 라이브러리(sd)+내로우밴드 서피스넷 메셔(meshSDF)+파라메트릭 메쉬 빌더(meshBuilder))
- 제작: Huisky / 라이선스: MIT / 원본: https://github.com/huiskylabs/cold-smoke
- 비고: 외부 의존 0·게임 전역 참조 0. Node 단독 실행으로 SDF→메쉬 16,722정점 생성 확인(2026-11-24), 렌더 파이프라인 연결 미검증(정점 10float 커스텀 레이아웃). MIT 전문 LICENSE.txt 동봉. 참고용 원본 코드

### Dead Precinct WebAudio 합성 효과음 26종·음악 3곡 코드
- 파일: `dead-precinct-audio-synth/dead-precinct-audio-synth.zip` (JavaScript 1파일 발췌: 효과음 26종·생성형 음악 3곡·컨볼버 리버브·덕킹·방별 환경음)
- 제작: Bao5ye / 라이선스: MIT / 원본: https://github.com/Bao5ye/dead-precinct (한글판: https://github.com/sigco3111/dead-precinct-ko)
- 비고: 녹음 음원 0개 전량 합성(원작 README 자작 명시). 포먼트 보컬·노이즈·서브사인 합성, dread 60bpm/safe 66bpm/boss 140bpm. 게임 결합 원본 발췌(참고용, INTEGRATION.md 동봉). 원작은 1998년작 서바이벌 호러 비상업 팬 오마주 선언. MIT 전문 LICENSE.txt 동봉

### Dead Precinct PS1 WebGL 렌더러 코드
- 파일: `dead-precinct-ps1-renderer/dead-precinct-ps1-renderer.zip` (JavaScript 1파일 발췌: PS1 셰이더·지오메트리 파이프라인·draw3 배경 합성·CRT 마감)
- 제작: Bao5ye / 라이선스: MIT / 원본: https://github.com/Bao5ye/dead-precinct (한글판: https://github.com/sigco3111/dead-precinct-ko)
- 비고: 외부 라이브러리 없는 WebGL1 렌더러(버텍스 스냅·어파인 매핑·15비트 디더링·절차적 표면 7종·프리렌더 배경 깊이 합성 3패스). 320×240 타깃. 게임 결합 원본 발췌(참고용, INTEGRATION.md 동봉). 배경 팩은 assets-2d-pixel dead-precinct-backgrounds. MIT 전문 LICENSE.txt 동봉

### Lighthouse Cup OKLab 90색 디더링 픽셀 후처리 코드
- 파일: `lighthouse-cup-oklab-dither-pipeline/lighthouse-cup-oklab-dither-pipeline.zip` (JavaScript 1파일 발췌 343행: engine/dither.js)
- 제작: Aizzul Luqman (README 표기 gemini-4-carbon) / 라이선스: MIT / 원본: https://github.com/itsLucas02/lighthouse-cup (한글판: https://github.com/sigco3111/lighthouse-cup-ko)
- 비고: 단일 index.html 영문판(커밋 d147523)에서 잘라낸 발췌, 참고용. 단독 브라우저 실행 미검증, 통합 방법은 INTEGRATION.md. 녹음·이미지 등 파일 에셋 없음. MIT 전문 LICENSE.txt 동봉

### Lighthouse Cup WebAudio 관중·타격음 합성 코드
- 파일: `lighthouse-cup-webaudio-synth/lighthouse-cup-webaudio-synth.zip` (JavaScript 1파일 발췌 167행: engine/soundfx.js)
- 제작: Aizzul Luqman (README 표기 gemini-4-carbon) / 라이선스: MIT / 원본: https://github.com/itsLucas02/lighthouse-cup (한글판: https://github.com/sigco3111/lighthouse-cup-ko)
- 비고: 단일 index.html 영문판(커밋 d147523)에서 잘라낸 발췌, 참고용. 단독 브라우저 실행 미검증, 통합 방법은 INTEGRATION.md. 녹음·이미지 등 파일 에셋 없음. MIT 전문 LICENSE.txt 동봉

### Lighthouse Cup 체육관 코트·네트·리깅 선수 생성 코드
- 파일: `lighthouse-cup-hall-textures-and-rig/lighthouse-cup-hall-textures-and-rig.zip` (JavaScript 1파일 발췌 512행: engine/hall.js)
- 제작: Aizzul Luqman (README 표기 gemini-4-carbon) / 라이선스: MIT / 원본: https://github.com/itsLucas02/lighthouse-cup (한글판: https://github.com/sigco3111/lighthouse-cup-ko)
- 비고: 단일 index.html 영문판(커밋 d147523)에서 잘라낸 발췌, 참고용. 단독 브라우저 실행 미검증, 통합 방법은 INTEGRATION.md. 녹음·이미지 등 파일 에셋 없음. MIT 전문 LICENSE.txt 동봉

### Lighthouse Cup 배구 매치 시뮬레이션 엔진·시드 로스터 코드
- 파일: `lighthouse-cup-volleyball-sim-engine/lighthouse-cup-volleyball-sim-engine.zip` (JavaScript 1파일 발췌 1969행: engine/volleyball.js)
- 제작: Aizzul Luqman (README 표기 gemini-4-carbon) / 라이선스: MIT / 원본: https://github.com/itsLucas02/lighthouse-cup (한글판: https://github.com/sigco3111/lighthouse-cup-ko)
- 비고: 단일 index.html 영문판(커밋 d147523)에서 잘라낸 발췌, 참고용. 단독 브라우저 실행 미검증, 통합 방법은 INTEGRATION.md. 녹음·이미지 등 파일 에셋 없음. MIT 전문 LICENSE.txt 동봉

### Small Magic 주문 VFX·초원 월드 코드
- 파일: `small-magic-spell-vfx/small-magic-spell-vfx.zip` (JavaScript: 불·냉기·바람·폭발·블랙홀·토네이도·시간 되감기·번개·돌벽·풀·초원 월드)
- 제작: Patch (@blendi) / 라이선스: MIT / 원본: https://patch.gg/games/blendi/small-magic
- 비고: 모든 그래픽이 코드. 게임과 결합된 참고용 원본. Mixamo 마법사·Sonniss 녹음·AI 그림 UI 제외

### Small Magic 파괴 물리 코드
- 파일: `small-magic-destruction/small-magic-destruction.zip` (조각으로 짓는 구조물 빌더, 파괴 처리, 마을 건물, 벤더링된 three-avbd)
- 제작: Patch (@blendi), Steven Bobyn (three-avbd) / 라이선스: MIT / 원본: https://patch.gg/games/blendi/small-magic
- 비고: three-avbd의 LICENSE·THIRD_PARTY_NOTICES 동봉, vite alias 필요

### Small Magic 합성 사운드 엔진
- 파일: `small-magic-sound-synth/small-magic-sound-synth.zip` (sound.js, music.js: 주문·불·발소리·환경음 전량 WebAudio 합성)
- 제작: Patch (@blendi) / 라이선스: MIT / 원본: https://patch.gg/games/blendi/small-magic
- 비고: 녹음 없이 코드만 수록(원작이 덧입히는 Sonniss 녹음은 재배포 금지라 제외)

### Don't Look Away 석조 예배당·천사 시야 판정 코드 (Three.js·TypeScript)
![미리보기](dont-look-away-chapel-code/preview.png)
- 파일: `dont-look-away-chapel-code/dont-look-away-chapel-code.zip`
- 제작: Blendi Bylygbashi (Patch @blendi), Majid Manzarpour (Dungeon Forge) / 라이선스: MIT / 원본: https://patch.gg/games/blendi/dont-look-away
- 비고: stone/stonework(석재 셰이더·기둥·리브·포장), contact-shadows, flashlight·illumination, angels·visibility(보이는 동안 멈추는 천사, 반사 포함 시야 판정), temporal, navigation(길찾기), horror, audio(코드 합성 소리), power-cabinet, world(예배당 구성) 등 src 전체 TS 1,900줄

### Bastionfall 합성 사운드·음악 엔진 (WebAudio)
![미리보기](bastionfall-audio-synth/preview.png)
- 파일: `bastionfall-audio-synth/bastionfall-audio-synth.zip` (JavaScript 2개: 효과음 합성·믹서 audio.js, 코드 생성 음악 music.js)
- 제작: Chris Edwards / 라이선스: MIT / 원본: https://github.com/ChrisEdwards/bastionfall
- 비고: 녹음 파일 없이 전량 실행 중 합성. 원작 영문 소스 수록. 구문 검사 통과, 브라우저 재생 미검증

### Bastionfall 절차적 타워·몬스터 3D 모델 코드 (three.js)
![미리보기](bastionfall-tower-monster-models/preview.png)
- 파일: `bastionfall-tower-monster-models/bastionfall-tower-monster-models.zip` (JavaScript 2개: 타워 5종·몬스터 빌더·애니메이션 models.js, 절차적 텍스처 textures.js)
- 제작: Chris Edwards / 라이선스: MIT / 원본: https://github.com/ChrisEdwards/bastionfall
- 비고: 모델·텍스처 파일 없이 코드로 생성. three 0.187 필요. 단독 실행 미검증

### Bastionfall 하늘섬 헥스 월드·지형·이펙트 코드 (three.js)
![미리보기](bastionfall-world-terrain-fx/preview.png)
- 파일: `bastionfall-world-terrain-fx/bastionfall-world-terrain-fx.zip` (JavaScript 7개: 헥스 좌표·경로·설정, 고도 지형, 월드 배치, 파티클 이펙트, 블룸 후처리)
- 제작: Chris Edwards / 라이선스: MIT / 원본: https://github.com/ChrisEdwards/bastionfall
- 비고: world.js가 타워·몬스터 모델 팩의 models.js·textures.js를 import. 단독 실행 미검증

### 털실 행성 툰 셰이더·종이→컬러 부활·하늘 코드
- 파일: `yarn-planet-toon-art/yarn-planet-toon-art.zip` (툰 셰이딩+잉크 외곽선, 종이에서 색이 살아나는 부활 효과, 물, 천체·하늘)
- 제작: Maker Jackie / 라이선스: MIT / 원본: https://github.com/makerjackie/yarn-planet
- 비고: 코드 전용. 다른 모듈 import로 단독 빌드 미검증. 참고용 원본

### 털실 행성 털실 실 시스템 코드
- 파일: `yarn-planet-thread-system/yarn-planet-thread-system.zip` (털실 코드(cord)·경로·소품·소켓·셰이더로 실을 이어 가는 퍼즐 기구)
- 제작: Maker Jackie / 라이선스: MIT / 원본: https://github.com/makerjackie/yarn-planet
- 비고: 코드 전용. 다른 모듈 import로 단독 빌드 미검증. 참고용 원본

### 털실 행성 합성 음악·효과음 엔진
- 파일: `yarn-planet-audio-synth/yarn-planet-audio-synth.zip` (WebAudio 합성 음악·효과음·환경음·음악 이론 유틸; 녹음 파일 없음)
- 제작: Maker Jackie / 라이선스: MIT / 원본: https://github.com/makerjackie/yarn-planet
- 비고: 코드 전용. 다른 모듈 import로 단독 빌드 미검증. 참고용 원본

### 털실 행성 절차적 캐릭터 코드
- 파일: `yarn-planet-character-toolkit/yarn-planet-character-toolkit.zip` (휴머노이드·고양이 파츠, 애니메이터, 스킨, 재질을 코드로 생성하는 캐릭터 도구)
- 제작: Maker Jackie / 라이선스: MIT / 원본: https://github.com/makerjackie/yarn-planet
- 비고: 코드 전용. 다른 모듈 import로 단독 빌드 미검증. 참고용 원본

### VFX Shots 시네마틱 주문 VFX 10종 (Three.js WebGPU·TSL)
- 파일: `vfx-shots-spells-gen2/vfx-shots-spells-gen2.zip`
- 제작: mohamedachrefelouafi / 라이선스: MIT / 원본: https://github.com/achrefelouafi/VFXPlaygroundGen2ThreeJS
- 비고: 주문 10종(Prism Cathedral·Mercury Hydra·Solar Lotus·Chrono Fracture·Aurora Leviathan·Sand Djinn·Cryo Dendrite Nova·Abyssal Spore Bloom·Orbital Lance·Banshee Requiem)과 코어·이펙트·셰이더·파티클·포스트프로세싱·VFX 에디터(lil-gui) 소스 참고용 원본. 동봉 GLB 4개(cathedral·whale·wraith·djinn)는 저장소 blender/build_*.py 스크립트로 생성된 자작물로 판단(README에 명시 문구는 없음), 저장소 MIT 하에 포함. 제외: Mixamo류 캐릭터 FBX(Idle·cast1~3·dummy.fbx)·diffuse.png(출처 불명·재배포 불확실), cathedral 텍스처 4장(출처 확인 불가), spruit_sunrise.hdr(출처 표기 없음; Poly Haven CC0는 이미 별도 수록), contact/p.jpg(용도 불명), docs/screenshots(미리보기만). npm 의존 미번들, 빌드 미검증

### VFX Shots 2 시네마틱 주문 VFX 10종 (Three.js GLSL)
- 파일: `vfx-shots-2-spells-gen2/vfx-shots-2-spells-gen2.zip`
- 제작: mohamedachrefelouafi / 라이선스: MIT / 원본: https://github.com/achrefelouafi/VFXPlayground2Gen2ThreeJS
- 비고: 주문 10종(Ink Kraken·Event Horizon·Tempest Crown·Paper Dragon·Thousand Blades·Blood Eclipse·Glitch Cascade·Sakura Tempest·Starfall Barrage·Maelstrom Tide)과 코어·이펙트·셰이더·파티클·포스트프로세싱·VFX 에디터(lil-gui) 소스 참고용 원본. 제외: Mixamo류 캐릭터 FBX(Idle·cast1~3·dummy.fbx)·diffuse.png(출처 불명·재배포 불확실), cathedral 텍스처 4장(출처 확인 불가), spruit_sunrise.hdr(출처 표기 없음; Poly Haven CC0는 이미 별도 수록), contact/p.jpg(용도 불명), docs/screenshots(미리보기만). npm 의존 미번들, 빌드 미검증

### Twin Rails WebAudio 합성 사운드 엔진 (MIT)
- 파일: `twin-rails-audio-synth/twin-rails-audio-synth.zip` (84-audio(믹서 그래프·음성 한도·시작/일시정지 정책) + 92-sound(전량 합성 효과음·위치 기반 앰비언스·놀이공원 오르간 음악). javascript 스크립트)
- 제작: Twin Rails Park Tycoon contributors (일부 Lift Hill Tycoon contributors) / 라이선스: MIT / 원본: https://github.com/flatpanda/twin-rails
- 비고: 84-audio(믹서 그래프·음성 한도·시작/일시정지 정책) + 92-sound(전량 합성 효과음·위치 기반 앰비언스·놀이공원 오르간 음악). 샘플 없이 코드만으로 동작. 단독 실행 미검증, 게임 결합 참고용

### Twin Rails 공원 지형·맵 생성기 (MIT)
- 파일: `twin-rails-park-terrain-gen/twin-rails-park-terrain-gen.zip` (16/17-mapgen(시나리오 맵 스타일 생성: 릴리프·수면·지표 믹스·소유/매각 구역), 30-terrain(지형 편집·높이 연산), 14-grass(잔디 식생). javascript 스크립트)
- 제작: Twin Rails Park Tycoon contributors / 라이선스: MIT / 원본: https://github.com/flatpanda/twin-rails
- 비고: 16/17-mapgen(시나리오 맵 스타일 생성: 릴리프·수면·지표 믹스·소유/매각 구역), 30-terrain(지형 편집·높이 연산), 14-grass(잔디 식생). 순수 JS, 외부 에셋 없음. 단독 실행 미검증, 참고용

### Twin Rails 클래식 아이소메트릭 놀이기구·풍경 픽셀아트 코드 (MIT)
- 파일: `twin-rails-classic-ride-art/twin-rails-classic-ride-art.zip` (클래식 스킨 아이소메트릭 렌더러: 지형 타일·풍경(나무/분수 등)·플랫라이드·트랙(코스터) 그리기 코드. javascript 스크립트)
- 제작: Twin Rails Park Tycoon contributors (일부 Lift Hill Tycoon contributors) / 라이선스: MIT / 원본: https://github.com/flatpanda/twin-rails
- 비고: 클래식 스킨 아이소메트릭 렌더러: 지형 타일·풍경(나무/분수 등)·플랫라이드·트랙(코스터) 그리기 코드. 텍스처 없이 전부 코드로 그림. Lift Hill Tycoon 아트 코드 계승(파일 내 표기). 단독 실행 미검증, 참고용

### VIBEVILLE 해안 마을 절차적 3D 코드 (MIT)
- 파일: `vibeville-coastal-town-code/vibeville-coastal-town-code.zip` (TypeScript ~3,800행, Three.js 단일 의존: 건물·항구·식생·캐릭터(여행자·거위 무리·양)·구아슈 붓터치 머티리얼·반사 수면·구름/하늘·낮/황혼/밤 조명. 실행 스캐폴딩+모듈 미리보기 예제 포함)
- 제작: MakerJackie / 라이선스: MIT / 원본: https://github.com/makerjackie/vibeville-remake
- 비고: 외부 모델·텍스처 없이 코드로 생성하는 해안 마을. Danny Postma 원작의 비공식 리메이크라 장면 디자인·콘셉트는 원작자 소유 — 모듈 단위 재사용만 권장. 원작자 저작물(refs/·shots/ 비교 이미지·reference-grid)과 원작 재현 프롬프트(remake-kit·src/remake)는 미수록. vite dev 실행 확인(2026-12-09, 헤드리스 렌더)

### 던전 포지 절차 생성 던전 3D 모델·텍스처 코드 (MIT)
- 파일: `dungeonforge-procedural-dungeon-models/dungeonforge-procedural-dungeon-models.zip` (JavaScript ~3,500행, Three.js: 벽·문·가구·함정·보물·몬스터·횃불·불꽃과 캔버스 절차 텍스처, 5 ft 격자 기준)
- 제작: Eduardo Morais / 라이선스: MIT / 원본: https://github.com/edmorais/DungeonForge

### 던전 포지 WebAudio 환경음·효과음 합성 코드 (MIT)
- 파일: `dungeonforge-webaudio-ambience/dungeonforge-webaudio-ambience.zip` (JavaScript 141행, 의존성 없음: 바람·불·벌레·물방울·울림 환경음과 효과음, 녹음 파일 없음)
- 제작: Eduardo Morais / 라이선스: MIT / 원본: https://github.com/edmorais/DungeonForge

### 던전 포지 풍경·하늘·지형 코드 (MIT)
- 파일: `dungeonforge-landscape-sky-code/dungeonforge-landscape-sky-code.zip` (JavaScript, Three.js: 풍경 프리셋·하늘·시간대 조명·지형 구멍 마스크·인스턴싱 배치)
- 제작: Eduardo Morais / 라이선스: MIT / 원본: https://github.com/edmorais/DungeonForge
- 비고: 다른 던전 포지 모듈(위 3D 모델 팩)에 의존, 단독 빌드 불가

### Cinderwatch WebAudio 합성 효과음 31종·환경음·생성형 음악 코드
- 파일: `cinderwatch-audio-synth/cinderwatch-audio-synth.zip` (JavaScript 1파일 독립(src/80-audio.js 620행) + demo.html + 캡처 테스트: 효과음 31종·불/바람 환경음·긴장도 반응 생성형 음악 전량 합성)
- 제작: kevintngo / 라이선스: MIT / 원본: https://github.com/kevintngo/cinderwatch (한글판: https://github.com/sigco3111/cinderwatch)
- 비고: 녹음 음원 0개 전량 합성. 헤드리스 Chrome 독립 실행 검증(31종 무음 없음, 오류 0, 2026-12-15; 파형 측정이며 청취 검증 아님). MIT 전문 LICENSE.txt 동봉

### Cinderwatch 절차적 몬스터 27종·보스 6종·타워 4종 생성 코드 (three.js)
- 파일: `cinderwatch-creatures-towers/cinderwatch-creatures-towers.zip` (JavaScript: 핵심 4파일(리그·바이어리·타워·몬스터) + 실행용 엔진 10파일 + three.js r170 + demo: 몬스터 27종(보스 6)·타워 4종(3단계)·보병·투사체)
- 제작: kevintngo / 라이선스: MIT / 원본: https://github.com/kevintngo/cinderwatch (한글판: https://github.com/sigco3111/cinderwatch)
- 비고: 원작 UI·AI·웨이브·오디오 없이 독립 실행 검증(몬스터 27종 구동·타워 업그레이드, 예외 0, 2026-12-15). 게임 규칙 미포함, 이식 시 UI/sfx 스텁 필요(INTEGRATION.md). 한글 이름은 한글판 기준. MIT 전문 LICENSE.txt 동봉

### Cinderwatch 절차적 지형·텍스처·바이옴·날씨·이펙트 생성 코드 (three.js)
- 파일: `cinderwatch-world-fx/cinderwatch-world-fx.zip` (JavaScript: 지형·바이옴 5종·텍스처 11층·소품·식생·날씨·FX·조명·후처리 렌더러 + three.js r170 + demo)
- 제작: kevintngo / 라이선스: MIT / 원본: https://github.com/kevintngo/cinderwatch (한글판: https://github.com/sigco3111/cinderwatch)
- 비고: 원작 게임 로직 없이 독립 실행 검증(바이옴 5종 실행·육안, 폭발 FX, 오류 0, 2026-12-15). 게임 규칙·UI 미포함. MIT 전문 LICENSE.txt 동봉

### 미코노스 아이소메트릭 아일랜드 빌더 엔진 코드 (MIT)
- 파일: `mykonos-iso-engine-code/mykonos-iso-engine-code.zip` (순수 JS ES 모듈 ~5,200행, 무의존·무벌들: IsoGrid 좌표 변환, O(1) 점유 타일맵, 4계층 캐시 고DPI 렌더러, PNG 스프라이트 파이프라인+절차적 복셀 폴백, 마우스·터치·키보드 입력, 팔레트 UI, WebAudio 라우팅, localStorage 자동저장. index.html+styles.css 스캐폴딩 포함)
- 제작: boona13 / 라이선스: MIT / 원본: https://github.com/boona13/mykonos-island-voxels
- 비고: 스프라이트 PNG 111종은 assets-2d-pixel `mykonos-island-sprites` 팩에 별도 수록. OGG 음향 8개는 권리 정보 없어 미수록. PNG 없이도 절차적 폴백으로 그리므로 zip만으로 실행됨(미검증). MIT 전문 LICENSE-SOURCE.txt 동봉. 미리보기는 원작자 디자인 목업
