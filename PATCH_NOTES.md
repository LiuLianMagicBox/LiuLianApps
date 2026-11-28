# 更新紀錄

## Android 專案獨立發佈（2026-11-29）

- Android App、測試同 Gradle wrapper 由 `LiuLianBot` 搬到 `LiuLianApps`。可以喺儲存庫根目錄直接開啟 Android Studio 或執行 Gradle。
- Android CI 會執行單元測試、Lint 同 Debug APK 建置，並上載 APK 同驗證報告。[Android 工作流程](https://github.com/LiuLianMagicBox/LiuLianApps/actions/workflows/android.yml) · [搬遷前嘅 Android 原始碼](https://github.com/LiuLianMagicBox/LiuLianBot/tree/c382bfc8b910d045513699a087460093e7e311ce/android-part)
