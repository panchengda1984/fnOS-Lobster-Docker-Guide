# 飞牛NAS (fnOS) Docker 部署 Lobster 工作流引擎指南

## 概述

[Lobster](https://github.com/openclaw/lobster) 是 OpenClaw 生态中的类型化工作流 Shell，支持 JSON-first 管道、任务编排和审批门机制。它可以作为 AI Agent 的工作流引擎，通过结构化流程减少重复规划、降低 token 消耗，同时提高执行确定性与可恢复性。

本指南专门针对 **飞牛NAS (fnOS)** 环境，基于 Docker 容器化方式部署。

---

## 环境要求

| 项目 | 要求 |
|------|------|
| 飞牛NAS系统 | fnOS 0.8.x 及以上 |
| Docker | 已启用（飞牛默认支持） |
| 存储空间 | 至少 500MB 空闲 |
| 网络 | 可访问 GitHub（拉取代码） |

---

## 第一步：SSH 连接 NAS

飞牛NAS 默认开启 SSH。在电脑终端中连接：

```bash
ssh 你的NAS用户名@NAS的IP地址 -p 22
```

> 如果未开启 SSH，请前往飞牛 Web 管理后台 → 设置 → 终端与SSH 中开启。

---

## 第二步：创建项目目录

```bash
# 在飞牛推荐的存储卷上创建工作目录
mkdir -p /vol1/1000/docker/lobster
cd /vol1/1000/docker/lobster

# 创建工作流文件存放目录
mkdir workflows
```

> `/vol1/1000/` 是飞牛默认的用户数据目录，请根据实际情况替换。

---

## 第三步：编写 Dockerfile

在 `/vol1/1000/docker/lobster/` 目录下创建 `Dockerfile`：

```bash
nano Dockerfile
```

粘贴以下内容：

```dockerfile
FROM node:20-alpine

WORKDIR /app

# 安装 pnpm
RUN npm install -g pnpm

# 克隆 Lobster 源码
RUN apk add --no-cache git && \
    git clone https://github.com/openclaw/lobster.git /tmp/lobster && \
    cp -r /tmp/lobster/* /app/ && \
    rm -rf /tmp/lobster && \
    apk del git

# 安装依赖
RUN pnpm install --prod --frozen-lockfile

# 创建工作流挂载目录
RUN mkdir -p /app/workflows

ENTRYPOINT ["node", "/app/bin/lobster.js"]
CMD ["--help"]
```

按 `Ctrl+O` 保存，`Ctrl+X` 退出。

---

## 第四步：构建镜像

```bash
docker build -t lobster-workflow .
```

构建过程约 2-5 分钟，取决于网络速度。

---

## 第五步：创建工作流文件

在 `workflows/` 目录下创建你的第一个工作流。示例 `hello-lobster.yaml`：

```bash
nano workflows/hello-lobster.yaml
```

```yaml
name: hello-lobster
description: 飞牛NAS上的第一个Lobster工作流

steps:
  - id: greet
    run: echo "Lobster 已成功运行在飞牛NAS上！当前时间：$(date)"
    env:
      NAS_PATH: /vol1/1000

  - id: sys_info
    run: |
      echo "===== 系统信息 ====="
      echo "主机名: $(hostname)"
      echo "内核版本: $(uname -r)"
      echo "磁盘使用:"
      df -h /vol1 | tail -1

  - id: complete
    run: echo "工作流执行完毕。"
```

---

## 第六步：运行 Lobster

### 查看帮助

```bash
docker run --rm lobster-workflow --help
```

### 环境检查

```bash
docker run --rm lobster-workflow doctor
```

### 执行工作流

```bash
docker run --rm \
  -v /vol1/1000/docker/lobster/workflows:/app/workflows \
  lobster-workflow run workflows/hello-lobster.yaml
```

---

## 第七步：集成 LLM（连接 AI Agent）

### 配置 OpenClaw Gateway

如果你的 OpenClaw Gateway 也部署在同一台 NAS 上，创建配置文件：

```bash
nano workflows/hermes-agent-task.yaml
```

```yaml
name: hermes-agent-task
args:
  query:
    description: 需要 AI Agent 处理的问题
    default: "分析飞牛NAS当前的存储状况"

steps:
  - id: collect_sys_info
    run: |
      echo "--- NAS 存储状况 ---"
      df -h /vol1
      echo ""
      echo "--- 内存使用 ---"
      free -h
    env:
      OPENCLAW_URL: "http://你的OpenClaw地址:端口"
      OPENCLAW_TOKEN: "你的OpenClaw令牌"

  - id: ai_analysis
    pipeline: >
      llm.invoke --provider openclaw --prompt "
      请以系统管理员的身份，分析以下NAS系统信息并给出优化建议：

      ```
      {{stdin}}
      ```
      "
    stdin: $collect_sys_info.stdout

  - id: save_report
    run: |
      echo "$ai_analysis.stdout" > /app/workflows/report_$(date +%Y%m%d).txt
```

执行：

```bash
docker run --rm \
  -v /vol1/1000/docker/lobster/workflows:/app/workflows \
  -e OPENCLAW_URL="http://你的OpenClaw地址:端口" \
  -e OPENCLAW_TOKEN="你的OpenClaw令牌" \
  lobster-workflow run workflows/hermes-agent-task.yaml --args-json '{"query":"分析存储状况"}'
```

---

## 第八步：设置自动运行（可选）

### 通过飞牛计划任务

1. 打开飞牛 Web 管理后台
2. 进入 **控制面板 → 计划任务**
3. 新建任务，选择 **用户自定义脚本**
4. 填入：

```bash
docker run --rm \
  -v /vol1/1000/docker/lobster/workflows:/app/workflows \
  lobster-workflow run workflows/hello-lobster.yaml \
  >> /vol1/1000/docker/lobster/logs/cron_$(date +\%Y\%m\%d).log 2>&1
```

5. 设置执行周期并保存。

---

## 常用命令速查

| 操作 | 命令 |
|------|------|
| 查看镜像 | `docker images \| grep lobster` |
| 进入容器调试 | `docker run --rm -it --entrypoint sh lobster-workflow` |
| 更新 Lobster | `docker build --no-cache -t lobster-workflow .` |
| 查看日志 | 在 docker run 中不加 `--rm`，然后用 `docker logs` 查看 |
| 清理未使用镜像 | `docker image prune` |

---

## 目录结构

```
/vol1/1000/docker/lobster/
├── Dockerfile              # 镜像构建文件
├── workflows/              # 工作流定义（YAML）
│   ├── hello-lobster.yaml
│   └── hermes-agent-task.yaml
└── logs/                   # 运行日志（可选）
```

---

## 故障排查

### 构建失败 - 网络超时

飞牛NAS 访问 GitHub 可能较慢，可尝试使用代理：

```bash
docker build --build-arg HTTP_PROXY=http://你的代理:端口 -t lobster-workflow .
```

### 权限不足

确保挂载目录的权限正确：

```bash
chmod -R 755 /vol1/1000/docker/lobster/workflows
```

### 容器无法访问 NAS 文件

Docker 挂载需要使用绝对路径，且飞牛的存储卷路径通常以 `/vol1/` 开头。

---

## 参考资源

- [Lobster 官方仓库](https://github.com/openclaw/lobster)
- [OpenClaw 文档](https://docs.openclaw.ai)
- [飞牛NAS 官方社区](https://club.fnnas.com)