# Pomodoro & White Noise Studio

단일 HTML 파일로 바로 실행할 수 있는 웹 기반 뽀모도로 타이머 및 백색소음 믹서입니다. 외부 음원 파일 없이 **Web Audio API**만으로 환경음을 합성하여 오프라인 환경에서도 동작합니다.

## 주요 기능
- **뽀모도로 타이머**: 집중 / 짧은 휴식 / 긴 휴식 모드 전환 및 시간 직접 조절 (`-` / `+`)
- **Web Audio API 사운드 엔진**:
  - 장작불 (저역 화로 잔향 + 불규칙 크래클 버스트 합성)
  - 도서관 백색소음 (밴드패스 필터 적용)
  - 빗소리 (로우패스 노이즈)
  - 원클릭 사운드 프리셋 및 개별 볼륨 믹싱
- **테마 & 기록 저장**: 다크/화이트 모드 전환 및 오늘의 집중 통계 `localStorage` 유지
- **백그라운드 정확도 보정**: `endTime` 기준 남은 시간 계산 및 토스트/브라우저 알림 지원

## 기술 스택
- HTML5, CSS3 (CSS Variables 기반 테마)
- Vanilla JavaScript (Web Audio API, localStorage, Notification API)

## 실행 방법
`pomodoro_sound_app.html` 파일을 다운로드한 뒤 브라우저에서 바로 열거나 GitHub Pages로 배포하여 사용합니다.
