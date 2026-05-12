# 安装配置指南

## 方式一：作为 OpenClaw 技能安装

将整个目录放到 OpenClaw 的技能搜索路径下：

```bash
# 复制到工作区技能目录
cp -r openclaw-xiaokai-cto ~/.openclaw/workspace/skills/

# 或者通过 git clone
cd ~/.openclaw/workspace/skills/
git clone https://github.com/your-username/openclaw-xiaokai-cto.git
```

然后在 OpenClaw 中直接对话即可触发。

## 方式二：作为独立工作区（推荐）

这种方式更隔离，小凯有自己的工作区、记忆空间和配置。

### 步骤

1. **创建工作区目录**
   ```bash
   mkdir -p ~/.openclaw/workspace-xiaokai
   ```

2. **复制文件**
   ```bash
   cp -r openclaw-xiaokai-cto/skills ~/.openclaw/workspace-xiaokai/
   cp openclaw-xiaokai-cto/AGENTS.md ~/.openclaw/workspace-xiaokai/
   cp openclaw-xiaokai-cto/SOUL.md ~/.openclaw/workspace-xiaokai/
   mkdir -p ~/.openclaw/workspace-xiaokai/memory/projects
   ```

3. **配置 OpenClaw Gateway**

   在 OpenClaw 配置中添加一个新的 agent，指向该工作区：

   ```jsonc
   {
     "agents": {
       "list": [
         {
           "id": "xiaokai",
           "workspace": "~/.openclaw/workspace-xiaokai"
         }
       ]
     }
   }
   ```

4. **配置 LLM**

   小凯需要一个 LLM 后端。在工作区配置或全局配置中设置：

   ```jsonc
   {
     "models": {
       "providers": {
         "your-provider": {
           "baseUrl": "https://your-api-endpoint/v1",
           "apiKey": "your-api-key",
           "models": [
             {
               "id": "your-model-id",
               "name": "Your Model Name"
             }
           ]
         }
       }
     },
     "agents": {
       "defaults": {
         "model": {
           "primary": "your-provider/your-model-id"
         }
       }
     }
   }
   ```

5. **（可选）配置飞书集成**

   如果需要通过飞书与小凯交互：

   ```jsonc
   {
     "channels": {
       "feishu": {
         "appId": "your-feishu-app-id",
         "appSecret": "your-feishu-app-secret",
         "enabled": true
       }
     }
   }
   ```

6. **启动**
   ```bash
   openclaw gateway start
   ```

## 方式三：Docker 部署

```bash
# 使用 OpenClaw Docker 镜像
docker run -d \
  -v ~/.openclaw/workspace-xiaokai:/app/workspace \
  -e OPENCLAW_MODEL=your-model \
  -e OPENCLAW_API_KEY=your-key \
  openclaw/openclaw:latest
```

## 验证安装

发送以下消息给小凯：

```
帮我做一个简单的 Hello World 页面
```

如果小凯回复并开始走调度流程（理解需求→定级→调度），说明安装成功。

## 常见问题

### Q: 小凯不回复？
- 检查 LLM API key 是否正确
- 检查 OpenClaw gateway 是否运行中（`openclaw gateway status`）
- 检查工作区路径是否正确

### Q: 角色调度不生效？
- 确认 `skills/xiaokai-tech-lead/SKILL.md` 存在且内容完整
- 确认 `skills/roles/*/SKILL.md` 各角色文件存在

### Q: 如何自定义模型？
- 编辑工作区配置文件中的 `models.providers` 部分
- 支持任何 OpenAI 兼容的 API 接口
