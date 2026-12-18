# Snake Game — PWA 版本

可直接部署到静态托管，并作为 PWA 提交到 Microsoft Store（面向海外用户）。

## 文件说明

| 文件 | 作用 |
|---|---|
| `index.html` | 游戏页面（英文界面，含全部玩法逻辑） |
| `manifest.json` | PWA 清单：名称、图标、独立窗口显示、主题色等 |
| `sw.js` | Service Worker：离线缓存，断网也能打开游戏 |
| `icons/icon.svg` | 运行时通用应用图标（矢量，浏览器/商店运行时使用） |
| `icons/icon-maskable.svg` | 自适应（maskable）图标，预留安全裁切边距 |

> Microsoft Store 的商店展示图标（PNG 尺寸要求）需在 Partner Center 提交时单独上传；仓库内的 SVG 供网页与 PWA 运行时使用。

## 本地测试

Service Worker 只在 `localhost` 或 HTTPS 下生效。本地直接双击 `index.html` 可玩游戏，但离线缓存功能需部署到 HTTPS 后才生效。

## 第一步：部署到公开 HTTPS 托管

任选一个免费静态托管平台，把整个 `snake-pwa` 文件夹上传：

- **GitHub Pages**：新建仓库 → 上传文件 → Settings → Pages → 选择主分支，得到 `https://用户名.github.io/仓库名/`
- **Netlify**：拖拽文件夹到 Netlify Drop，直接获得 HTTPS 链接
- **Vercel**：导入仓库或上传目录，获得 HTTPS 链接。

确认手机和电脑都能通过该链接打开游戏。

## 第二步：提交到 Microsoft Store

1. 登录 [Partner Center](https://partner.microsoft.com/)，注册开发者账号（个人或公司）。
2. **新建产品 → MSIX 或 PWA 应用**，预留应用名称。
3. 选择 PWA 提交方式，填入上一步得到的站点 HTTPS 地址。
4. 填写商店列表：英文应用描述、功能介绍、截图、图标（图标已在 `icons/` 目录）。
5. 完成年龄分级问卷，选择目标海外市场（如美国、英国、新加坡等），定价设为免费。
6. 提交认证审核；审核通过后，应用对所选市场可见。

## 注意事项

- 截图建议在 Windows 真机或模拟器上截取，符合商店素材尺寸要求。
- 更新游戏内容后，重新部署托管即可；商店版本号在 Partner Center 提交时管理。
- 纯本地 HTML 无法直接上架，必须先有公网 HTTPS 地址并满足上述 PWA 清单要求。
