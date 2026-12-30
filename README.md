# 블 레이드 런처

블 레이드 서버(`hellparty.mcv.kr`) 전용 마인크래프트 1.21.11 Fabric 런처입니다.
[Helios Launcher](https://github.com/dscalzi/HeliosLauncher)를 바탕으로 만들었습니다.

설치 파일은 [Releases](https://github.com/llipp9983/blade-launcher/releases/latest)에서 받습니다.

## 런처 새 버전 내기

1. `package.json`의 `version`을 올리고 커밋합니다.
2. 같은 버전으로 태그를 만들어 푸시합니다. (예: `git tag v1.0.1`, `git push origin main v1.0.1`)
3. GitHub Actions가 설치 파일을 빌드해 Release에 올립니다. 설치된 런처는 켤 때와 30분마다 새 버전을 확인합니다.

모드와 서버 설정은 [blade-launcher-files](https://github.com/llipp9983/blade-launcher-files)에서 바꿉니다.
