# Apple 配置描述文件生成器（Windows）

在 Windows 上创建、编辑、导出、签名 Apple 配置描述文件（`.mobileconfig`），
并提供证书信息提取、ipa 上传 App Store Connect 等配套工具。
中文界面、点选配置、实时预览 XML、可选签名，支持导入已有描述文件继续改。

- 运行平台：Windows 10 / 11
- 当前版本：见 [`VERSION`](VERSION) 与 [Releases](https://github.com/zhouzhouShow/mobileconfig-generator/releases)

> **说明：本仓库仅用于版本发布与下载，源码暂不公开。**
> 版本更新记录见 [`CHANGELOG.md`](CHANGELOG.md) 和 Releases 页面。

![主界面](docs/screenshot-main.png)

## 下载与更新

- 打开 [最新版本](https://github.com/zhouzhouShow/mobileconfig-generator/releases/latest)，
  下载 `AppleProfileTool.exe`（单文件，免安装，下载后可自行改名）。
- 程序启动时会自动检查本仓库的 Releases，有新版本可一键下载并自动替换重启；
  可在菜单 **帮助 → 启动时自动检查更新** 关闭。
- 更新只替换 exe，`tools\openssl` 等附属文件不会被动到。
- 需要签名时，建议把 `openssl.exe` 及其 DLL 放到 exe 同级的 `tools\openssl\` 目录（便携版 zip 已自带）。

## 功能

- **首页三选一**：启动后先进入首页，三张卡片分别进入「生成 / 签名描述文件」「提取证书信息」
  「上传 ipa」；按 `1 / 2 / 3` 快速进入，`Esc` 或右上角「← 返回首页」回到首页
- **5 类 payload**
  - Wi-Fi：SSID、WPA2 / WPA3、企业级 802.1X（PEAP / EAP-TLS / TTLS）、密码、隐藏网络、代理
  - 根证书：导入 `.cer/.crt/.der/.pem`，以原始 DER 字节写入 `PayloadContent`
  - PKCS#12：导入 `.p12/.pfx` + 密码，供 Wi-Fi / VPN 认证（输出 `com.apple.security.pkcs12`）
  - Web Clip：名称、URL、图标、是否全屏、是否可移除
  - 访问限制：相机、FaceTime、Safari、App 安装 / 删除、截图、账户修改等常用开关，以及强制密码策略
- **全局字段**：`PayloadDisplayName`、`PayloadIdentifier`（默认 `com.<组织>.<类型>.<uuid>`，可改）、
  `PayloadOrganization`、`PayloadDescription`、`PayloadRemovalDisallowed`、`PayloadExpirationDate`、`ConsentText`
- 每个 payload 自动生成唯一 UUID；右侧 XML 实时预览；导出前校验必填项、UUID 唯一、`PayloadType` 合法
- 导出 UTF-8 的 `.mobileconfig`
- **可选签名**：调用本机 OpenSSL `smime -sign`（SHA-256 / DER），支持 PEM 证书 + 私钥或 `.p12`，
  找不到 OpenSSL 时给出明确提示，仍可导出未签名版本
- **导入**已有 `.mobileconfig`（支持已签名的文件，会自动从 CMS 中取出 plist）；未知 `PayloadType` 原样保留，导出不丢
- **工程文件**：保存 / 打开 `.json`，证书与图标等二进制内容一并保存，方便反复修改
- **拖拽打开**：把 `.mobileconfig` 或 `.json` 工程拖到窗口任意位置即可加载；其它类型给出提示
- **证书信息（备案用）**：选择 Android `.keystore/.jks` 或 Apple `.p12/.pfx/.cer` 证书，读取
  MD5 / SHA-1 / SHA-256 指纹、公钥（Base64）、主题、颁发者、有效期等，APP 备案可直接复制填写
- 兼容 Windows 导出的旧式（RC2-40）加密 p12：签名前会自动转换，无需手动重新导出证书
- **上传 ipa 到 App Store Connect**：调用 Apple 官方免费的 Windows 版 iTMSTransporter，
  支持 App Store Connect API Key 或 Apple ID + 应用专用密码两种认证，登录后可直接拉取团队列表选择团队，
  实时显示上传日志，常见错误自动翻译成中文（详见下文“上传 ipa”）

## iOS 安装要点

1. **必须用 Safari 下载**：用 iOS 自带 Safari 打开下载链接，其它浏览器可能无法触发“描述文件已下载”的提示。
2. **HTTP 头**：部署到 Web 服务器时返回 `Content-Type: application/x-apple-aspen-config`，
   文件扩展名保持 `.mobileconfig`，否则 iOS 可能把它当普通文件。
3. 下载后到 **设置 → 通用 → VPN 与设备管理**（旧系统为“描述文件”）安装；
   安装前会展示 `ConsentText`（同意文本），`PayloadRemovalDisallowed` 为真时用户不能自行删除。
4. 涉及根证书 / 企业 Wi-Fi 时，安装证书后还需在 **设置 → 通用 → 关于本机 → 证书信任设置** 中信任该根证书。
5. 把文件用微信 / 邮件传到手机通常不可靠；推荐 Safari 直接下载，或用 Apple Configurator / MDM 下发。
6. 本地测试可把文件放到任意 HTTP 服务（例如 `python -m http.server`）再用 Safari 访问；
   `file://` 与局域网 HTTP 均可，但正式分发建议 HTTPS。

## 签名

程序按以下顺序自动查找 OpenSSL：

1. 设置里手动指定的路径（`%APPDATA%\AppleMobileconfigGen\settings.json`）
2. `PATH` 中的 `openssl`
3. 程序目录 / 打包临时目录下的 `tools\openssl\`、`openssl\`、`tools\`
4. Git for Windows 自带的 `usr\bin\openssl.exe`、`mingw64\bin\openssl.exe`
5. `Program Files` 下的 OpenSSL-Win64 / Win32、Git、Shining Light OpenSSL

也可以把 `openssl.exe` 放到 exe 同级的 `tools\openssl\` 目录里，实现绿色便携。
签名命令等价于：

```text
openssl smime -sign -in profile.mobileconfig -signer cert.pem -inkey key.pem ^
        -outform DER -nodetach -md sha256 -out profile-signed.mobileconfig
```

## 上传 ipa

首页点「上传 ipa」卡片，或菜单 **工具 → 上传 ipa 到 App Store Connect…**。

前置条件：

1. 安装 Apple 官方 **Windows 版 iTMSTransporter 4.3**（免费，约 132 MB，自带 Java）。
   程序会自动从注册表 / PATH / 常见目录查找；装在其它盘时点“目录…”指定即可。
2. 一个可上传构建的 App（已在 App Store Connect 创建 App 记录）。
3. ipa 需使用 **App Store 发布证书**与描述文件导出（HBuilderX 云打包选 App Store 即可）。

认证有两种方式：

- **API Key（推荐）**：App Store Connect → 用户和访问 → 集成 → 生成密钥，
  记录 Key ID、Issuer ID，下载 `.p8`（只能下载一次）。
- **Apple ID**：填写账号 + **应用专用密码**（在 appleid.apple.com 生成，不是登录密码），
  点“获取团队”可登录并直接选择团队；账号属于多个团队时上传会自动带 `-asc_provider`。
  Windows 命令行工具不支持短信验证码，因此不能用 Mac 版 Transporter 那种“密码 + 验证码”方式。

上传成功后，构建还要经过 Apple 处理（几分钟），之后才能在 TestFlight 或版本页看到。
若自动上传异常，可点“复制命令”把等价命令复制到命令提示符手动执行，便于查看完整日志。

## 已知限制

- 只覆盖上面 5 类 payload；其它类型导入后只能“原样保留”，不能在界面里编辑。
- 导入已签名文件不会保留原签名，需要重新签名。
- 签名依赖本机 OpenSSL；没有 OpenSSL 只能导出未签名版本。
- 拖拽走 Windows OLE：程序以管理员身份运行时，普通权限的资源管理器无法把文件拖进来（UIPI 限制），
  此时请使用“导入”按钮。
- 生成的 plist 是标准配置描述文件，但企业分发到大量设备仍建议配合 MDM。

## 版本记录

见 [`CHANGELOG.md`](CHANGELOG.md) 与 [Releases](https://github.com/zhouzhouShow/mobileconfig-generator/releases)。

## 授权

本项目使用 MIT 许可证，全文见 [`LICENSE`](LICENSE)。
