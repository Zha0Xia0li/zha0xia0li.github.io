---
title: "家用 AI 服务器盘点：一台 Ubuntu，30 来个服务"
date: '2026-12-20 00:00:00'
slug: jia-yong-ai-fu-wu-qi-pan-dian
categories:
- 科技
tags:
- 服务器
- Linux
- Docker
- Ollama
- 大模型
- RAG
---

先说结论：这台机器现在跑着 30 来个服务，一半以上跟 AI 有关。装它的时候只想跑个本地大模型，装着装着就成了家庭数据中心。今天盘点一下，顺便给自己留个档。

# 硬件

- CPU：AMD Ryzen AI Max+ PRO 495（Strix Halo），16 核 32 线程
- GPU：核显 Radeon 8065S，gfx1151
- 内存：64GB LPDDR5，CPU/GPU 统一内存
- 硬盘：1TB NVMe，用了两成
- 系统：Ubuntu 26.04.1 LTS，内核 7.0

选 AMD 这套平台就是冲着统一内存来的。64G 共享显存，qwen4:35b 这种 MoE 模型能整个塞进去，256k 上下文，100% GPU 跑，不用像 N 卡那样抠显存。

坑也有：gfx1151 太新，PyTorch 的 ROCm 版不支持，Ollama 走 Vulkan 后端。能跑，就是别指望极致性能。

# 软件底座

- 容器：Docker 29.1.3 + Compose
- 语言：Python 3.14（每个服务一个 venv）、Node 26
- 推理：Ollama，11434 端口，Vulkan 后端

模型清单：qwen4:35b-a3b（主力）、qwen3.8-27b、gemma4:e2b、nomic-embed-text（embedding）、qwen2.5-1.5b（备用小模型）。

# 现成的应用（Docker）

13 个容器，除了模型推理，基本都是 RAG 相关：

| 服务 | 端口 | 干什么 |
|---|---|---|
| Open WebUI | 8080 | 聊天界面 |
| WeKnora | 8090/8091 | 腾讯开源的 RAG 框架 |
| RAGflow | 80/443 | 另一套 RAG |

RAGflow 一套就拖了 7 个容器：MySQL 8、Infinity 向量库、Elasticsearch 8.11、kvrocks、MinIO、NATS。用不用得上是另一回事，先跑起来再说。

# 自己写的小服务（14 个）

这部分是重点。全是 Python 写的，Flask、Streamlit、甚至纯 stdlib。一个服务一个 systemd user unit，enable + linger，开机自启，崩了自动拉。

知识库类：

- kb :8502 — Streamlit + ChromaDB，个人文档问答
- pmchat :8540 — SQLite + 向量 BLOB，BM25 + 向量 + RRF 融合 + 重排，PM 问答
- wiki :8520 — LLM Wiki 阅读器

工具类：

- lending :8510 — Flask + SQLite，物料借用登记
- photowall :8550 — stdlib + PIL，家庭照片墙
- nav :8600 — 导航页，所有服务的入口
- monitor :8560 — 系统监控
- digest :8650 — 24 小时科技热点，每天定时发邮件

玩票类：

- vent :8530 野史藏、wish :8531 星源池 — 两个留言墙
- jiangshan-map :8630 — 中国历史地图时间轴，从战国到现代
- mario :8646、papertrails :8620、onemorething :8640 — 想到什么写什么

重排单独一套：bge-reranker-v2-m3，Infinity :8511 + TEI :8512，给 pmchat 用。检索质量能不能上一个台阶，全看这个重排模型了。

# 部署与外网

- 自写服务：systemd user unit + linger；Docker：unless-stopped
- 备份：每天 03:30 一个 timer，backup_all.py，SSD 上留 7 份
- 内网：Tailscale，随时 ssh 上来
- 外网：Cloudflare Tunnel，VPS 上跑 cloudflared，本机 ssh -R 反向映射端口出去，域名 dtsdrd.cn

没有公网 IP，没有端口映射，家里这点事全靠隧道。

# 最后

博客写了 20 年，PJBlog、WordPress、Typecho 都搬过家，现在是 GitHub Pages + Chirpy。服务器也是同一个道理：写下来，备份好，别让它烂掉。

前阵子我说，感觉是它在玩我，不是我玩它。算了，躺平吧。反正它稳定运行着，我在旁边手冲咖啡，减重，写点没用的东西。