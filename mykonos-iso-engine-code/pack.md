# 미코노스 아이소메트릭 아일랜드 빌더 엔진 코드 (MIT)

원작: Mykonos Island Voxels — https://github.com/boona13/mykonos-island-voxels (MIT).

## 내용 (zip)

- 순수 JavaScript ES 모듈 ~5,200행, 외부 라이브러리·번들러·빌드 없음 (index.html을 HTTP로 서빙하면 바로 실행)
- 14×14 아이소메트릭 격자 빌더 엔진: 화면↔셀 좌표 변환(IsoGrid), 지형+오브젝트 타일맵과 O(1) 점유 인덱스(TileMap), 배치 시스템(PlacementSystem)
- 레이어드 캐시 렌더러(Renderer): 배경/플랫폼/지형/정적 오브젝트 4개 캐시 캔버스를 합성하고 애니메이션 타일만 매 프레임 그림 — 정지 프레임 사실상 무비용, 고DPI(최대 3×) 캐시
- PNG 스프라이트 파이프라인(assetLoader·imageToAsset): PNG 로드→실루엣 추출→앵커 추론→6× 프리렌더→그림자 캔버스. PNG 없을 때 절차적 복셀 폴백 렌더러(voxelRenderer) 내장 — 스프라이트 없이도 동작
- 입력(InputManager): 마우스(클릭 배치·드래그 브러시·우클릭 삭제·Shift 팬·휠 줌) + 터치(탭·브러시·롱프레스 삭제·핀치 줌, iPhone 세이프에어리어) + 키보드 단축키
- UI(UIManager·Toolbar·AssetPalette·HUD): 카테고리 팔레트, 도구 모음, 모바일 적응 레이아웃
- WebAudio 효과음 라우팅(Audio, 디바운스 중첩 방지), localStorage 자동 저장(SaveSystem)
- 54종 에셋 정의(assetManifest·assetDefinitions): footprint·sizeScale·앵커·그림자 규칙

## 사용 참고

- 스프라이트 PNG는 assets-2d-pixel의 `mykonos-island-sprites` 팩에 별도 수록 (OGG 음향 8개는 권리 불명으로 미수집 — Audio.js는 파일만 교체하면 사용 가능)
- assetManifest가 `assets/*.png` 파일명을 참조하지만, 없으면 voxelRenderer 절차적 폴백으로 그리므로 zip만으로 실행됨 (미검증, 수집자 판단)
- 라이선스 MIT: 저작권·허가 고지 유지 (LICENSE-SOURCE.txt 동봉)

수집: 2026-12-16, Instinct (sigco3111 에셋 저장소)
