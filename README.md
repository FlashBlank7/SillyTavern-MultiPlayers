# update 2026.4.14 I going to reproduce this project with python technique stack, so this project just abandon :(
, this is a uncompleted version, but you can still use it for further immplement cuz bacially it is capatible with extension in community, but tokens are tooooo expensive and thes illusion just can hardly be handle, sometime th story just really hard to get to the end if dont jump out of your charactor and give some prompts. I decide to built a RAG version.

# SillyTavern Multiplayer - 多人联机 TRPG 版本

基于 [SillyTavern](https://github.com/SillyTavern/SillyTavern) 开发的多人联机 TRPG 扩展版本，让你和朋友们可以一起进行角色扮演游戏。

## 功能特性

### 多人联机
- **房间系统**：房主创建房间，其他玩家通过房间码加入
- **双模式支持**：
  - 🖥️ **服务器模式**：使用 Socket.io，需配合内网穿透工具（ngrok/frp）
  - 🔗 **P2P 模式**：使用 WebRTC，无需内网穿透，拿到项目即可使用
- **实时同步**：玩家状态、消息输入实时同步
- **统一发送**：所有玩家准备好后，合并消息统一发送给 AI

### 房主权限
- 创建和管理房间
- 设置房间参数（最大人数、输入可见性、发送触发方式）
- 踢出玩家
- 控制 AI 角色（GM/NPC）
- 提供 API 密钥

### 玩家功能
- 选择或创建自己的角色
- 输入消息并标记准备状态
- 查看所有人的消息和 AI 响应

### 房间设置选项
| 设置项 | 选项 | 说明 |
|--------|------|------|
| 输入可见性 | 隐藏/可见 | 发送前是否可见其他玩家输入 |
| 发送触发 | 全员准备/房主触发/两者皆可 | 何时触发 AI 生成 |
| 最大玩家数 | 2-20 | 房间容纳的最大玩家数量 |

## 快速开始

### 环境要求
- Node.js >= 18
- 现代浏览器（支持 WebSocket 和 WebRTC）

### 安装

```bash
# 克隆项目
git clone <your-repo-url>
cd SillyTavern

# 安装依赖
npm install

# 启动服务器
npm start
```

### 使用多人联机功能

#### 1. 打开多人游戏面板
启动后访问 `http://localhost:8000`，点击顶部导航栏的 **👥 用户图标** 打开多人游戏面板。

也可以使用快捷键：`Ctrl + Shift + M`

#### 2. 选择连接模式

**服务器模式（推荐局域网使用）**
- 适合有内网穿透工具的用户
- 连接稳定，功能完整
- 房主需要运行 SillyTavern 服务器

**P2P 模式（推荐公网使用）**
- 使用 WebRTC 点对点连接
- 无需内网穿透，拿到项目即可使用
- 使用 PeerJS 公共信令服务器

#### 3. 创建房间（房主）

1. 输入你的名字
2. 选择连接模式
3. 点击「创建房间」
4. 将房间码分享给其他玩家

**服务器模式额外步骤：**
```bash
# 使用 ngrok 暴露服务（示例）
ngrok http 8000

# 或使用 frp（需自行配置）
```
将生成的公网地址分享给玩家。

#### 4. 加入房间（玩家）

1. 输入你的名字
2. 选择与房主相同的连接模式
3. 输入房间码
4. 点击「加入房间」

**注意**：服务器模式下，玩家需要先访问房主分享的公网地址。

#### 5. 开始游戏

1. **选择角色**：从下拉菜单选择你要扮演的角色
2. **输入消息**：在文本框中输入你的角色要说的话
3. **准备**：点击「准备」按钮
4. **发送**：
   - 全员准备模式：所有人准备后自动发送
   - 房主触发模式：房主点击「发送」按钮
5. **查看响应**：AI 的响应会实时同步给所有玩家

## 技术架构

```
┌─────────────────────────────────────────────────────────────┐
│                      房主服务器                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Express   │  │  Socket.io  │  │    Room Manager     │ │
│  │   Server    │◄─┤   Server    │◄─┤  (房间/玩家管理)     │ │
│  └──────┬──────┘  └──────┬──────┘  └─────────────────────┘ │
│         │                │                                  │
│         ▼                ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              AI API Proxy (OpenAI/Claude/...)        │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
          ▲                ▲                ▲
          │                │                │
     ┌────┴────┐     ┌────┴────┐     ┌────┴────┐
     │ 玩家 1  │     │ 玩家 2  │     │ 玩家 N  │
     │ 浏览器  │     │ 浏览器  │     │ 浏览器  │
     └─────────┘     └─────────┘     └─────────┘
```

### P2P 模式架构

```
     ┌─────────────┐
     │  PeerJS     │
     │ 信令服务器   │ (公共服务)
     └──────┬──────┘
            │ 信令交换
    ┌───────┼───────┐
    ▼       ▼       ▼
┌───────┐ ┌───────┐ ┌───────┐
│房主   │◄─►│玩家1 │◄─►│玩家2 │
│(Peer) │   │(Peer)│   │(Peer)│
└───────┘   └───────┘   └───────┘
     WebRTC 直连
```

## 文件结构

```
SillyTavern/
├── src/
│   ├── multiplayer/           # 后端多人游戏模块
│   │   ├── room-manager.js    # 房间管理器
│   │   ├── socket-handler.js  # Socket.io 事件处理
│   │   ├── game-session.js    # 游戏会话管理
│   │   └── index.js           # 模块入口
│   ├── endpoints/
│   │   └── multiplayer.js     # REST API 端点
│   └── server-startup.js      # 服务器启动（已集成 Socket.io）
│
├── public/
│   ├── scripts/
│   │   └── multiplayer/       # 前端多人游戏模块
│   │       ├── client.js      # Socket.io 客户端
│   │       ├── peer-client.js # P2P 客户端
│   │       ├── room-ui.js     # 房间界面
│   │       ├── chat-sync.js   # 聊天同步
│   │       └── index.js       # 模块入口
│   ├── css/
│   │   └── multiplayer.css    # 多人游戏样式
│   └── lib/
│       └── socket.io.esm.min.js # Socket.io 客户端库
```

## API 参考

### Socket 事件

#### 客户端 → 服务器
| 事件 | 参数 | 说明 |
|------|------|------|
| `mp:createRoom` | `{playerName, roomName, settings}` | 创建房间 |
| `mp:joinRoom` | `{roomId, playerName}` | 加入房间 |
| `mp:leaveRoom` | - | 离开房间 |
| `mp:setReady` | `{isReady}` | 设置准备状态 |
| `mp:updateMessage` | `{message}` | 更新待发送消息 |
| `mp:setCharacter` | `{character}` | 设置角色 |
| `mp:triggerSend` | `{requestData}` | 触发发送（房主） |
| `mp:updateSettings` | `{settings}` | 更新房间设置（房主） |
| `mp:kickPlayer` | `{playerId}` | 踢出玩家（房主） |

#### 服务器 → 客户端
| 事件 | 数据 | 说明 |
|------|------|------|
| `mp:playerJoined` | `{player, room}` | 玩家加入 |
| `mp:playerLeft` | `{playerId, playerName, room}` | 玩家离开 |
| `mp:roomClosed` | `{reason}` | 房间关闭 |
| `mp:playerReadyChanged` | `{playerId, isReady, room}` | 准备状态变化 |
| `mp:allReady` | `{room}` | 所有人准备好 |
| `mp:generationStarted` | `{room}` | 开始生成 |
| `mp:streamChunk` | `{chunk}` | 流式响应片段 |
| `mp:generationComplete` | `{message, metadata, room}` | 生成完成 |

### REST API

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/multiplayer/rooms` | 获取所有房间 |
| GET | `/api/multiplayer/rooms/:id` | 获取房间详情 |
| GET | `/api/multiplayer/rooms/:id/exists` | 检查房间是否存在 |
| GET | `/api/multiplayer/status` | 获取多人游戏状态 |
| POST | `/api/multiplayer/stream-chunk` | 广播流式片段 |
| POST | `/api/multiplayer/complete-generation` | 完成生成 |

## 常见问题

### Q: 玩家无法连接到房主的服务器？
**A**: 服务器模式下，确保：
1. 房主已正确配置内网穿透工具
2. 玩家访问的是正确的公网地址
3. 防火墙没有阻止相关端口

### Q: P2P 模式连接失败？
**A**: 可能原因：
1. 双方网络环境 NAT 类型不兼容（尝试切换网络）
2. PeerJS 信令服务器暂时不可用（稍后重试）
3. 房间码输入错误（注意大小写）

### Q: AI 响应没有同步给其他玩家？
**A**: 确保：
1. 房主的 API 密钥配置正确
2. 所有玩家都在同一个房间
3. 网络连接稳定

### Q: 如何更换 AI 模型？
**A**: 房主在 SillyTavern 主界面配置 API 设置，多人游戏会使用房主配置的 API。

## 开发计划

- [ ] 支持语音聊天
- [ ] 骰子系统集成
- [ ] 角色状态同步（HP、属性等）
- [ ] 房间密码保护
- [ ] 断线重连优化
- [ ] 自定义 PeerJS 服务器配置

## 致谢

本项目基于 [SillyTavern](https://github.com/SillyTavern/SillyTavern) 开发。

感谢 SillyTavern 团队创建了这个优秀的 LLM 前端项目。

### 原项目资源
- GitHub: <https://github.com/SillyTavern/SillyTavern>
- 文档: <https://docs.sillytavern.app/>
- Discord: <https://discord.gg/sillytavern>
- Reddit: <https://reddit.com/r/SillyTavernAI>

## 许可证

本项目遵循 AGPL-3.0 许可证，与原 SillyTavern 项目保持一致。

---

**享受与朋友们一起的 TRPG 冒险吧！** 🎲✨
# SillyTavern-MultiPlayers
