<html>
<body>
<h1>星瞳智行数据库设计报告</h1>
<h2>1️⃣ 数据库环境说明</h2>
<h3>1.1 数据库系统</h3>
<ul>
<li>
<p><strong>SQLite</strong>：开发环境使用，轻量级、无需独立服务进程、易于快速部署。</p>
</li>
<li>
<p><strong>MySQL（可选）</strong>：推荐用于生产环境，适合大规模数据和高并发应用。</p>
</li>
</ul>
<h3>1.2 设计工具</h3>
<ul>
<li>
<p><strong>Apifox</strong>：API 接口文档管理。</p>
</li>
<li>
<p><strong>Draw.io</strong>：绘制 ER 图、架构图和业务流程图。</p>
</li>
</ul>
<h3>1.3 编程工具</h3>
<ul>
<li>
<p><strong>前端</strong>：Vue.js + ECharts/D3.js（数据可视化）</p>
</li>
<li>
<p><strong>后端</strong>：Python + FastAPI（高性能 REST API 框架）</p>
</li>
<li>
<p><strong>算法</strong>：YOLOv8n + DeepSORT（车辆识别与追踪）</p>
</li>
</ul>
<h3>1.4 详细配置</h3>
<ul>
<li>
<p><strong>数据库文件路径</strong>（SQLite）：<code inline="">/hahacar_server/data/db.sqlite3</code></p>
</li>
<li>
<p><strong>数据库连接代码</strong>：</p>
<pre><code class="language-python">from sqlalchemy import create_engine  
engine = create_engine('sqlite:///db.sqlite3')  
</code></pre>
</li>
<li>
<p><strong>后端环境</strong>：</p>
<ul>
<li>
<p>安装依赖：<code inline="">pip install fastapi uvicorn sqlalchemy python-socketio opencv-python PyJWT</code></p>
</li>
<li>
<p>启动服务：<code inline="">uvicorn main:app --host 0.0.0.0 --port 8000</code></p>
</li>
</ul>
</li>
<li>
<p><strong>前端环境</strong>：</p>
<ul>
<li>
<p>安装依赖：<code inline="">npm install vue echarts d3 xlsx file-saver @socket.io/client</code></p>
</li>
<li>
<p>启动开发：<code inline="">npm run serve</code></p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>2️⃣ 逻辑设计</h2>
<p>核心实体关系设计：</p>
<ul>
<li>
<p><strong>用户 (User)</strong> ↔ <strong>摄像头 (Camera)</strong>：多对多（UserCamera 中间表管理权限）。</p>
</li>
<li>
<p><strong>摄像头 (Camera)</strong> → <strong>检测线 (CameraLine)</strong>：一对多。</p>
</li>
<li>
<p><strong>摄像头 (Camera)</strong> → <strong>预警 (Alert)</strong>：一对多。</p>
</li>
<li>
<p><strong>检测线 (CameraLine)</strong> → <strong>车辆通行记录 (VehicleLog)</strong>：一对多。</p>
</li>
</ul>
<p>设计依据：功能职责清晰、支持灵活扩展和高效查询。</p>
<hr>
<h2>3️⃣ 物理设计</h2>
<h3>3.1 表结构汇总</h3>

表名 | 功能说明
-- | --
alerts | 存储预警信息
camera | 存储摄像头基本信息
camera_detect_info | 存储摄像头检测数据
camera_lines | 存储检测线信息
camera_rule, camera_rule_1~5 | 存储摄像头预警规则
car_through_route | 车辆通行轨迹记录
user_camera | 用户摄像头权限管理
users | 用户信息管理
vehicle_labels | 车辆标签信息


<hr>
<h2>5️⃣ 扩展性设计</h2>
<ul>
<li>
<p>预警规则表按功能模块化（camera_rule_1~5），支持新增规则表无需改动原表。</p>
</li>
<li>
<p>外键关联表（如 camera_id、line_id），支持关系扩展，不需修改表结构。</p>
</li>
<li>
<p>数据库层支持平滑迁移至 MySQL 或 PostgreSQL 等。</p>
</li>
</ul>
<hr>
<h2>6️⃣ 性能设计</h2>
<ul>
<li>
<p><strong>空间换时间</strong>：</p>
<ul>
<li>
<p>在 <code inline="">alerts</code> 存储摄像头名称，避免查询时多表 JOIN。</p>
</li>
<li>
<p>预先计算每日统计数据写入专表，减少实时计算压力。</p>
</li>
</ul>
</li>
<li>
<p><strong>降低范式（适度冗余）</strong>：</p>
<ul>
<li>
<p><code inline="">car_through_route</code> 直接存储检测线名称。</p>
</li>
<li>
<p>可考虑合并规则表至 camera_rules，用 type 区分。</p>
</li>
</ul>
</li>
<li>
<p><strong>索引优化</strong>：</p>
<ul>
<li>
<p>高频查询字段（如 camera_id, detection_time）均建立索引。</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>总结</h2>
<p>本数据库设计具备以下特点：<br>
✅ 模块化结构，支持灵活扩展<br>
✅ 满足高并发查询需求，兼顾范式与性能<br>
✅ 符合安全设计规范，保障数据安全<br>
✅ 易部署（SQLite），可平滑升级（MySQL）</p>
</body></html><!--EndFragment-->
</body>
</html>