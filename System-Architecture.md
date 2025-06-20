<html>
<body>
<h1>星瞳智行体系结构设计报告</h1>
<h2>1️⃣ 系统概述</h2>
<p>星瞳智行是一个智能、可视、可管、可控的车辆通行管理系统，旨在通过集成人工智能、计算机视觉、大数据等前沿技术，实现交通枢纽车辆的动静态自动识别、监控和管理。本系统能够提升通行效率、保障安全秩序、降低人力成本，并通过高效的异常预警机制和可视化数据分析支持交通管理与决策。</p>
<p>主要功能包括：</p>
<ul>
<li>
<p>交通数据分析</p>
</li>
<li>
<p>摄像头管理</p>
</li>
<li>
<p>在线识别（图片/视频车辆检测）</p>
</li>
<li>
<p>实时监控检测</p>
</li>
<li>
<p>用户权限管理</p>
</li>
</ul>
<hr>
<h2>2️⃣ 设计约束</h2>
<h3>2.1 需求约束</h3>
<ul>
<li>
<p><strong>标准与规范</strong></p>
<ul>
<li>
<p>前后端接口遵循 RESTful API 规范，数据格式为 JSON。</p>
</li>
<li>
<p>HTTP 状态统一通过 JSON 的 <code inline="">code</code> 字段表示业务状态。</p>
</li>
<li>
<p>数据库使用 SQLite，表设计符合 ER 图规范。</p>
</li>
<li>
<p>视频流采用 RTSP 拉流协议，前端展示基于 JPEG stream。</p>
</li>
<li>
<p>实时通信使用 WebSocket（SocketIO）。</p>
</li>
</ul>
</li>
<li>
<p><strong>软件与硬件环境</strong></p>
<ul>
<li>
<p>开发：Windows 11、VSCode、PyCharm、Python、Vue.js、GitHub。</p>
</li>
<li>
<p>运行：FastAPI（Python）、Vue.js、SQLite、支持 RTSP 的摄像头。</p>
</li>
</ul>
</li>
<li>
<p><strong>接口/协议</strong></p>
<ul>
<li>
<p>前后端接口严格遵循 Apifox 定义。</p>
</li>
<li>
<p>数据 JSON 传输，视频/图片为独立通道。</p>
</li>
<li>
<p>WebSocket 用于预警推送。</p>
</li>
</ul>
</li>
<li>
<p><strong>用户界面</strong></p>
<ul>
<li>
<p>Vue.js 组件化开发，适配多终端。</p>
</li>
<li>
<p>ECharts/D3.js 数据可视化。</p>
</li>
<li>
<p>响应式设计兼容 PC 和移动端。</p>
</li>
</ul>
</li>
<li>
<p><strong>软件质量</strong></p>
<ul>
<li>
<p>正确性、健壮性、可靠性保障高并发与高可用。</p>
</li>
<li>
<p>性能：秒级延迟预警、生产者消费者模式平衡拉流与处理速率。</p>
</li>
<li>
<p>安全性：JWT、HTTPS、权限绑定、日志审计。</p>
</li>
<li>
<p>可扩展性：模块化设计、支持数据源和算法扩展。</p>
</li>
<li>
<p>可移植性：支持 Windows/Linux，Docker 部署。</p>
</li>
</ul>
</li>
</ul>
<h3>2.2 隐含约束</h3>
<ul>
<li>
<p>假设用户具备基础计算机操作能力。</p>
</li>
<li>
<p>假设摄像头等硬件设备已按 RTSP 配置接入网络。</p>
</li>
<li>
<p>假设系统部署网络环境支持低延迟视频流和 WebSocket 通信。</p>
</li>
</ul>
<hr>
<h2>3️⃣ 设计策略</h2>
<h3>3.1 扩展策略</h3>
<p>采用模块化分层架构（用户层、应用层、服务与模型层、数据与基础设施层），支持功能无缝扩展、硬件接入灵活扩展（兼容不同厂商摄像头、支持物联网设备）。FastAPI 提供清晰 API，预留 MySQL 等数据库迁移方案。</p>
<h3>3.2 复用策略</h3>
<p>前端 Vue.js 组件化、后端通用模块（身份认证、数据访问）复用，算法（YOLOv8、DeepSORT）适用多场景（如停车场管理）。ECharts/D3.js、SocketIO 等开源组件广泛复用。</p>
<h3>3.3 折衷策略</h3>
<p>采用 JPEG stream 优先实时性牺牲带宽效率，轻量 YOLOv8n 模型权衡精度与性能，核心功能优先实现（车辆检测、预警），辅助功能分阶段开发。</p>
<hr>
<h2>4️⃣ 系统总体结构</h2>
<p>系统分解为六大子系统：</p>

子系统名称 | 主要功能
-- | --
用户交互子系统 | 提供直观交互界面、数据可视化
业务逻辑处理子系统 | 用户管理、摄像头管理、数据分析、预警逻辑
数据处理与算法子系统 | YOLOv8n 检测、DeepSORT 跟踪、Hitbar 流量计数
数据存储与管理子系统 | SQLite 数据持久化、图片视频管理
实时通信子系统 | WebSocket 推送预警、状态信息
设备接入子系统 | RTSP 拉流、物联网数据接入


<hr>
</body></html><!--EndFragment-->
</body>
</html>