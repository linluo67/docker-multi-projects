# API Service - Python with Multi-stage Build (多阶段构建)

# 第一阶段：构建阶段
FROM python:3.11-slim as builder

# 安装构建依赖
RUN apt-get update && apt-get install -y \
    build-essential \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# 设置工作目录
WORKDIR /app

# 复制依赖文件
COPY requirements.txt .

# 安装Python依赖到用户目录
RUN pip install --user --no-cache-dir --disable-pip-version-check -r requirements.txt

# 第二阶段：运行阶段
FROM python:3.11-slim

# 安装运行时依赖
RUN apt-get update && apt-get install -y \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# 创建非root用户 (安全配置)
RUN groupadd -r appuser && useradd -r -g appuser appuser

# 设置工作目录
WORKDIR /app

# 从构建阶段复制Python包
COPY --from=builder /root/.local /home/appuser/.local

# 确保Python包在PATH中
ENV PATH=/home/appuser/.local/bin:$PATH

# 复制应用代码
COPY . .

# 创建必要目录
RUN mkdir -p /app/logs /app/uploads /app/static

# 设置文件权限
RUN chown -R appuser:appuser /app

# 切换到非root用户
USER appuser

# 暴露端口
EXPOSE 8000
EXPOSE 8001
EXPOSE 5432

# 设置环境变量
ENV PYTHONPATH=/app
ENV PYTHONUNBUFFERED=1
ENV DATABASE_URL=postgresql://user:pass@localhost:5432/apidb
ENV REDIS_URL=redis://localhost:6379
ENV SECRET_KEY=your-secret-key-here
ENV DEBUG=False
ENV ALLOWED_HOSTS=localhost,127.0.0.1
ENV CORS_ORIGIN=http://localhost:3000

# 健康检查
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8000/health/ || exit 1

# 数据卷
VOLUME ["/app/logs", "/app/uploads", "/app/static"]

# 启动命令
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "4", "app.wsgi:application"]
