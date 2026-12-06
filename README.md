# SkyShooter releases

SkyShooter 배포 파일(PC zip, Android APK)과 `version.json` 만 올리는 저장소입니다. 소스 코드는 여기 없습니다.

- 최신 버전 받기: [Releases](https://github.com/ksw1360/SkyShooter-releases/releases/latest)
- 게임은 시작할 때 이 저장소의 최신 릴리스(GitHub API `releases/latest` 의 `tag_name`)를 확인해서,
  지금 버전보다 새 버전이 있으면 타이틀 화면에 다운로드 버튼을 띄웁니다.

## 새 버전 올리는 법
1. 게임 프로젝트 설정의 버전(`Config/DefaultGame.ini` 의 `ProjectVersion`)을 올리고 빌드
2. 여기서 새 릴리스 만들기: 태그 `v<버전>` (예: `v0.3.0`), PC zip 과 APK 첨부
3. `version.json` 의 `version` 도 같은 값으로 고침
