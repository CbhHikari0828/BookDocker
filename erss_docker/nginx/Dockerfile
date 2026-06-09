# ---- Stage 1: 构建 UniApp H5 前端 ----
FROM node:22-slim AS h5-builder
WORKDIR /app

# 复制依赖文件
COPY erss/erss/package.json ./

# 用 npm 安装（避免 pnpm 对 uni-app 特殊包的兼容问题）
RUN npm install --legacy-peer-deps

# 补充 pnpm 隐式依赖（npm 不会自动安装）
RUN npm install --legacy-peer-deps @unocss/preset-legacy-compat

# 复制源码（排除 node_modules 避免冲突，static 已在 src/static 中）
COPY erss/erss/src ./src
COPY erss/erss/index.html erss/erss/vite.config.js erss/erss/vite.config.plugins.js erss/erss/uno.config.js erss/erss/pages.config.js erss/erss/postcss.config.js erss/erss/jsconfig.json ./
COPY erss/erss/helpers ./helpers

# 生产环境变量：API 走 Nginx 同源代理
ENV VITE_NODE_ENV=prod
ENV VITE_API_ORIGIN=
ENV VITE_API_PATH=/api
ENV VITE_API_MOCK=0
ENV VITE_ASSETS_MODE=local
ENV VITE_API_TOKEN_KEY=Authorization
ENV VITE_API_SUCCESS_CODE=200

# 构建 H5
RUN npx uni build

# ---- Stage 2: 构建管理后台 ----
FROM node:22-slim AS admin-builder
WORKDIR /app

RUN corepack enable && corepack prepare pnpm@10.10.0 --activate

# 复制整个 monorepo（因为 pnpm workspaces）
COPY erss/vue-vben-admin/ ./

# 覆盖生产环境 API 地址为同源代理
RUN echo 'VITE_GLOB_API_URL=/api' > apps/web-antd/.env.production && \
    echo 'VITE_BASE=/admin/' >> apps/web-antd/.env.production && \
    echo 'VITE_COMPRESS=none' >> apps/web-antd/.env.production && \
    echo 'VITE_PWA=false' >> apps/web-antd/.env.production && \
    echo 'VITE_ROUTER_HISTORY=hash' >> apps/web-antd/.env.production && \
    echo 'VITE_INJECT_APP_LOADING=true' >> apps/web-antd/.env.production && \
    echo 'VITE_ARCHIVER=false' >> apps/web-antd/.env.production

# 安装依赖（CI 模式）
ENV CI=true
RUN pnpm config set approve-builds '*' && \
    pnpm config set confirmModulesPurge false && \
    pnpm install --no-frozen-lockfile

# 构建 web-antd 管理后台
ENV NODE_OPTIONS=--max-old-space-size=2048
RUN pnpm run build:antd

# ---- Stage 3: Nginx 运行 ----
FROM nginx:alpine

# 复制自定义 nginx 配置
COPY erss_docker/nginx/nginx.conf /etc/nginx/nginx.conf

# 复制 UniApp H5 构建产物
COPY --from=h5-builder /app/dist/build/h5 /usr/share/nginx/html/h5

# 复制管理后台构建产物
COPY --from=admin-builder /app/apps/web-antd/dist /usr/share/nginx/html/admin

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
