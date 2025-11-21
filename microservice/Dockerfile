# Microservice - Go with Security Configuration
FROM golang:1.21-alpine AS builder

# 安装构建依赖
RUN apk add --no-cache git ca-certificates tzdata

# 设置工作目录
WORKDIR /app

# 复制go mod文件
COPY go.mod go.sum ./

# 下载依赖
RUN go mod download

# 复制源代码
COPY . .

# 构建应用
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# 运行镜像
FROM scratch

# 从构建镜像复制ca证书
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/

# 从构建镜像复制时区数据
COPY --from=builder /usr/share/zoneinfo /usr/share/zoneinfo

# 创建非root用户 (安全配置)
# 由于使用scratch镜像，需要从builder复制passwd文件
COPY --from=builder /etc/passwd /etc/passwd

# 创建应用用户
RUN echo 'appuser:x:1001:1001:appuser:/app:/sbin/nologin' >> /etc/passwd

# 设置工作目录
WORKDIR /app

# 从构建镜像复制二进制文件
COPY --from=builder /app/main .

# 切换到非root用户 (安全配置)
USER 1001

# 暴露端口
EXPOSE 8080

# 设置环境变量
ENV GIN_MODE=release
ENV PORT=8080
ENV DB_HOST=localhost
ENV DB_PORT=5432
ENV DB_NAME=microdb
ENV REDIS_ADDR=localhost:6379

# 启动命令
CMD ["./main"]
