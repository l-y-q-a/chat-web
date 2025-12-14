## 📌 项目简介
基于 Jakarta EE 的简易在线聊天室系统，提供基本的实时聊天功能。

## ✨ 功能特性
- ✅ 用户登录/退出
- ✅ 公共聊天室
- ✅ 实时消息发送
- ✅ 消息历史记录（100条限制）
- ✅ 在线用户统计
- ✅ 系统消息通知
- ✅ 聊天记录清空
- ✅ 支持常用命令（/help, /clear, /users, /me）

## 🛠️ 技术栈
- **后端**: Java 11+, Jakarta Servlet 5.0
- **前端**: HTML5, CSS3, JavaScript
- **服务器**: Tomcat 10+
- **构建工具**: Maven 3.6+

## 📁 项目结构
```
src/main/java/com/example/web3/
├── ChatService.java     # 单例消息管理
├── ChatServlet.java    # 主Servlet控制器
├── Message.java        # 消息实体类
└── UserSession.java   # 用户会话类

src/main/webapp/
├── css/style.css      # 所有样式
├── js/chat.js         # 前端交互
└── index.html         # 主页面
```

## 🔧 API接口
- `GET /chat?action=getMessages` - 获取消息列表
- `GET /chat?action=getStats` - 获取统计信息
- `POST /chat?action=sendMessage` - 发送消息
- `POST /chat?action=userJoin` - 用户加入

## 💡 使用说明
1. 输入昵称（2-20字符）进入聊天室
2. 在输入框发送消息
3. 使用命令：
   - `/help` - 显示帮助
   - `/clear` - 清空聊天
   - `/users` - 显示在线用户
   - `/me 动作` - 发送动作消息

## 📋 配置说明
- **会话超时**: 30分钟（web.xml配置）
- **消息限制**: 最多100条（防止内存溢出）
- **昵称存储**: 本地存储自动保存
