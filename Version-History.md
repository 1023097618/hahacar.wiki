# **智能交通监控系统源代码版本解读报告**  

## **1. 版本概览**  
本项目采用**三阶段迭代开发模式**，逐步完善功能架构与技术实现。以下对各版本的核心代码模块进行解读。  

---

## **2. 版本一：基础功能实现（2025.2.7-2025.3.8）**  
**核心代码模块**：  
### **（1）摄像头拉流与画面采集**  
```python  
# 基于OpenCV的RTSP拉流（局域网摄像头配置）  
import cv2  

def capture_stream(rtsp_url):  
    cap = cv2.VideoCapture(rtsp_url)  
    while True:  
        ret, frame = cap.read()  
        if not ret:  
            print("Stream disconnected, reconnecting...")  
            cap = cv2.VideoCapture(rtsp_url)  
            continue  
        # 推送到检测模块  
        vehicle_detection(frame)  
```  
**技术要点**：  
- 采用**RTSP协议**接入摄像头  
- 断流自动重连机制  

### **（2）YOLOv8 + DeepSORT 集成**  
```python  
# YOLOv8检测 + DeepSORT追踪  
from ultralytics import YOLO  
from deep_sort import DeepSort  

model = YOLO("yolov8n.pt")  
tracker = DeepSort(model_path="deep_sort/mars-small128.pb")  

def vehicle_detection(frame):  
    results = model(frame, classes=[2, 3, 5, 7])  # 仅检测车辆类  
    detections = []  
    for box in results[0].boxes:  
        x1, y1, x2, y2 = map(int, box.xyxy[0])  
        conf = box.conf[0]  
        detections.append(([x1, y1, x2, y2], conf, box.cls[0]))  
    
    # DeepSORT追踪  
    tracked_objects = tracker.update(detections, frame)  
    return tracked_objects  
```  
**优化点**：  
- 限定检测类别（`classes=[2,3,5,7]` 对应car/motorcycle/bus/truck）  
- 采用轻量化`yolov8n.pt`模型平衡性能  

### **（3）SQLite 数据存储设计**  
```sql  
-- 车辆检测记录表  
CREATE TABLE vehicle_logs (  
    id INTEGER PRIMARY KEY AUTOINCREMENT,  
    track_id INT,  
    vehicle_type TEXT,  -- car/truck/bus  
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,  
    camera_id TEXT  
);  

-- 用户权限表  
CREATE TABLE users (  
    username TEXT PRIMARY KEY,  
    password_hash TEXT,  -- SHA-256加密  
    role TEXT  -- admin/operator/viewer  
);  
```  
**设计亮点**：  
- 记录车辆轨迹ID（`track_id`）便于后续分析  
- 密码采用**SHA-256哈希存储**  

---

## **3. 版本二：高级功能开发（2025.3.8-2025.4.11）**  
### **（1）Hitbar 检测线逻辑**  
```python  
# 检测线计数（虚拟线圈法）  
def hitbar_crossing(tracked_objects, line_y):  
    crossings = []  
    for obj in tracked_objects:  
        x1, y1, x2, y2, track_id, _ = obj  
        center_y = (y1 + y2) / 2  
        if prev_pos[track_id] < line_y <= center_y:  # 从上方穿过  
            crossings.append(track_id)  
        prev_pos[track_id] = center_y  
    return crossings  
```  
**实现方式**：  
- 记录车辆中心点坐标，判断是否跨越`line_y`阈值  

### **（2）弦图（Chord Diagram）数据生成**  
```javascript  
// 前端D3.js实现定向车流弦图  
function drawChord(data) {  
    const chord = d3.chord()  
        .padAngle(0.05)  
        .sortSubgroups(d3.descending);  

    const arc = d3.arc().innerRadius(200).outerRadius(220);  
    const ribbon = d3.ribbon().radius(200);  

    // 渲染逻辑...  
}  
```  
**创新点**：  
- 直观展示**区域间车流方向与流量**  

### **（3）预警规则引擎**  
```python  
# 基于规则的预警触发  
def check_alerts(vehicle):  
    alerts = []  
    if vehicle.type == "truck" and zone == "school":  
        alerts.append("TRUCK_IN_SCHOOL_ZONE")  
    if congestion_level() > 0.8:  
        alerts.append("HIGH_CONGESTION")  
    return alerts  
```  
**规则类型**：  
- 车辆类型限制（如货车禁行）  
- 拥堵度阈值（实时计算车道占有率）  

---

## **4. 版本三：扩展功能（2025.5.27-2025.5.30）**  
### **（1）司机预约小程序对接**  
```python  
# 微信小程序API交互  
@app.post("/api/checkin")  
def handle_checkin(license_plate: str):  
    if license_plate in reserved_vehicles:  # 预约数据库查询  
        return {"status": "granted"}  
    else:  
        trigger_alert("UNAUTHORIZED_VEHICLE")  
```  
**联动逻辑**：  
- 车牌识别结果与预约数据库比对  

### **（2）大模型引导提示**  
```python  
# OpenAI API接入  
def get_usage_guide(question):  
    response = openai.ChatCompletion.create(  
        model="gpt-4",  
        messages=[{"role": "system", "content": "你是一个智能交通系统助手"}]  
    )  
    return response.choices[0].message.content  
```  

---

## **5. 版本演进总结**  
| **维度**       | **版本一**                  | **版本二**                      | **版本三**                |  
|----------------|---------------------------|-------------------------------|-------------------------|  
| **核心技术**    | OpenCV+YOLOv8+DeepSORT    | D3.js可视化+规则引擎            | 小程序+LLM集成          |  
| **数据流**      | 视频→检测→SQLite           | 检测→分析→可视化                | 多端数据联动            |  
| **安全设计**    | 基础用户权限               | 预警敏感操作日志                | 密码加密+API鉴权        |  

**代码质量提升**：  
- 从硬编码参数→配置文件化管理（如`config.yaml`定义预警阈值）  
- 前后端接口标准化（RESTful API + Swagger文档）  

**后续优化方向**：  
1. 引入**FPGA加速**提升检测帧率  
2. 开发**移动端告警推送**功能  
3. 增加**多摄像头协同分析**逻辑  

