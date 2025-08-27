---
title: Docker实战  # 文章标题
date: 2025-08-01 10:00:00  # 文章发布日期
tags:
  - Docker
categories: 总结
---
本文从 Docker 的核心概念与架构出发，详细讲解了在 CentOS 系统上安装和配置 Docker 的完整步骤。您将学习到镜像与容器的生命周期管理、使用数据卷实现数据持久化、通过 Dockerfile 构建自定义镜像，以及配置自定义网络。最后，通过部署 Java 前后端项目的真实案例，本教程将帮助您掌握容器化应用的完整流程，为高效的应用开发与部署打下坚实基础。



# Docker实战

## 1. Docker 概述

#### 为什么需要 Docker？

1.  **项目部署的挑战**:
    * 大型项目组件繁多，运行环境复杂，部署时容易出错。
    * 依赖关系复杂，常常引发兼容性问题。
    * 开发、测试、生产环境之间存在差异，导致“在我这里明明是好的”问题。

2.  **Docker 的解决方案**:
    * **快速交付与运行**: Docker 是一种能够快速交付和运行应用的技术。
    * **环境隔离与打包**: 它可以将程序及其所有依赖、运行环境打包成一个**镜像（Image）**，并迁移到任意支持 Docker 的 Linux 系统上。
    * **沙箱机制**: 运行时，利用沙箱机制形成相互隔离的**容器（Container）**，各个容器互不干扰。
    * **便捷管理**: 容器的启动、停止、移除都可以通过一行命令完成，方便快捷。

#### Docker 架构

* **镜像 (Image)**: Docker 将应用程序及其所需的依赖、函数库、环境、配置等所有文件打包在一起的静态文件包。
* **容器 (Container)**: 镜像被执行后，在内存中运行起来的实例，可以看作一个独立的进程。
* **仓库 (Registry)**: 用于存储和分发 Docker 镜像的地方，例如 Docker Hub。

#### Docker 版本

Docker 分为 CE 和 EE 两大版本：
* **CE (Community Edition)**: 社区版，免费使用。
* **EE (Enterprise Edition)**: 企业版，提供额外的安全性和商业支持，为付费版本。

## 2. Docker 安装 (CentOS)

**前提条件**: Docker 要求 CentOS 系统的内核版本高于 3.10。

**1. 查看内核版本**

```shell
uname -r
```

**2. 更新 yum 包**

```
sudo yum update
```

**3. 卸载旧版本** 如果系统上曾安装过旧版 Docker，请先卸载。

```
sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
```

**4. 安装必要的工具** `yum-utils` 提供了 `yum-config-manager` 功能，另外两个是 `devicemapper` 驱动的依赖。

```
sudo yum install -y yum-utils device-mapper-persistent-data lvm2
```

**5. 设置 yum 源** 推荐使用国内镜像源以加快下载速度。

```
# 使用阿里云镜像源
sudo yum-config-manager --add-repo [http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo](http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo)
```

**6. 查看可选的 Docker 版本** 可以查看仓库中所有可用的 Docker 版本，并选择特定版本进行安装。

```
yum list docker-ce --showduplicates | sort -r
```

**7. 安装 Docker** 选择一个版本进行安装，例如 `docker-ce-18.06.3.ce`。如果不指定版本号，则默认安装最新版。

```
# 语法：sudo yum install <VERSION_STRING>
# 示例：
sudo yum install docker-ce-18.06.3.ce
```

**8. 启动并设置开机自启**

```
sudo systemctl start docker
sudo systemctl enable docker
```

**9. 验证安装** 出现 Client 和 Server 两部分信息，表示 Docker 安装并启动成功。

```
docker version
```

## 3. 容器的基本操作



**1. 查看本地镜像**

```
docker images
```

**2. 搜索镜像** 如果本地没有所需镜像，可以从 Docker Hub 搜索。

```
docker search centos
```

**3. 拉取镜像** 从 Docker Hub 下载镜像到本地。

```
docker pull centos
```

**4. 运行容器** 使用 `docker run` 命令创建并启动一个容器。

```
# -it：使用终端进行交互式操作
# --name=c1：为容器指定一个唯一的名称
# centos:latest：指定要使用的镜像
# /bin/bash：在容器内要执行的命令
docker run -it --name=c1 centos:latest /bin/bash
```

*注意：容器名称必须是唯一的。如果名为 `c1` 的容器已存在，命令将会报错。*



## 4. 开启远程管理



默认情况下，Docker Daemon 只能通过本地的 `unix.sock` 文件进行通信。可以配置它监听 TCP 端口以实现远程管理。

