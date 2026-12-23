# ROYAL HOOLA — Android APK 자동 빌드 키트 (v12)

코딩이나 Android Studio 설치 없이 GitHub에서 3분 만에 테스트용 `.apk` 설치 파일을 뽑는 패키지입니다.

## 사용 순서
1. GitHub에서 새 저장소(Repository)를 하나 만듭니다. (예: `royal-hoola-apk`, Public/Private 모두 가능)
2. 이 ZIP 파일의 압축을 풀고, 안의 모든 파일(`www/`, `package.json`, `capacitor.config.json`, `.github/`)을 저장소에 업로드(Commit)합니다.
   - **주의:** `.github` 숨김 폴더 안의 `workflows/build-apk.yml`까지 반드시 함께 올라가야 합니다.
3. 저장소 상단 **`Actions`** 탭을 클릭합니다.
   - 자동 실행되지 않았다면 왼쪽 **`Build Royal Hoola Debug APK`** → 오른쪽 **`Run workflow`** 버튼을 누릅니다.
4. 약 2~3분 뒤 초록색 체크 표시(성공)가 뜨면 해당 항목을 클릭하고, 맨 아래 **Artifacts**에서 **`royal-hoola-debug-apk`**를 다운로드합니다.
5. 압축을 풀어 나온 **`app-debug.apk`**를 갤럭시 폰으로 옮겨 설치하면 완료! (출처를 알 수 없는 앱 허용 체크)
