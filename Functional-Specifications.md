<html>
<body>
<!--StartFragment--><h1 data-start="98" data-end="113">星瞳智行需求规格说明书</h1>
<h2 data-start="115" data-end="130">1. 项目背景与目标</h2>
<p data-start="132" data-end="365">随着各类大型交通枢纽（如机场、高铁站、长途车站）业务扩展和旅客出行需求增长，传统车辆通行管理面临效率低、准确性不足、维护成本高等问题。现有人工管理难以适应高强度运行，传统AI检测系统在复杂环境下识别准确率低，且部分系统兼容性差、维护复杂，影响整体运行效果。因此，星瞳智行项目旨在构建一套高效、智能的辖域内通行车辆检测平台，集成人工智能、计算机视觉、大数据算法等前沿技术，实现车辆动静态自动识别、监控、管理，保障交通枢纽安全秩序，提升管理效率，推动行业智能化升级。</p>
<h2 data-start="367" data-end="382">2. 业务需求与范围</h2>
<h3 data-start="384" data-end="398">2.1 业务需求</h3>
<ul data-start="400" data-end="541">
<li data-start="400" data-end="457">
<p data-start="402" data-end="457"><strong data-start="402" data-end="410">高效管理</strong>：通过AI和大数据技术，实现车辆的动静态自动识别和管理，降低人力成本，应对高强度运行场景。</p>
</li>
<li data-start="458" data-end="498">
<p data-start="460" data-end="498"><strong data-start="460" data-end="468">安全保障</strong>：精准识别特殊车辆，提前排查安全隐患，维护交通枢纽秩序。</p>
</li>
<li data-start="499" data-end="541">
<p data-start="501" data-end="541"><strong data-start="501" data-end="509">行业升级</strong>：推动交通行业智能化发展，增强企业竞争力，塑造良好品牌形象。</p>
</li>
</ul>
<h3 data-start="543" data-end="559">2.2 主要功能范围</h3>
<p data-start="561" data-end="577">系统包含以下主要模块与功能：</p>
<ul data-start="578" data-end="837">
<li data-start="578" data-end="623">
<p data-start="580" data-end="623"><strong data-start="580" data-end="588">用户管理</strong>：支持用户注册、登录、权限管理，系统管理员可精准配置普通用户权限。</p>
</li>
<li data-start="624" data-end="668">
<p data-start="626" data-end="668"><strong data-start="626" data-end="636">实时监控检测</strong>：实时采集摄像头画面，检测、识别、标注车辆，并记录检测结果。</p>
</li>
<li data-start="669" data-end="711">
<p data-start="671" data-end="711"><strong data-start="671" data-end="682">图片/视频检测</strong>：对上传图片、视频中的车辆进行检测、分类、标注并存档。</p>
</li>
<li data-start="712" data-end="755">
<p data-start="714" data-end="755"><strong data-start="714" data-end="722">数据分析</strong>：支持数据可视化（饼图、折线图、弦图）、查询、统计与导出报表。</p>
</li>
<li data-start="756" data-end="794">
<p data-start="758" data-end="794"><strong data-start="758" data-end="767">摄像头管理</strong>：支持摄像头的增删改查、检测线绘制、预警规则配置。</p>
</li>
<li data-start="795" data-end="837">
<p data-start="797" data-end="837"><strong data-start="797" data-end="808">实时预警与反馈</strong>：结合规则匹配自动触发预警，推送至前端页面并记录日志。</p>
</li>
</ul>
<h2 data-start="839" data-end="856">3. 用户角色与用户故事</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
<html>
<body>
<!--StartFragment--><!DOCTYPE html><h1 cid="n195" mdtype="heading" class="md-end-block md-heading md-focus" style="box-sizing: border-box; break-after: avoid-page; break-inside: avoid; orphans: 4; font-size: 1.8em; margin-top: 1.2rem; margin-bottom: 1rem; position: relative; font-weight: bold; line-height: 1.2; cursor: text; color: transparent; font-family: var(--title-font); text-align: center; white-space: pre-wrap; caret-color: var(--text-color); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">sada</span></h1><figure class="md-table-fig" cid="n172" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(245, 245, 245); font-family: &quot;Ink Free&quot;, FZSJ-SGLDXMHJW, &quot;Helvetica Neue&quot;, &quot;Noto Sans&quot;, -apple-system, Ubuntu, &quot;Microsoft YaHei&quot;, Helvetica, &quot;Nimbus Sans L&quot;, Arial, &quot;Liberation Sans&quot;, &quot;Noto Sans CJK SC&quot;, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Source Han Sans SC&quot;, &quot;Source Han Sans CN&quot;, &quot;Wenquanyi Micro Hei&quot;, &quot;WenQuanYi Zen Hei&quot;, &quot;ST Heiti&quot;, SimHei, &quot;WenQuanYi Zen Hei Sharp&quot;, &quot;Source Sans Pro&quot;, sans-serif; font-size: 17.6px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 600; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;">
用户角色 | 职责 | 主要关注点 | 用户故事摘要
-- | -- | -- | --
交通枢纽管理人员 | 制定管理决策、统筹秩序 | 数据分析能力、监控可视化 | 期望系统可精准识别、实时监控、留存数据并支持报表分析
安保人员 | 排查隐患、实时监控 | 简洁界面、快速响应 | 希望系统可标注异常车辆、快速获取关键信息并保存检测结果
系统管理员 | 权限管理、运维、升级 | 系统稳定性、安全性 | 希望轻松管理权限、实时监控性能、支持高效升级与数据恢复

