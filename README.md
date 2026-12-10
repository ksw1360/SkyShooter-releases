# SkyShooter releases

SkyShooter 배포 파일(PC zip, Android APK)과 `version.json` 만 올리는 저장소입니다. 소스 코드는 여기 없습니다.

- 최신 버전 받기: [Releases](https://github.com/ksw1360/SkyShooter-releases/releases/latest)
- 게임은 시작할 때 이 저장소의 최신 릴리스(GitHub API `releases/latest` 의 `tag_name`)를 확인해서,
  지금 버전보다 새 버전이 있으면 타이틀 화면에 다운로드 버튼을 띄웁니다.

## 다운로드 (최신 버전: v0.3.1)

| 플랫폼 | 받기 | 설치 |
|---|---|---|
| Windows (64비트) | [SkyShooter-Windows.zip](https://github.com/ksw1360/SkyShooter-releases/releases/latest/download/SkyShooter-Windows.zip) | 압축을 풀고 `SkyShooter.exe` 실행 |
| Android (8.0 이상, arm64) | [SkyShooter-Android.apk](https://github.com/ksw1360/SkyShooter-releases/releases/latest/download/SkyShooter-Android.apk) | APK 를 열어 설치 (알 수 없는 앱 설치 허용 필요) |

- 링크는 항상 최신 릴리스의 파일을 받습니다. 변경 내용, SHA256, 크레딧은 [릴리스 노트](https://github.com/ksw1360/SkyShooter-releases/releases/latest) 참고
- Android: v0.3.0 이후 버전이 깔려 있으면 그 위에 그대로 업데이트됩니다. v0.3.0 보다 이전 테스트 버전은 지우고 설치하세요 (v0.3.0 부터 정식 키로 서명)

## 새 버전 올리는 법
1. 게임 프로젝트 설정의 버전(`Config/DefaultGame.ini` 의 `ProjectVersion`)을 올리고 빌드
2. 여기서 새 릴리스 만들기: 태그 `v<버전>` (예: `v0.3.0`), PC zip 과 APK 첨부
3. `version.json` 의 `version` 도 같은 값으로 고침
4. ## 피드백
플레이해 보시고 버그나 의견을 남겨 주세요 🙏
👉 [피드백 남기기](https://docs.google.com/forms/d/1ranGTml563_ncSp0z0dJStL3AzjiuW7zE282pj561AU/viewform)
