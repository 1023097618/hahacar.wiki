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
<!--StartFragment--><!DOCTYPE html><figure class="md-table-fig md-focus" cid="n60" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(245, 245, 245); font-family: &quot;Ink Free&quot;, FZSJ-SGLDXMHJW, &quot;Helvetica Neue&quot;, &quot;Noto Sans&quot;, -apple-system, Ubuntu, &quot;Microsoft YaHei&quot;, Helvetica, &quot;Nimbus Sans L&quot;, Arial, &quot;Liberation Sans&quot;, &quot;Noto Sans CJK SC&quot;, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Source Han Sans SC&quot;, &quot;Source Han Sans CN&quot;, &quot;Wenquanyi Micro Hei&quot;, &quot;WenQuanYi Zen Hei&quot;, &quot;ST Heiti&quot;, SimHei, &quot;WenQuanYi Zen Hei Sharp&quot;, &quot;Source Sans Pro&quot;, sans-serif; font-size: 17.6px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 600; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;">
用户角色 | 职责 | 主要关注点 | 用户故事摘要
-- | -- | -- | --
交通枢纽管理人员 | 制定管理决策、统筹秩序 | 数据分析能力、监控可视化 | 期望系统可精准识别、实时监控、留存数据并支持报表分析
安保人员 | 排查隐患、实时监控 | 简洁界面、快速响应 | 希望系统可标注异常车辆、快速获取关键信息并保存检测结果
系统管理员 | 权限管理、运维、升级 | 系统稳定性、安全性 | 希望轻松管理权限、实时监控性能、支持高效升级与数据恢复

</figure><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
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