# ========== 第一阶段：构建 Vue 前端 ==========
ARG DOCKER_REGISTRY_PREFIX=
FROM ${DOCKER_REGISTRY_PREFIX}node:20-alpine AS builder

ARG NPM_REGISTRY=https://registry.npmjs.org

WORKDIR /app

# 复制 package 文件
COPY package.json package-lock.json* ./

# 默认使用官方 npm 源，可通过 NPM_REGISTRY 构建参数切换国内镜像
RUN npm config set registry "${NPM_REGISTRY}" && npm ci

# 复制源码并构建
COPY . .
RUN npm run build

# ========== 第二阶段：使用 Nginx 提供静态文件 ==========
FROM ${DOCKER_REGISTRY_PREFIX}nginx:alpine

# 复制构建产物到 Nginx 默认静态目录
COPY --from=builder /app/dist /usr/share/nginx/html

# 复制自定义 Nginx 配置
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
