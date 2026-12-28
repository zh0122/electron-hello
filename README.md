# electron-hello

最小可运行的 Electron "Hello World" 桌面应用，用于验证 **GitHub Actions 在 macOS runner 上打包 Electron 应用** 的可行性。

- 目标平台：macOS（Universal：Apple Silicon + Intel 同一份产物）
- 打包产物：`.dmg` 安装包 + `.zip` 免安装包
- 不签名（`identity: null`），仅用于测试

## 目录结构

```
electron-hello/
├── .github/workflows/build-macos.yml   # GitHub Actions：构建 macOS 包
├── main.js                             # Electron 主进程入口
├── preload.js                          # contextBridge 暴露运行时信息
├── index.html                          # Hello World 界面
├── build/icon.icns                     # 应用图标
└── package.json                        # electron-builder 配置
```

## 本地运行（需要 macOS）

```bash
npm install
npm start      # 开发模式运行
npm run dist   # 本地打包 dmg / zip
```

## GitHub Actions 构建

- 推送到 `main`、手动 `workflow_dispatch`、或推送 `v*` 标签时触发。
- 在 **macos-latest** runner 上用 `electron-builder --mac --universal` 构建。
- 产物上传为 Actions Artifact（`electron-hello-macos-universal`）。
- 推送 `v*` 标签时，自动创建 GitHub Release 并附加 dmg / zip。

### 未签名包的打开方式

从 Artifact 下载解压后，macOS 会提示"已损坏，无法打开"或"无法验证开发者"：

```bash
xattr -dr com.apple.quarantine /path/to/ElectronHello.app
```

或者：右键 App → 打开 → 在弹窗中再次点击"打开"。