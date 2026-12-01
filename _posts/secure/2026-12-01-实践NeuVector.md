---
layout: post
title: "实践NeuVector"
categories: secure
tags: NeuVector
---

**NeuVector 是一个开源的 Kubernetes 和容器安全平台，由 SUSE 维护，主要解决容器从部署到运行期间的安全问题。**

简单来说，如果 EDR 是给服务器安装的安全防护软件，那么 NeuVector 就是专门给 Kubernetes 集群安装的安全防护系统。

它不仅能发现安全威胁，还能通过安全策略主动阻断异常行为。

## **一、NeuVector 的核心功能**

| 功能           | 英文                      | 说明                                          |
| -------------- | ------------------------- | --------------------------------------------- |
| 容器运行时安全 | Runtime Security          | 检测异常进程、文件访问和网络通信              |
| 网络微隔离     | Network Microsegmentation | 控制 Pod 与 Pod、Pod 与外部网络之间的访问关系 |
| 容器防火墙     | Container Firewall        | 检测和阻断不符合策略的网络流量                |
| 漏洞扫描       | Vulnerability Scanning    | 扫描容器镜像及运行环境中的漏洞                |
| 准入控制       | Admission Control         | 阻止不符合安全要求的容器部署                  |
| 行为基线学习   | Behavioral Learning       | 自动学习正常进程及网络通信行为                |
| 合规检查       | Compliance                | 支持 CIS、PCI DSS 相关安全检查                |

其中，**运行时安全、网络微隔离、行为基线学习**是特别值得关注的能力。

## **二、NeuVector 怎么工作的？**

NeuVector 不需要在每个业务容器中安装 Agent，而是通常通过 DaemonSet 在每个 Kubernetes Worker Node 上部署 Enforcer。

![image-20261201164708827](/images/image-20261201164708827.png)

## **三、NeuVector 最有特色的三个工作模式**

**Discover — 学习模式**

自动学习业务容器正常的网络通信和进程行为，生成白名单策略。

**Monitor — 监控模式**

发现违反已配置安全策略的行为，产生告警，但不执行阻断。

**Protect — 防护模式**

对违反安全策略的进程、文件访问和网络连接执行阻断。

这三种模式可以按照不同的业务服务分别配置，网络策略和进程、文件策略也可以采用不同的防护模式。

Neuvector Docs+1



## **四、举个实际的例子**

假设收单网关只需要访问指定的内部微服务。

NeuVector 可以帮助建立以下网络访问策略：

收单web允许访问收单service和redis，禁止访问mysql

同时，还可以对容器内部的进程进行控制。例如，只允许业务所需的 Java 等进程运行，限制非业务所需的 Shell、下载工具和其他程序。

这样，即使业务应用存在漏洞，也能降低攻击者进一步控制系统、横向移动和数据外传的风险。

## **五、NeuVector 到底属于哪一类安全产品？**

严格来说，NeuVector 更接近 CWPP（Cloud Workload Protection Platform，云工作负载保护平台）。

| 安全产品类型            | NeuVector 是否具备相关能力 |
| ----------------------- | -------------------------- |
| EDR 端点检测与响应      | 部分具备，侧重容器和节点   |
| NDR 网络检测与响应      | 部分具备，侧重容器网络     |
| IDS/IPS 入侵检测与防御  | 具备部分能力               |
| WAF Web 应用防火墙      | 具备部分能力               |
| DLP 数据防泄漏          | 支持部分网络内容检测       |
| CWPP 云工作负载保护     | 核心定位                   |
| SIEM 安全信息与事件管理 | 不能替代                   |
| XDR 扩展检测与响应      | 不能完整替代               |

## **六、NeuVector 与其他开源安全产品的比较**

| 功能           | NeuVector | Falco  | Wazuh      | Trivy          |
| -------------- | --------- | ------ | ---------- | -------------- |
| 容器运行时检测 | 强        | 强     | 部分       | —              |
| 异常进程阻断   | 支持      | 需扩展 | 部分       | —              |
| 网络微隔离     | 支持      | —      | —          | —              |
| 网络攻击检测   | 支持      | 部分   | 依赖数据源 | —              |
| 镜像漏洞扫描   | 支持      | —      | —          | 强             |
| K8s 准入控制   | 支持      | —      | —          | 需配合其他组件 |
| 主机安全监控   | 部分      | 支持   | 强         | —              |
| SIEM           | —         | —      | 强         | —              |

## **七、是否值得部署 NeuVector？**

考虑到你们的支付系统主要运行在 Kubernetes 中，并且存在大量微服务间通信及外部渠道访问需求，我建议优先考虑以下五个应用场景：

- 容器内部异常进程检测与阻断。
- 微服务之间的网络访问控制。
- 容器访问外部互联网的安全管控。
- 容器镜像漏洞扫描与部署准入控制。
- 安全事件上报至 SIEM，进行集中分析。

不过，不建议直接在支付生产环境全面开启 Protect 模式。应先学习正常行为，再进行告警验证，最后逐步开启阻断。同时需要测试 AKS 网络插件兼容性、交易延迟、吞吐量及资源开销。NeuVector 在网络阻断模式下会进行在线流量检查，存在额外性能成本。



另外，NeuVector 也不能保证检测到完全发生在 JVM 内部的恶意 Java Agent 行为，仍然需要应用层安全防护作为补充。

项目地址：

- GitHub：[https://github.com/neuvector/neuvector](https://github.com/neuvector/neuvector?utm_source=chatgpt.com)
- 官方文档：NeuVector Documentation

**如果你们希望用一款开源产品同时解决 Kubernetes Runtime Security、网络微隔离和容器安全管理的问题，NeuVector 非常值得进行 PoC 验证。**