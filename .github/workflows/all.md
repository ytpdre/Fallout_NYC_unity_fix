jobs:
  build-apk:
    name: 构建金库版 APK
    runs-on: ubuntu-latest
    concurrency:
      group: vault-apk
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v4

      - name: 克隆 AtomGit 仓库的 Android 分支
        env:
          ATOMGIT_TOKEN: ${{ secrets.ATOMGIT_TOKEN }}
          GIT_TERMINAL_PROMPT: "0"
        run: |
          set -euo pipefail
          if [ -n "${ATOMGIT_TOKEN:-}" ]; then
            CLONE_URL="https://oauth2:${ATOMGIT_TOKEN}@atomgit.com/aztcd/fallout-nyc-debug.git"
          else
            CLONE_URL="https://atomgit.com/aztcd/fallout-nyc-debug.git"
          fi
          git clone --depth 1 --branch Android "$CLONE_URL" src
          echo "Android 分支 HEAD：$(git -C src rev-parse --short HEAD)"

      - uses: actions/setup-node@v4
        with:
          node-version: '24'
          cache: 'npm'
          cache-dependency-path: src/android-app/package-lock.json

      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'

      - uses: android-actions/setup-android@v4

      - name: 接受 SDK 许可
        run: |
          set -euo pipefail
          yes | sdkmanager --licenses || true

      - uses: gradle/actions/setup-gradle@v3

      - name: 安装依赖并同步 Capacitor
        working-directory: src/android-app
        run: |
          set -euo pipefail
          npm ci --no-audit --no-fund
          npx cap sync android

      - name: 构建 Debug APK
        working-directory: src/android-app/android
        run: ./gradlew assembleDebug --stacktrace

      - name: 整理 Release 附件
        run: |
          set -euo pipefail
          mkdir -p dist
          cp src/android-app/android/app/build/outputs/apk/debug/app-debug.apk dist/FalloutNYC-debug.apk
          ls -lh dist

      - uses: actions/upload-artifact@v4
        with:
          name: FalloutNYC-debug-apk
          path: dist/FalloutNYC-debug.apk

      - uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ inputs.tag || format('vault-apk-{0}', github.run_number) }}
          name: Fallout NYC 金库版 APK（build ${{ github.run_number }}）
          prerelease: ${{ inputs.prerelease && 'true' || 'false' }}
          files: dist/FalloutNYC-debug.apk
          generate_release_notes: true
          fail_on_unmatched_files: true
