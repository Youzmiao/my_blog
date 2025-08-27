---
title: Docker Compose  # 文章标题
date: 2025-08-21 10:00:00  # 文章发布日期
tags:
  - Docker Compose
categories: 工具
---
如果你已经踏入了 Docker 的大门，却还在为管理多个容器、配置复杂的网络和数据卷而头疼，那么这篇文章就是为你准备的。今天，我将带你认识 Docker 世界的“魔法编排棒”—— Docker Compose。通过这篇保姆级的教程，你将告别繁琐的命令行，学会用一个文件定义和运行整个应用，真正实现“一键启停”，让开发和部署流程丝般顺滑！

# 还在手动 `docker run`？别卷了，用 Docker Compose 一键起飞！

> **摘要**：如果你已经踏入了 Docker 的大门，却还在为管理多个容器、配置复杂的网络和数据卷而头疼，那么这篇文章就是为你准备的。今天，我将带你认识 Docker 世界的“魔法编排棒”—— Docker Compose。通过这篇保姆级的教程，你将告别繁琐的命令行，学会用一个文件定义和运行整个应用，真正实现“一键启停”，让开发和部署流程丝般顺滑！

---

## 楔子：那个被 `docker run` 支配的午后

想象一下这个场景：你正在开发一个Web应用，它不算复杂，也就一个前端服务、一个后端API服务，再加一个Redis缓存，最后还有一个MySQL数据库。

为了在本地把这个环境跑起来，你打开终端，深吸一口气，开始敲击键盘：

1.  先创建一个网络，好让这几个兄弟能互相找到对方...
    ```shell
    docker network create my-app-net
    ```
2.  启动MySQL容器，挂载数据卷，设置密码，连接到网络...
    ```shell
    docker run -d --name db --net my-app-net -v mysql-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=secret mysql:8.0
    ```
3.  启动Redis容器，连接到网络...
    ```shell
    docker run -d --name redis --net my-app-net redis:alpine
    ```
4.  启动后端API容器，映射端口，连接到网络，设置一堆环境变量指向数据库和Redis...
    ```shell
    docker run -d --name api --net my-app-net -p 8080:8080 -e DB_HOST=db -e REDIS_HOST=redis my-api-image
    ```
5.  最后启动前端容器，也得连接网络，还得告诉它API在哪...

一套操作下来，命令行敲得火花四溅。万一哪个参数写错了，或者需要重启整个环境，那又是一场灾难。

**难道就没有更优雅的方式吗？**

当然有！这就是 **Docker Compose** 登场的时候了。

## 什么是 Docker Compose？应用的“部署食谱”！

简单来说，**Docker Compose 是一个用于定义和运行多容器 Docker 应用程序的工具**。

你可以把它想象成一份应用的**“部署食谱”** (`docker-compose.yml` 文件)。你在这份食谱上写清楚你的应用需要哪些“食材”（服务，如Web、DB），每种食材要怎么处理（使用哪个镜像、映射什么端口、挂载什么数据卷），以及食材之间的烹饪顺序（依赖关系）。

然后，你只需要对着厨房喊一声（执行一个命令 `docker-compose up`），Docker Compose 就会自动帮你把所有菜（容器）做得明明白白。

## Docker Compose 的三大核心概念

要读懂这份“食谱”，你需要了解三个核心概念：

1.  **服务 (Services)**
    一个服务 (`service`) 代表一个应用容器的配置。比如你的 `api` 服务、`db` 服务，它们都是独立的服务。

2.  **网络 (Networks)**
    Compose 会自动为你的所有服务创建一个默认的网络。最神奇的是，在这个网络里，你可以直接**用服务名作为主机名**来通信！比如，你的 `api` 服务可以直接访问 `db` 来连接数据库，完全不用关心IP地址。

3.  **卷 (Volumes)**
    `volume` 用于数据的持久化。数据库文件、用户上传的内容等重要数据，通过卷挂载到宿主机上，即使容器被删除了，数据依然安然无恙。

## 魔法的核心：`docker-compose.yml` 文件

下面，我们来看一个实际的 `docker-compose.yml` 文件，它定义了一个Flask Web应用和一个Redis服务。

```yaml
# docker-compose.yml

# 指定Compose文件的版本号，推荐使用 "3.8" 或更高版本
version: "3.8"

# 定义所有服务
services:
  # 第一个服务，我们命名为 "web"
  web:
    # build: . 表示使用当前目录下的 Dockerfile 来构建镜像
    build: .
    # ports: 将宿主机的 8000 端口映射到容器的 5000 端口
    ports:
      - "8000:5000"
    # volumes: 将宿主机当前目录映射到容器的 /code 目录，实现代码热更新
    volumes:
      - .:/code
    # depends_on: 定义启动依赖，表示 web 服务会在 redis 服务启动之后再启动
    depends_on:
      - redis

  # 第二个服务，我们命名为 "redis"
  redis:
    # image: 直接从 Docker Hub 拉取官方的 redis:alpine 镜像
    image: "redis:alpine"