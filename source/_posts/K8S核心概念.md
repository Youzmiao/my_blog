---
title: K8S集群部署  # 文章标题
date: 2025-08-21 10:00:00  # 文章发布日期
tags:
  - K8S
categories: 总结
---
本文档是一份关于 Kubernetes (K8s) 集群部署的入门指南。内容分为两大部分：首先，简明扼要地介绍了集群、Pod 和服务等 K8s 核心概念；其次，提供了详细的主机初始化操作步骤。这包括关闭防火墙和 SELinux、配置内核参数，以及安装和配置 Docker 容器运行时。本指南旨在帮助用户为所有节点打好环境基础，确保系统满足 kubeadm 部署要求，从而顺利完成后续的集群搭建工作。




# 1. K8s 核心概念





## 1.1. 集群 (Cluster)



集群由多个节点（物理机或虚拟机）组成，每个节点都包含一定数量的 CPU 和内存（RAM）资源。



## 1.2. 容器 (Container)



Kubernetes 本身是一个容器编排平台。从宿主机操作系统来看，容器就是一个独立的进程；而从容器内部来看，它就像一个拥有自己网络、CPU、文件系统等资源的迷你操作系统。



## 1.3. Pod



Kubernetes 不直接调度容器，而是将容器封装成 Pod。Pod 是 Kubernetes 中最小的调度、部署和管理单位。每个 Pod 中可以运行一个或多个容器，这些容器共享 Pod 的文件系统、IP 地址和网络等资源。每个 Pod 都有一个唯一的 IP 地址。



## 1.4. 服务 (Service)



Pod 的生命周期是不稳定的，可能会因为故障、重启而销毁重建，导致其 IP 地址发生变化，这给应用访问带来了困难。Service 就是为了解决这个问题而生的，它为一组功能相同的 Pod 提供了一个统一的、稳定的访问入口。Service 屏蔽了后端的 IP 地址变化和负载均衡，客户端只需要通过服务名（或 Service 的固定 IP）即可访问目标应用。



## 1.5. DaemonSet



在微服务架构中，我们常常需要在集群的每个（或部分）节点上都运行一个守护进程（Daemon），例如用于监控、日志收集等。DaemonSet 能够确保在每个符合条件的节点上有且仅有一个指定的 Pod 实例在运行。



# 2. 学习目标



- 了解 Kubernetes 集群的常见部署工具。
- 掌握使用 `kubeadm` 工具部署 Kubernetes 集群的方法。
- 掌握验证 Kubernetes 集群可用性的方法。



# 3. 主机环境初始化（所有节点）



在部署 Kubernetes 集群之前，需要对所有主机（Master 和 Worker 节点）进行安全和环境配置。



## 3.1. 配置主机名和静态 IP



**注意**：IP 地址段需要根据您自己网络的实际情况进行配置。

```shell
# 示例：配置静态 IP
# 路径为 /etc/sysconfig/network-scripts/ifcfg-ens33 (ens33是网卡名，请根据实际情况修改)
# [root@k8s-node1 ~]# vim /etc/sysconfig/network-scripts/ifcfg-ens33

DEVICE=ens33
TYPE=Ethernet
ONBOOT=yes
BOOTPROTO=static
IPADDR=192.168.216.101 # <--- 修改为你的 IP
NETMASK=255.255.255.0
GATEWAY=192.168.216.2   # <--- 修改为你的网关
DNS1=119.29.29.29       # <--- 修改为你的 DNS
```



## 3.2. 关闭防火墙 (firewalld)



为了避免干扰 Kubernetes 各组件间的网络通信，需要关闭防火墙。

```shell
# 停止 firewalld 服务
[root@k8s-node1 ~]# systemctl stop firewalld

# 禁用 firewalld 服务开机自启
[root@k8s-node1 ~]# systemctl disable firewalld

# 确认防火墙状态
[root@k8s-node1 ~]# firewall-cmd --state
not running
```



## 3.3. 关闭 SELinux



SELinux 会影响容器的文件系统权限，需要将其关闭。

```shell
# 临时禁用
# [root@k8s-node1 ~]# setenforce 0

# 永久禁用：修改配置文件，将 SELINUX=enforcing 改为 SELINUX=disabled
[root@k8s-node1 ~]# sed -i 's/SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config

# 注意：修改配置文件后必须重启系统才能生效！
# [root@k8s-node1 ~]# reboot
```



