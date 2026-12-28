# electron-hello

最小可运行的 Electron "Hello World" 桌面应用，用于验证 **GitHub Actions 跨平台打包 Electron 应用** 的可行性。

- macOS：只编译 **arm64**（Apple Silicon）→ `.dmg` 安装包 + `.zip` 免安装包
- Windows：编译 **x64** → NSIS 安装包 `.exe` + `.zip` 免安装包
- 不签名（未配置证书），仅用于测试

## 目录结构

```
electron-hello/
├── .github/workflows/build.yml   # GitHub Actions：构建 macOS arm64 + Windows x64
├── main.js                       # Electron 主进程入口
├── preload.js                    # contextBridge 暴露运行时信息
├── index.html                    # Hello World 界面
├── build/icon.icns               # macOS 应用图标
├── build/icon.ico                # Windows 应用图标
└── package.json                  # electron-builder 配置
```

## 本地运行

```bash
npm install
npm start        # 开发模式运行
npm run dist:mac # 在 macOS 上打包 arm64 dmg / zip
npm run dist:win # 在 Windows 上打包 x64 nsis / zip
```

## GitHub Actions 构建

- 推送到 `main`、手动 `workflow_dispatch`、或推送 `v*` 标签时触发。
- 两个构建任务并行：
  - `build-macos`：在 **macos-latest** 上执行 `electron-builder --mac --arm64`，产物上传为 Artifact `electron-hello-macos-arm64`。
  - `build-windows`：在 **windows-latest** 上执行 `electron-builder --win --x64`，产物上传为 Artifact `electron-hello-windows-x64`。
- 推送 `v*` 标签时，`release` 任务汇总两边的产物并创建 GitHub Release。

### 未签名包的打开方式

macOS（仅 Apple Silicon 可运行）：

```bash
xattr -dr com.apple.quarantine /path/to/ElectronHello.app
```

或者：右键 App → 打开 → 在弹窗中再次点击"打开"。

Windows：SmartScreen 可能提示"Windows 已保护你的电脑"，点击"更多信息"→"仍要运行"。