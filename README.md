# AR Star Motion ✨⚡

실시간 웹캠 손 모션 인식(MediaPipe `HandLandmarker`)을 활용한 단일 HTML 파일 기반 AR 인터랙션 웹앱입니다.

- **라이브 실행 (GitHub Pages)**: https://ahnhyungjin.github.io/ar-finger-stars/

## 주요 제스처 기능
- **🖐️ 손가락 하나 펼치기**: 접힌 손가락을 하나 펼칠 때마다 손끝에서 빛나는 별이 1개씩 생성됩니다. (총 10개, 10개 완성 시 별자리 피날레 효과)
- **✊ 주먹 쥐기**: 주먹을 잠깐 쥐면 화면의 모든 별이 별가루와 함께 사라집니다.
- **⚡ 주먹 3초 유지 → 손바닥 펴기**: 주먹을 3초 이상 유지하면 손 주위를 번개가 회전하며, 손바닥을 활짝 펴면 방사형 번개 대폭발이 발동합니다.
- **데모 모드 지원**: 웹캠이 없는 환경에서도 `데모` 모드(또는 키보드 `Space` / `F` / `E`)로 모든 기능을 체험할 수 있습니다.

## 기술 스택
- 단일 HTML 파일 (`index.html` / `ar-finger-stars.html`)
- `@mediapipe/tasks-vision@1.3.0` (`HandLandmarker`)
- HTML5 Canvas 2D + Web Audio API 합성 효과음