## 3.4. 关闭 Swap 分区



Swap（交换分区）会影响 Kubernetes 的性能和稳定性，kubelet 要求必须关闭它。

```shell
# 临时关闭
# [root@k8s-node1 ~]# swapoff -a

# 永久关闭：注释掉 /etc/fstab 文件中 swap 相关的行
[root@k8s-node1 ~]# sed -i '/swap/s/^\(.*\)$/#\1/g' /etc/fstab

# 可以使用 free -m 命令确认 swap 是否已关闭
[root@k8s-node1 ~]# free -m
              total        used        free      shared  buff/cache   available
Mem:           1839         346        1286           8         206        1320
Swap:             0           0           0
```



## 3.5. 配置内核参数（网桥过滤与 IP 转发）



这些内核参数是确保容器网络正常工作所必需的。

```shell
# 创建 k8s.conf 文件并写入内核参数
[root@k8s-node1 ~]# cat > /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
vm.swappiness = 0
EOF

# 加载 br_netfilter 内核模块
[root@k8s-node1 ~]# modprobe br_netfilter

# 查看模块是否加载成功
[root@k8s-node1 ~]# lsmod | grep br_netfilter
br_netfilter           22256  0
bridge                151336  1 br_netfilter

# 应用新的内核参数配置
[root@k8s-node1 ~]# sysctl -p /etc/sysctl.d/k8s.conf
```



## 3.6. 开启 IPVS



IPVS (IP Virtual Server) 提供了比默认 `iptables` 更高性能的服务代理和负载均衡能力。

**1. 安装 ipset 和 ipvsadm**



```shell
[root@k8s-node1 ~]# yum -y install ipset ipvsadm
```

**2. 配置需要加载的内核模块**

```shell
[root@k8s-node1 ~]# cat > /etc/sysconfig/modules/ipvs.modules <<EOF
#!/bin/bash
modprobe -- ip_vs
modprobe -- ip_vs_rr
modprobe -- ip_vs_wrr
modprobe -- ip_vs_sh
modprobe -- nf_conntrack
EOF
```

**3. 授权、运行并检查**

```shell
# 授予脚本执行权限
[root@k8s-node1 ~]# chmod 755 /etc/sysconfig/modules/ipvs.modules

# 执行脚本加载模块
[root@k8s-node1 ~]# bash /etc/sysconfig/modules/ipvs.modules

# 检查模块是否已成功加载
[root@k8s-node1 ~]# lsmod | grep -e ip_vs -e nf_conntrack
ip_vs_sh               12588  0
ip_vs_wrr              12686  0
ip_vs_rr               12600  0
ip_vs                 145497  6 ip_vs_rr,ip_vs_wrr,ip_vs_sh
nf_conntrack          139264  1 ip_vs
libcrc32c              12644  2 nf_conntrack,xfs
```



# 4. 安装 Docker-CE (所有节点)



Kubernetes 需要一个容器运行时来管理容器，这里我们选择安装 Docker。



## 4.1. 卸载旧版本



如果系统上存在旧的 Docker 版本，先将其卸载。

```shell
[root@k8s-node1 ~]# yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
```



## 4.2. 安装必要的工具并设置 yum 源



```shell
# 安装 yum-utils
[root@k8s-node1 ~]# yum install -y yum-utils

# 添加 Docker 的 yum 软件源（这里使用阿里云镜像源加速）
[root@k8s-node1 ~]# yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
```



## 4.3. 安装并启动 Docker-CE



```shell
# 安装 Docker-CE (社区版)
[root@k8s-node1 ~]# yum install -y docker-ce docker-ce-cli containerd.io

# 启动 Docker 服务
[root@k8s-node1 ~]# systemctl start docker

# 设置 Docker 开机自启
[root@k8s-node1 ~]# systemctl enable docker
```



## 4.4. 配置 Docker 的 Cgroup Driver



为了与 kubelet 保持一致，推荐将 Docker 的 Cgroup 驱动修改为 `systemd`。

```shell
# 创建或修改 Docker 的配置文件
[root@k8s-node1 ~]# mkdir -p /etc/docker
[root@k8s-node1 ~]# tee /etc/docker/daemon.json <<-'EOF'
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
EOF

# 重启 Docker 服务使配置生效
[root@k8s-node1 ~]# systemctl daemon-reload
[root@k8s-node1 ~]# systemctl restart docker
```