</figure><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

<h2 data-start="1142" data-end="1154">4. 用例描述</h2>
<p data-start="1156" data-end="1167">系统主要用例如下：</p>
<ul data-start="1168" data-end="1502">
<li data-start="1168" data-end="1203">
<p data-start="1170" data-end="1203"><strong data-start="1170" data-end="1184">UC001 登录系统</strong>：验证用户身份并分配相应操作权限。</p>
</li>
<li data-start="1204" data-end="1239">
<p data-start="1206" data-end="1239"><strong data-start="1206" data-end="1222">UC002 实时监控检测</strong>：实时采集视频数据并标注车辆。</p>
</li>
<li data-start="1240" data-end="1288">
<p data-start="1242" data-end="1288"><strong data-start="1242" data-end="1269">UC003 图片检测 / UC004 视频检测</strong>：上传媒体数据进行车辆识别与存档。</p>
</li>
<li data-start="1289" data-end="1324">
<p data-start="1291" data-end="1324"><strong data-start="1291" data-end="1307">UC005 多数据源集成</strong>：集成外部数据源统一分析展示。</p>
</li>
<li data-start="1325" data-end="1363">
<p data-start="1327" data-end="1363"><strong data-start="1327" data-end="1343">UC006 用户权限管理</strong>：系统管理员管理普通用户账户与权限。</p>
</li>
<li data-start="1364" data-end="1397">
<p data-start="1366" data-end="1397"><strong data-start="1366" data-end="1380">UC007 系统设置</strong>：配置摄像头、检测算法等参数。</p>
</li>
<li data-start="1398" data-end="1431">
<p data-start="1400" data-end="1431"><strong data-start="1400" data-end="1416">UC008 异常车辆标注</strong>：自动识别并标注异常车辆。</p>
</li>
<li data-start="1432" data-end="1470">
<p data-start="1434" data-end="1470"><strong data-start="1434" data-end="1451">UC009 数据查询与分析</strong>：支持历史数据检索与分析图表生成。</p>
</li>
<li data-start="1471" data-end="1502">
<p data-start="1473" data-end="1502"><strong data-start="1473" data-end="1487">UC010 界面定制</strong>：用户个性化定制系统界面。</p>
</li>
</ul>
<h2 data-start="1504" data-end="1518">5. 系统体系架构</h2>
<p data-start="1520" data-end="1537">系统采用<strong data-start="1524" data-end="1534">四层分层架构</strong>：</p>
<ul data-start="1539" data-end="1755">
<li data-start="1539" data-end="1591">
<p data-start="1541" data-end="1591"><strong data-start="1541" data-end="1548">用户层</strong>：管理人员、安保人员、系统管理员。前端基于 Vue，支持导航、数据展示、实时推送。</p>
</li>
<li data-start="1592" data-end="1634">
<p data-start="1594" data-end="1634"><strong data-start="1594" data-end="1601">应用层</strong>：业务逻辑处理，包括用户管理、数据分析、规则匹配、车辆检测等。</p>
</li>
<li data-start="1635" data-end="1696">
<p data-start="1637" data-end="1696"><strong data-start="1637" data-end="1647">服务与模型层</strong>：预警任务处理、摄像头信息管理、YOLOv8+DeepSORT识别追踪、Hitbar流量计数。</p>
</li>
<li data-start="1697" data-end="1755">
<p data-start="1699" data-end="1755"><strong data-start="1699" data-end="1711">数据与基础设施层</strong>：SQLite 数据库存储用户、车辆、预警等数据，配合图片/视频文件存储与备份机制。</p>
</li>
</ul>
<h2 data-start="1757" data-end="1771">6. 核心领域对象</h2>
<ul data-start="1773" data-end="1988">
<li data-start="1773" data-end="1793">
<p data-start="1775" data-end="1793"><strong data-start="1775" data-end="1781">系统</strong>：核心协调管理对象。</p>
</li>
<li data-start="1794" data-end="1824">
<p data-start="1796" data-end="1824"><strong data-start="1796" data-end="1806">检测核心模块</strong>：负责检测识别、标注和数据导出。</p>
</li>
<li data-start="1825" data-end="1850">
<p data-start="1827" data-end="1850"><strong data-start="1827" data-end="1838">摄像头驱动模块</strong>：视频数据采集接口。</p>
</li>
<li data-start="1851" data-end="1877">
<p data-start="1853" data-end="1877"><strong data-start="1853" data-end="1863">系统平台模块</strong>：操作界面支撑用户交互。</p>
</li>
<li data-start="1878" data-end="1901">
<p data-start="1880" data-end="1901"><strong data-start="1880" data-end="1888">登录模块</strong>：身份验证与安全保障。</p>
</li>
<li data-start="1902" data-end="1930">
<p data-start="1904" data-end="1930"><strong data-start="1904" data-end="1916">界面 UI 模块</strong>：界面美化与个性化配置。</p>
</li>
<li data-start="1931" data-end="1956">
<p data-start="1933" data-end="1956"><strong data-start="1933" data-end="1941">专业设备</strong>：支持系统功能的硬件基础。</p>
</li>
<li data-start="1957" data-end="1988">
<p data-start="1959" data-end="1988"><strong data-start="1959" data-end="1970">车辆 / 用户</strong>：被检测对象 / 系统操作对象。</p>
</li>
</ul>
<h2 data-start="1990" data-end="2004">7. 关键业务流程</h2>
<ul data-start="2006" data-end="2141">
<li data-start="2006" data-end="2049">
<p data-start="2008" data-end="2049"><strong data-start="2008" data-end="2018">用户权限管理</strong>：系统管理员为普通用户配置摄像头访问权限，实现细粒度管控。</p>
</li>
<li data-start="2050" data-end="2099">
<p data-start="2052" data-end="2099"><strong data-start="2052" data-end="2062">数据分析流程</strong>：实时采集数据生成饼图、折线图、弦图等可视化图表，可导出报表辅助决策。</p>
</li>
<li data-start="2100" data-end="2141">
<p data-start="2102" data-end="2141"><strong data-start="2102" data-end="2113">摄像头管理流程</strong>：添加、配置摄像头和检测线，制定预警规则并保存配置。</p>
</li>
</ul>
<h2 data-start="2143" data-end="2157">8. 技术方案概述</h2>
<ul data-start="2159" data-end="2473">
<li data-start="2159" data-end="2229">
<p data-start="2161" data-end="2229"><strong data-start="2161" data-end="2169">前端技术</strong>：Vue 框架 + ECharts（饼图、折线图）+ D3（弦图）+ SocketIO 前端包，支持实时渲染与交互。</p>
</li>
<li data-start="2230" data-end="2307">
<p data-start="2232" data-end="2307"><strong data-start="2232" data-end="2240">后端技术</strong>：FastAPI + SQLAlchemy + PyJWT + Python-SocketIO，支持异步处理、权限校验、数据存储。</p>
</li>
<li data-start="2308" data-end="2371">
<p data-start="2310" data-end="2371"><strong data-start="2310" data-end="2319">模型与检测</strong>：YOLOv8n + DeepSORT + 自研 Hitbar 算法，支持实时检测、追踪与流量计数。</p>
</li>
<li data-start="2372" data-end="2424">
<p data-start="2374" data-end="2424"><strong data-start="2374" data-end="2383">传输与通信</strong>：RTSP 拉流、JPEG stream 传输、WebSocket 推送预警。</p>
</li>
<li data-start="2425" data-end="2473">
<p data-start="2427" data-end="2473"><strong data-start="2427" data-end="2435">存储方案</strong>：SQLite 数据库（实时缓存+持久化）、图片视频文件存储、备份机制。</p>
</li>
</ul>
<h2 data-start="2475" data-end="2491">9. 性能与扩展性要求</h2>
<ul data-start="2493" data-end="2585">
<li data-start="2493" data-end="2512">
<p data-start="2495" data-end="2512">实时检测延迟低、识别准确性高。</p>
</li>
<li data-start="2513" data-end="2537">
<p data-start="2515" data-end="2537">系统模块解耦、支持分布式部署与水平扩展。</p>
</li>
<li data-start="2538" data-end="2561">
<p data-start="2540" data-end="2561">可灵活扩展新预警规则、新数据分析维度。</p>
</li>
<li data-start="2562" data-end="2585">
<p data-start="2564" data-end="2585">支持高并发环境下的数据处理与存储访问。</p></li></ul><!--EndFragment-->
</body>
</html>