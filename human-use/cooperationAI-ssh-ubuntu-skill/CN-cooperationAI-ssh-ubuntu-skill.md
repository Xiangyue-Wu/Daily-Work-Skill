# cooperationAI-ssh-ubuntu-skill.md

实现人和 AI 通过 Windows PowerShell 经 SSH 共同操控 Ubuntu，使用 Codex 侧边栏终端效果更好。

## 操作步骤

在 Codex 侧边栏开启两个新终端，分别命名为终端A和终端B。以下命令中的用户名和地址按实际情况替换。

### 1. 终端A连接 Ubuntu

```powershell
ssh 用户名@Ubuntu地址
```

输入登录密码后，创建共享终端。

```bash
screen -S shared-terminal
cd 工作目录
```

### 2. 终端B生成 SSH 密钥

```powershell
ssh-keygen -t ed25519 -f "$HOME\.ssh\ai_ubuntu"
```

如需免口令登录，生成时连续按两次回车。

查看公钥并复制完整内容。

```powershell
Get-Content "$HOME\.ssh\ai_ubuntu.pub"
```

### 3. 终端A添加公钥

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

将下面的内容替换为复制的完整公钥。

```bash
printf '\n%s\n' '粘贴完整公钥' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### 4. 终端B验证连接

```powershell
ssh -o BatchMode=yes -i "$HOME\.ssh\ai_ubuntu" 用户名@Ubuntu地址 "screen -ls"
```

出现 `shared-terminal (Attached)` 表示连接成功。

### 5. AI 操控共享终端

AI 通过独立 SSH 向终端A输入命令。

```powershell
ssh -o BatchMode=yes -i "$HOME\.ssh\ai_ubuntu" 用户名@Ubuntu地址 "screen -S shared-terminal -p 0 -X stuff `$'pwd\n'"
```

终端A实时显示命令和执行结果。执行结束后，用户可以继续输入命令。

## 日常使用

- **终端A**：人和 AI 共享 Ubuntu 终端。
- **终端B**：Windows SSH 配置与连接测试。
- **AI**：通过独立 SSH 向共享 Screen 输入命令。
- 双方避免同时输入命令。
- AI 输入前确认 Shell 空闲，执行后检查结果。
- 私钥须保密。无口令密钥建议限制访问权限。