**第一步：停止 Docker 服务**

```
systemctl stop docker
```

**第二步：修改 Docker 服务配置文件** 移除 `-H unix://` 部分，让 Docker Daemon 可以从配置文件读取主机设置。

```
# 编辑配置文件
vim /usr/lib/systemd/system/docker.service

# 找到 [Service] 下的 ExecStart 行
# 修改前: ExecStart=/usr/bin/dockerd -H unix://
# 修改后: ExecStart=/usr/bin/dockerd
```

**第三步：重新加载 systemd 配置**

```
systemctl daemon-reload
```

**第四步：配置 daemon.json** 创建或修改 `/etc/docker/daemon.json` 文件，添加 TCP 监听地址。

```
# 编辑或创建 daemon.json
vim /etc/docker/daemon.json

# 添加以下内容，允许任何 IP 通过 2375 端口访问
{
  "hosts": ["tcp://0.0.0.0:2375", "unix:///var/run/docker.sock"]
}
```

**第五步：重启 Docker 服务**

```
systemctl restart docker
```



## 5. 容器镜像的传输



**第一步：打包镜像** 将本地镜像保存为一个 `.tar` 归档文件。

```
# -o: 指定输出文件名
docker save -o centos.tar centos:latest
```

**第二步：传输文件** 使用 `scp` 或其他文件传输工具将归档文件发送到另一台主机。

```
scp centos.tar root@192.168.145.251:/root
```

**第三步：加载镜像** 在目标主机上，从归档文件加载镜像。

```
# -i: 指定输入文件
docker load -i centos.tar
```

**第四步：运行容器** 镜像加载成功后，即可用它来创建和运行容器。

```
docker run -it --name=c1 centos:latest /bin/bash
```

## 6. 利用 Docker 部署应用（以 MySQL 为例）



使用 Docker 部署应用非常便捷，无需关心复杂的环境配置。

```
docker run -d \
    --name mysql \
    -p 3306:3306 \
    -e TZ=Asia/Shanghai \
    -e MYSQL_ROOT_PASSWORD=123 \
    mysql:8.0
```

- `-d`: 后台运行容器。
- `--name`: 指定容器名称。
- `-p`: 将宿主机的 3306 端口映射到容器的 3306 端口。
- `-e`: 设置环境变量，这里用于设置时区和 MySQL 的 root 密码。
- `mysql:8.0`: 指定使用的镜像和版本。



## 7. Docker 常用命令



| **命令**         | **说明**                            |
| ---------------- | ----------------------------------- |
| `docker pull`    | 拉取镜像                            |
| `docker push`    | 推送镜像到远程仓库                  |
| `docker images`  | 查看本地所有镜像                    |
| `docker rmi`     | 删除本地镜像                        |
| `docker run`     | 创建并运行一个新容器                |
| `docker ps`      | 查看正在运行的容器（-a 查看所有）   |
| `docker stop`    | 停止一个或多个运行中的容器          |
| `docker start`   | 启动一个或多个已停止的容器          |
| `docker restart` | 重启容器                            |
| `docker rm`      | 删除一个或多个容器                  |
| `docker logs`    | 查看容器的日志                      |
| `docker exec`    | 在运行的容器中执行命令              |
| `docker inspect` | 查看容器或镜像的详细信息            |
| `docker save`    | 将一个或多个镜像保存为 tar 归档文件 |
| `docker load`    | 从 tar 归档文件或标准输入加载镜像   |



## 8. 数据卷 (Volume)



容器是无状态且隔离的。为了实现数据的持久化和方便地管理配置文件，我们需要使用数据卷。



#### 什么是数据卷？



**数据卷 (volume)** 是一个可供一个或多个容器使用的特殊目录，它绕过 UFS，可以将宿主机上的目录或文件直接映射到容器内部。



#### 挂载本地目录



我们通常将宿主机上的特定目录挂载到容器中，这比使用 Docker 管理的数据卷更直观、易于管理。

**示例：部署 MySQL 并挂载本地目录**

1. **删除旧容器**

   ```
   docker rm -f mysql
   ```

2. **创建本地目录**

   ```
   cd ~
   mkdir -p mysql/data mysql/conf mysql/init
   ```

