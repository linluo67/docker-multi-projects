# Broken Config - Intentional errors for testing
FROM nonexistent-image:latest

# 错误的指令语法
EXPOSE invalid-port
EXPOSE 8080 9000

# 环境变量设置错误
ENV MISSING_VALUE
ENV DB_PASSWORD=
ENV VALID_VAR=working
ENV ANOTHER_VAR with spaces and no quotes

# 卷挂载配置错误
VOLUME ["/invalid/path"
VOLUME /missing/bracket

# 用户配置错误（但仍是有效语法）
USER root

# 工作目录设置
WORKDIR /app

# 复制不存在的文件（运行时错误，但语法正确）
COPY missing-file.txt /app/

# 运行命令
RUN echo "This will fail during build"

# 启动命令
CMD ["python", "nonexistent-app.py"]
