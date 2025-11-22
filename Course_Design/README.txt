# 汽车租赁网站系统

一个完整的汽车租赁管理系统，包含客户端、门店端和系统管理员三个模块。

## 技术栈

- **前端**: HTML + CSS + JavaScript
- **后端**: Python (Flask)
- **数据库**: MySQL

## 项目结构

```
Course_Design/
├── backend/                    # 后端目录
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py            # Flask主程序
│   │   ├── config.py          # 配置文件
│   │   ├── models/            # 数据模型
│   │   ├── routes/            # 路由
│   │   │   ├── client.py      # 客户端接口
│   │   │   ├── store.py       # 门店端接口
│   │   │   └── admin.py       # 管理员接口
│   │   └── utils/             # 工具函数
│   ├── requirements.txt
│   └── run.py
├── frontend/                   # 前端目录
│   ├── client/                # 客户端页面
│   ├── store/                 # 门店端页面
│   ├── admin/                 # 管理员页面
│   ├── css/
│   └── js/
├── database/
│   └── schema.sql             # 数据库建表脚本
└── README.md
```

## 安装和运行

### 1. 数据库配置

首先，确保已安装 MySQL 数据库。

```bash
# 登录MySQL
mysql -u root -p

# 执行建表脚本
source database/schema.sql
```

或者直接导入：
```bash
mysql -u root -p < database/schema.sql
```

**如果数据库已存在**，需要运行迁移脚本添加新字段：
```bash
mysql -u root -p car_rental < database/migration_add_store_business.sql
```

### 2. 后端配置

进入后端目录并安装依赖：

```bash
cd backend
pip install -r requirements.txt
```

创建 `.env` 文件（可选，用于配置数据库连接）：

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DB=car_rental
SECRET_KEY=your_secret_key
```

如果不想使用 `.env` 文件，可以直接修改 `backend/app/config.py` 中的默认配置。

运行后端服务：

```bash
python run.py
```

后端服务将在 `http://localhost:5000` 启动。

### 3. 前端配置

前端是纯静态文件，可以直接在浏览器中打开，或者使用简单的HTTP服务器：

```bash
# 使用Python内置服务器
cd frontend
python -m http.server 8000

# 或使用Node.js的http-server
npx http-server -p 8000
```

然后访问：
- 客户端: `http://localhost:8000/client/index.html`
- 门店端: `http://localhost:8000/store/login.html`
- 管理员: `http://localhost:8000/admin/login.html`

## 默认账号

### 管理员账号
- 用户名: `admin`
- 密码: `admin123`

### 门店账号
需要先在管理员后台创建门店管理员账号，然后关联到门店。

### 客户端账号
用户需要自行注册。

## 功能模块

### 客户端功能
- ✅ 用户注册/登录
- ✅ 浏览可用车辆
- ✅ 查看车辆详情
- ✅ 创建租赁订单
- ✅ 查看我的订单
- ✅ 订单状态跟踪
- ✅ 个人资料管理

### 门店端功能
- ✅ 门店管理员登录（使用门店账户）
- ✅ 车辆管理（添加/编辑/删除车辆）
- ✅ 查看门店车辆列表
- ✅ 订单审核（确认/拒绝/取消订单）
- ✅ 数据统计（客户数据、浏览数据、车辆数据、收入统计等）
- ✅ 门店信息管理
- ✅ 营业状态管理（营业/打烊）
- ✅ 营业时间设置（自定义营业时间）
- ✅ 实时数据刷新

### 系统管理员功能
- ✅ 管理员登录
- ✅ 用户管理（查看/禁用/启用）
- ✅ 门店管理（添加/编辑/删除门店）
- ✅ 系统数据统计
- ✅ 订单监控
- ✅ 系统设置

## API接口说明

### 客户端接口 (`/api/client`)
- `POST /register` - 用户注册
- `POST /login` - 用户登录
- `POST /logout` - 用户退出
- `GET /cars` - 获取车辆列表
- `GET /car/<id>` - 获取车辆详情
- `POST /orders` - 创建订单
- `GET /my-orders` - 获取我的订单
- `GET /profile` - 获取个人信息
- `PUT /profile` - 更新个人信息

### 门店端接口 (`/api/store`)
- `POST /login` - 门店登录（使用门店账户）
- `POST /logout` - 门店退出
- `GET /cars` - 获取门店车辆列表
- `POST /cars` - 添加车辆
- `PUT /cars/<id>` - 更新车辆
- `DELETE /cars/<id>` - 删除车辆
- `GET /orders` - 获取门店订单
- `POST /orders/<id>/confirm` - 确认订单（审核通过）
- `POST /orders/<id>/cancel` - 取消/拒绝订单
- `GET /stats` - 获取门店统计数据（包括客户数据、车辆数据、收入等）
- `GET /info` - 获取门店信息
- `PUT /info` - 更新门店信息（包括营业状态、营业时间等）

### 管理员接口 (`/api/admin`)
- `POST /login` - 管理员登录
- `POST /logout` - 管理员退出
- `GET /users` - 获取用户列表
- `PUT /users/<id>/status` - 更新用户状态
- `GET /stores` - 获取门店列表
- `POST /stores` - 添加门店
- `PUT /stores/<id>` - 更新门店
- `DELETE /stores/<id>` - 删除门店
- `GET /stats` - 获取系统统计
- `GET /orders` - 获取所有订单

## 注意事项

1. **密码安全**: 当前版本密码以明文存储，生产环境请使用密码加密（如 bcrypt）
2. **会话管理**: 当前使用 Flask session，生产环境建议使用 JWT
3. **跨域配置**: 已配置 CORS，允许跨域请求
4. **数据库连接**: 确保 MySQL 服务正在运行，并且数据库已创建

## 开发建议

1. 使用虚拟环境管理 Python 依赖
2. 使用 `.env` 文件管理敏感配置信息
3. 生产环境部署时，使用 Gunicorn 或 uWSGI 运行 Flask 应用
4. 前端可以使用 Webpack 等工具进行打包优化
5. 添加单元测试和集成测试

## 许可证

MIT License

## 作者

汽车租赁系统开发团队

