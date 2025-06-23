# 系统安装部署文档

## 1. 系统运行环境要求

### 1.1 软件环境
- **操作系统**：Windows 10 (64位)
- **编译工具**：
  - Python 3.11
  - npm 10.9.2
  - Microsoft Visual C++ 14.0

### 1.2 硬件要求
- **CPU**：4个处理器，每个处理器2个内核
- **内存**：4GB 或以上
- **硬盘空间**：60GB 可用空间

## 2. 系统版本信息

- **项目版本**：V1.0
- **Git仓库版本号**：v1.0.0
- **系统架构**：前后端分离架构
  - 前端：Vue.js
  - 后端：FastAPI

## 3. 源代码目录结构

- **前端路径**：`./hahacar/hahacar-page`
- **后端路径**：`./hahacar/hahacar_server`

## 4. 系统安装部署步骤

### 4.1 环境准备

1. 安装Python 3.11
2. 安装Node.js (包含npm 10.9.2)
3. 安装Microsoft Visual C++ 14.0

### 4.2 前端部署

1. 打开命令提示符，导航至前端目录：
   ```cmd
   cd ./hahacar/hahacar-page
   ```
2. 安装前端依赖：
   ```cmd
   npm install
   ```

### 4.3 后端部署

1. 打开命令提示符，导航至后端目录：
   ```cmd
   cd ./hahacar/hahacar_server
   ```
2. 安装Python依赖：
   ```cmd
   pip install -r requirements.txt
   ```

### 4.4 启动系统

1. 执行项目根目录下的`start.bat`脚本文件，该脚本将：
   - 启动前端服务
   - 启动后端服务
   - 自动打开浏览器访问系统

   或手动执行以下命令：
   ```cmd
   cd hahacar-page
   start npm run serve
   cd ..
   cd hahacar_server
   start uvicorn main:app --host 0.0.0.0 --port 8081
   start http://localhost:8080
   ```

## 5. 虚拟机部署说明

### 5.1 虚拟机基本信息
- **操作系统**：Windows 10 x64
- **登录凭证**：
  - 用户名：hahacar
  - 密码：123456

### 5.2 系统管理员账号
- **用户名**：yuxin
- **密码**：123456

## 6. 系统访问

- 系统启动后，默认通过浏览器访问：
  ```
  http://localhost:8080
  ```
- 后端API服务运行在：
  ```
  http://localhost:8081
  ```

## 7. 注意事项

1. 确保所有环境依赖已正确安装
2. 首次运行前需执行`npm install`和`pip install -r requirements.txt`
3. 确保8080和8081端口未被占用
4. 如遇C++相关错误，请检查Microsoft Visual C++ 14.0是否安装正确