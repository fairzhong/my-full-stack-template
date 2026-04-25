# my-full-stack

## 环境要求

- Python `>=3.10,<4.0`
- `uv`
- `bun`
- PostgreSQL（本地或远程均可）

## 运行前配置

在项目根目录配置 `.env`（至少保证这些变量正确）：

- `POSTGRES_SERVER`
- `POSTGRES_PORT`
- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `SECRET_KEY`
- `FIRST_SUPERUSER`
- `FIRST_SUPERUSER_PASSWORD`

## 安装与运行

### 1. 安装依赖（首次或依赖变更后执行）

```bash
cd backend
uv sync

cd frontend
bun install
```

### 2. 开发模式运行

启动后端：

```bash
cd backend
uv run bash scripts/prestart.sh
uv run fastapi dev app/main.py
```

后端地址：`http://127.0.0.1:8000`  
接口文档：

- Swagger: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

启动前端（新终端）：

```bash
cd frontend
bun run dev --host 127.0.0.1 --port 5173
```

前端地址：`http://127.0.0.1:5173`

### 3. 生产构建与运行（可选）

后端：

```bash
cd backend
uv run bash scripts/prestart.sh
uv run fastapi run --workers 4 app/main.py
```

前端：

```bash
cd frontend
bun run build
bun run preview --host 127.0.0.1 --port 4173
```

前端构建产物：`frontend/dist`

## 默认登录（取决于 `.env`）

- 用户名：`FIRST_SUPERUSER`
- 密码：`FIRST_SUPERUSER_PASSWORD`
