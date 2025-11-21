# Web Frontend - Node.js with Alpine (轻量镜像)
FROM node:18-alpine

# 设置工作目录
WORKDIR /app

# 设置非root用户 (安全配置)
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

# 复制依赖文件
COPY package*.json ./

# 安装依赖
RUN npm ci --only=production && npm cache clean --force

# 复制应用代码
COPY . .

# 创建静态文件目录
RUN mkdir -p /app/public /app/.next

# 设置文件权限
RUN chown -R nextjs:nodejs /app
USER nextjs

# 暴露端口
EXPOSE 3000
EXPOSE 9229

# 设置环境变量
ENV NODE_ENV=production
ENV PORT=3000
ENV API_URL=http://localhost:8000
ENV REDIS_URL=redis://localhost:6379
ENV DEBUG_PORT=9229

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/api/health || exit 1

# 数据卷
VOLUME ["/app/uploads", "/app/logs"]

# 启动命令
CMD ["npm", "start"]
