# JSONCraft 商店用静态页

把本目录内容推到你的 **公共 GitHub 仓库根目录**（或 `docs/`，见下方说明），开启 GitHub Pages 后即可作为 App Store「技术支持网址 / 隐私政策」。

## 目录结构

```
support/index.html   → 技术支持
privacy/index.html   → 隐私政策
README.md
```

## 开启 GitHub Pages

1. 打开仓库 → **Settings** → **Pages**
2. **Source** 选 `Deploy from a branch`
3. Branch 选 `main`（或 `master`），文件夹选 `/ (root)`
4. Save，等 1–2 分钟

页面地址一般为：

```
https://<你的用户名>.github.io/<仓库名>/support/
https://<你的用户名>.github.io/<仓库名>/privacy/
```

若仓库名是 `jsoncraft`，用户名是 `owenchan`，则例如：

```
https://owenchan.github.io/jsoncraft/support/
https://owenchan.github.io/jsoncraft/privacy/
```

## App Store Connect 填写

- **技术支持网址**：填上面的 `.../support/`（英 / 简中 / 日 / 繁中可填同一地址）
- **隐私政策**：填 `.../privacy/`

## 联系邮箱

页面中的联系邮箱已设为：`wymannchan@163.com`
