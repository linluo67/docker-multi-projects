# Database Service - PostgreSQL with Health Check
FROM postgres:15-alpine

# 设置环境变量
ENV POSTGRES_DB=appdb
ENV POSTGRES_USER=dbuser
ENV POSTGRES_PASSWORD=dbpass
ENV PGDATA=/var/lib/postgresql/data/pgdata

# 复制初始化脚本
COPY init-scripts/*.sql /docker-entrypoint-initdb.d/

# 暴露端口
EXPOSE 5432

# 健康检查
HEALTHCHECK --interval=10s --timeout=5s --start-period=30s --retries=5 \
  CMD pg_isready -U $POSTGRES_USER -d $POSTGRES_DB || exit 1

# 数据卷
VOLUME ["/var/lib/postgresql/data"]

# 使用默认PostgreSQL启动命令
