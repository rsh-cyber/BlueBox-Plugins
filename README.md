[BlueBox-Plugins-README.md](https://github.com/user-attachments/files/36757224/BlueBox-Plugins-README.md)
# BlueBox-Plugins# BlueBox-Plugins · 蓝匣插件仓库

这里是 **[蓝匣（BlueBox）](https://github.com/rsh-cyber/BlueBox)** 的独立官方插件目录与发布仓库，与主程序版本更新互不干扰。

- **在线目录地址**（蓝匣内置）：`https://github.com/rsh-cyber/BlueBox-Plugins/releases/latest/download/plugins.json`
- **安装方式**：在蓝匣内打开 **「设置 → 插件市场」**，点击 **「刷新目录」** 即可拉取官方扩展（自动复用软件更新中的国内镜像设置），或点击 **「本地导入插件…」** 安装任意本地 `.zip` 插件包。

---

## 制作自己的第三方插件

蓝匣的本地导入**不卡官方签名**：官方插件通过 ECDSA P-256 签名验证，社区/个人自制插件直接导入即可，软件会自动在卡片上标注 **「第三方」**。

### 1. 准备插件清单 `plugin.manifest.json`

只需 3 个必填字段（`id`、`name`、`version`）即可导入，其余均为可选：

```json
{
  "id": "my-demo-plugin",
  "name": "我的自制插件",
  "author": "你的名字",
  "summary": "一句话介绍这个插件做什么",
  "version": "0.1.0",
  "minAppVersion": "1.2.2",
  "entry": "check.cmd",
  "probeArgs": ["--probe"],
  "probeTimeoutMs": 5000
}
```

字段说明：
- `id`（必填）：小写字母、数字和连字符 `-`（2–48 字符，不能使用保留名如 `co-emu` / `llama` / `ffmpeg`）。
- `name` / `version`（必填）：显示名称与 SemVer 版本号。
- `entry`（可选）：插件目录内的相对路径，支持 `.exe` / `.cmd` / `.bat` / `.ps1`。声明后，蓝匣在启用插件前会自动在隔离进程树内试跑一次（退出码 `0` 视为通过；非零或超时会自动保持停用并在卡片内展示脱敏后的报错详情）。
- `probeArgs` / `probeTimeoutMs`（可选）：试跑参数与超时时间（500–15000 ms，默认 5000 ms）。
- `files`（可选）：如需完整性校验，可补充逐文件 `path` / `bytes` / `sha256` 清单。

### 2. 打包并导入

将包含 `plugin.manifest.json` 的文件夹直接压缩为 `.zip`（**根目录放清单**，或者 Windows 右键压缩带**单层外框文件夹**均可），在蓝匣「设置 → 插件市场」点击 **「本地导入插件…」** 选择该 `.zip` 即可。

也可以直接点 **「打开插件目录」**，把插件文件夹放进 `tools/plugins/<插件id>/` 后刷新识别。
