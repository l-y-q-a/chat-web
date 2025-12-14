项目概述
基于 Jakarta EE 的简易在线聊天室系统，提供基本的实时聊天功能。

功能特性
✅ 用户登录/退出

✅ 实时消息发送与接收

✅ 公共聊天室

✅ 消息历史记录（最多100条）

✅ 在线用户统计

✅ 系统消息通知

✅ 聊天记录清空

✅ 用户输入状态提示

✅ 响应式设计

✅ 支持常用命令（/help, /clear, /users, /me）

系统架构
text
后端：Java + Jakarta EE
前端：HTML5 + CSS3 + JavaScript
容器：Tomcat 10+
技术栈
后端: Jakarta Servlet 5.0, Maven

前端: 纯JavaScript, Fetch API

样式: CSS3 Flexbox, 渐变背景, 动画效果

数据格式: JSON
项目结构
text
src/main/java/com/example/web3/
├── ChatService.java     # 消息管理服务
├── ChatServlet.java    # 主要Servlet
├── Message.java        # 消息实体类
└── UserSession.java   # 用户会话类

src/main/webapp/
├── css/
│   └── style.css      # 样式表
├── js/
│   └── chat.js        # 前端脚本
├── index.html         # 主页面
└── WEB-INF/
    └── web.xml        # 部署描述符
