# (backend) 构建阶段：基于Go镜像，编译Go代码，生成可执行文件。
FROM golang:1.24-alpine AS backend
WORKDIR /backend-build
COPY go.mod go.sum ./
RUN go mod download
COPY . .
# Please build frontend first, so that the static files are available.
# Refer to `pnpm release` in package.json for the build command.
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go build -ldflags="-s -w" -o memos ./bin/memos/main.go

# （monolithic）最终运行阶段  基地镜像
FROM alpine:latest AS monolithic
WORKDIR /usr/local/memos

# apk是alpine的包管理器  安装时区数据
RUN apk add --no-cache tzdata
ENV TZ="UTC"

# 从backend阶段复制编译好的可执行文件到当前目录
COPY --from=backend /backend-build/memos /usr/local/memos/
# 复制脚本文件到当前工作目录 entrypoint.sh 一般用于初始化环境（检查目录、设置权限）后再启动应用
COPY ./scripts/entrypoint.sh /usr/local/memos/

EXPOSE 5230

# 存储应用数据（数据库文件，用户上传内容）
RUN mkdir -p /var/opt/memos
# 声明/var/opt/memos为卷，用于持久化数据，卷的数据独立于容器的生命周期容器删除后卷数据保留在宿主机
VOLUME /var/opt/memos

ENV MEMOS_MODE="prod"
ENV MEMOS_PORT="5230"

ENTRYPOINT ["./entrypoint.sh", "./memos"]
