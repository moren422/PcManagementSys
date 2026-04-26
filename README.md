# 电脑配件管理系统

一个轻量级的前后端分离的电脑配件库存管理系统，采用 **Vue 3 + Spring Boot** 技术栈，无需数据库，数据持久化到本地 JSON 文件。

## 技术栈

### 前端
- **框架**: Vue 3 (Composition API)
- **构建工具**: Vite 8
- **UI 组件库**: Element Plus 2
- **HTTP 客户端**: Axios

### 后端
- **框架**: Spring Boot 3.5.4
- **语言**: Java 17
- **构建工具**: Maven
- **JSON 处理**: Jackson

## 功能特性

### 核心功能
- **配件管理**: 新增、编辑、删除电脑配件
- **多条件查询**: 支持按关键词、分类、最低库存筛选
- **实时统计**: 自动计算总库存数量和库存总值
- **响应式界面**: 适配桌面端和移动端

### 支持的配件分类
系统预设以下配件分类：
- CPU、主板、内存、显卡
- 硬盘/SSD、电源、机箱、散热器
- 显示器、键鼠、其他

### 数据字段
| 字段 | 说明 | 类型 |
|------|------|------|
| id | 唯一标识 | UUID |
| name | 配件名称 | String |
| category | 分类 | String |
| brand | 品牌 | String |
| model | 型号 | String |
| price | 单价 | BigDecimal |
| stock | 库存数量 | Integer |
| location | 存放位置 | String |
| remark | 备注 | String |
| createdAt | 创建时间 | ISO 8601 |
| updatedAt | 更新时间 | ISO 8601 |

## 项目结构

```
PcManagementSys/
├── backend/                    # 后端项目
│   ├── data/
│   │   └── parts.json         # 数据存储文件
│   ├── src/main/java/com/wodima/parts/
│   │   ├── PartsManagerApplication.java    # 启动类
│   │   ├── model/
│   │   │   └── Part.java                  # 数据模型
│   │   ├── service/
│   │   │   ├── PartService.java           # 业务逻辑
│   │   │   └── NotFoundException.java     # 异常定义
│   │   ├── storage/
│   │   │   ├── PartStore.java             # JSON 存储
│   │   │   └── StorageException.java      # 存储异常
│   │   └── web/
│   │       ├── PartController.java        # REST API 控制器
│   │       ├── GlobalExceptionHandler.java # 全局异常处理
│   │       └── dto/
│   │           └── PartUpsertRequest.java # 请求 DTO
│   ├── src/main/resources/
│   │   └── application.yml                 # 配置文件
│   ├── pom.xml                              # Maven 配置
│   └── target/
│       └── parts-manager-0.0.1-SNAPSHOT.jar
│
├── frontend/                   # 前端项目
│   ├── src/
│   │   ├── api/
│   │   │   ├── client.js      # Axios 客户端
│   │   │   └── parts.js       # API 封装
│   │   ├── components/
│   │   │   └── PartsPage.vue  # 主页面组件
│   │   ├── App.vue
│   │   ├── main.js
│   │   └── style.css
│   ├── public/
│   ├── index.html
│   ├── vite.config.js          # Vite 配置（含代理）
│   └── package.json
│
└── README.md
```

## API 接口

### 基础路径
`http://localhost:8080/api/parts`

### 接口列表

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/api/parts` | 查询配件列表 |
| POST | `/api/parts` | 新增配件 |
| PUT | `/api/parts/{id}` | 更新配件 |
| DELETE | `/api/parts/{id}` | 删除配件 |

### GET /api/parts - 查询列表

**查询参数**:
| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| keyword | String | 否 | 关键词搜索（名称/品牌/型号/分类/存放位置） |
| category | String | 否 | 分类筛选 |
| minStock | Integer | 否 | 最低库存筛选 |

**响应示例**:
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "金士顿 DDR5 32GB",
    "category": "内存",
    "brand": "Kingston",
    "model": "FURY Beast",
    "price": 699.00,
    "stock": 50,
    "location": "A1-货架",
    "remark": "游戏专用内存",
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-16T14:20:00Z"
  }
]
```

### POST /api/parts - 新增配件

**请求体**:
```json
{
  "name": "金士顿 DDR5 32GB",
  "category": "内存",
  "brand": "Kingston",
  "model": "FURY Beast",
  "price": 699.00,
  "stock": 50,
  "location": "A1-货架",
  "remark": "游戏专用内存"
}
```

**必填字段**: `name`, `category`, `price`, `stock`

### PUT /api/parts/{id} - 更新配件

**请求体** 同 POST，更新时间自动更新。

### DELETE /api/parts/{id} - 删除配件

无请求体，删除成功返回 200 OK。

## 快速开始

### 环境要求
- JDK 17+
- Maven 3.8+
- Node.js 18+
- npm 或 pnpm

### 启动后端

```bash
cd backend

# 方式一：Maven 直接运行
mvn spring-boot:run

# 方式二：打包后运行
mvn clean package
java -jar target/parts-manager-0.0.1-SNAPSHOT.jar
```

后端服务默认端口: **8080**

### 启动前端

```bash
cd frontend

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

前端服务默认地址: **http://localhost:5173**

开发环境已配置 `/api` 代理到 `http://localhost:8080`，无需处理跨域问题。

### 生产构建

```bash
cd frontend
npm run build
```

构建产物将输出到 `frontend/dist` 目录，可部署到任意静态文件服务器。

## 配置说明

### 后端配置 (application.yml)

```yaml
server:
  port: 8080                    # 服务端口

app:
  storage:
    file: data/parts.json       # 数据文件路径

spring:
  jackson:
    serialization:
      write-dates-as-timestamps: false
```

### 前端代理配置 (vite.config.js)

```javascript
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
})
```

## 数据管理

### 数据文件位置
- 开发环境: `backend/data/parts.json`
- JAR 运行: 相对于 JAR 包的 `data/parts.json`

### 重置数据
删除或清空 `parts.json` 文件，系统会自动创建空数组 `[]`。

### 并发安全
后端使用 `ReentrantReadWriteLock` 读写锁保证文件并发访问安全。

## 界面预览

系统主界面包含：
1. **顶部标题栏**: 系统名称 + 新增按钮
2. **查询区域**:
   - 关键词搜索框
   - 分类下拉选择
   - 最低库存输入
   - 实时统计：总库存数量、库存总值
3. **配件列表**:
   - 展示所有配件信息
   - 支持编辑/删除操作
4. **新增/编辑弹窗**: 完整的配件表单

## 特点优势

1. **零数据库依赖**: 无需安装 MySQL/PostgreSQL 等数据库，部署简单
2. **轻量级架构**: Spring Boot + Vue 3 标准前后端分离
3. **开箱即用**: 预设配件分类，直接可用
4. **易于扩展**: 基于标准 REST API，可轻松对接其他系统
5. **数据可视化**: 实时库存统计，一目了然

## License

MIT License