3. **创建并运行新容器，并挂载目录** 使用 `-v` 参数进行挂载，格式为 `-v <宿主机绝对路径>:<容器内路径>`。

   ```
   docker run -d \
     --name mysql \
     -p 3306:3306 \
     -e TZ=Asia/Shanghai \
     -e MYSQL_ROOT_PASSWORD=123 \
     -v $PWD/mysql/data:/var/lib/mysql \
     -v $PWD/mysql/conf:/etc/mysql/conf.d \
     -v $PWD/mysql/init:/docker-entrypoint-initdb.d \
     mysql
   ```



## 9. Docker 镜像制作 (Dockerfile)



Dockerfile 是一个用来构建镜像的文本文件，其中包含了一系列用户可以连续执行的指令。

#### Dockerile 常用指令

| **指令**     | **说明**                             |
| ------------ | ------------------------------------ |
| `FROM`       | 指定构建镜像所依赖的基础镜像         |
| `ENV`        | 设置环境变量                         |
| `COPY`       | 将本地文件或目录复制到镜像中         |
| `RUN`        | 在镜像构建过程中执行   命令          |
| `EXPOSE`     | 声明容器运行时监听的端口（仅作声明） |
| `ENTRYPOINT` | 配置容器启动后执行的命令             |



#### 示例：构建一个 Spring Boot 应用镜像

1. **编写 Dockerfile**

   Dockerfile

   ```
   # 使用一个包含 JRE 的基础镜像
   FROM openjdk:11.0-jre-buster
   
   # 设定时区
   ENV TZ=Asia/Shanghai
   RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
   
   # 将本地的 jar 包复制到镜像的根目录下
   COPY docker-demo.jar /app.jar
   
   # 设置容器启动时执行的命令
   ENTRYPOINT ["java", "-jar", "/app.jar"]
   ```

2. **构建镜像** 在 Dockerfile 和 `docker-demo.jar` 所在的目录执行以下命令：

   ```
   # -t：为镜像指定名称和标签
   # . ：表示 Dockerfile 所在的当前路径
   docker build -t docker-demo:1.0 .
   ```

3. **运行容器**

   ```
   docker run -d --name dd -p 8080:8080 docker-demo:1.0
   ```

## 10. 自定义网络



Docker 允许创建自定义网络，以便在隔离的环境中连接容器。在自定义网络中，容器之间可以通过容器名或别名进行通信。

#### 常用网络命令

| **命令**                    | **说明**             |
| --------------------------- | -------------------- |
| `docker network create`     | 创建一个网络         |
| `docker network ls`         | 查看所有网络         |
| `docker network rm`         | 删除指定网络         |
| `docker network connect`    | 将容器连接到一个网络 |
| `docker network disconnect` | 将容器与一个网络断开 |
| `docker network inspect`    | 查看网络详细信息     |



#### 操作步骤

1. **创建一个自定义网络**

   ```
   docker network create hmall
   ```

2. **将容器加入网络** 可以在容器运行时加入，也可以将已存在的容器加入网络。

    

   ```
   # --alias db：在 hmall 网络中为 mysql 容器设置一个别名 db
   docker network connect hmall mysql --alias db
   docker network connect hmall dd
   ```

3. **验证通信** 进入 `dd` 容器，尝试 `ping` 别名 `db`。

    

   ```
   docker exec -it dd bash
   ping db
   ```

   如果成功，表示 `dd` 容器可以通过别名 `db` 访问到 `mysql` 容器。



## 11. 部署 Java 后端项目

1. **编写 Dockerfile** (参考第 9 节)

2. **构建项目镜像**

   ```
   docker build -t hmall .
   ```

3. **运行容器** 使用 `--network` 参数将容器加入之前创建的 `hmall` 网络，这样它就可以通过容器名 `mysql` 或别名 `db` 访问数据库。

   ```
   docker run -d --name hmall --network hmall -p 8080:8080 hmall
   ```



## 12. 部署 Java 前端项目



前端项目通常是静态文件，可以使用 Nginx 镜像来部署。

1. **准备文件**

   - 将前端项目构建后的静态文件（HTML, CSS, JS等）放入一个目录，例如 `/root/nginx/html`。
   - 准备一份 Nginx 配置文件 `nginx.conf`，并放入 `/root/nginx/` 目录。

2. **运行 Nginx 容器** 通过挂载本地目录的方式，将静态文件和配置文件映射到容器中。

   ```
   docker run -d \
     --name nginx \
     -p 18080:18080 \
     -v /root/nginx/html:/usr/share/nginx/html \
     -v /root/nginx/nginx.conf:/etc/nginx/nginx.conf \
     --network hmall \
     nginx
   ```

   这样，Nginx 容器就会使用你提供的配置和静态文件来运行，并且它也在 `hmall` 网络中，可以与后端服务进行通信。
