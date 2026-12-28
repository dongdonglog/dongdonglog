<p align="center">
  <img src="./profile/cluster.svg" width="100%" alt="Donglog · Platform Engineer · AI Infra × Kubernetes" />
</p>

<p align="center">
  <strong><a href="mailto:donglog69@163.com">donglog69@163.com</a></strong>
  &nbsp;·&nbsp;
  <a href="https://github.com/dongdonglog?tab=repositories">Projects</a>
</p>

Hi, I’m **Donglog**, a platform engineer focused on **AI infrastructure**. I automate Kubernetes deployments. Right now, I’m exploring the path from `kubectl apply` to the first training step.

我是 **Donglog**，平时做 Kubernetes 集群部署和监控。最近在研究 GPU 调度和分布式训练排障，喜欢把 Pod 事件、GPU 指标和训练日志放在一起看。

## GPU training on Kubernetes

> **Eight GPUs are free. Why is a four-GPU Pod still `Pending`?**
>
> If each of four nodes has two GPUs free, no single node can host the Pod. [GPU fragmentation →](https://github.com/dongdonglog/gpu-devops/blob/main/docs/chapters/ch10.md)

[**gpu-devops**](https://github.com/dongdonglog/gpu-devops) · GPU 训练集群运维手册 · 14 chapters in Chinese, generated with AI

- [**GPU discovery**](https://github.com/dongdonglog/gpu-devops/blob/main/docs/chapters/ch06.md) · Trace a GPU from the NVIDIA device plugin to a running Pod.
- [**NCCL timeouts**](https://github.com/dongdonglog/gpu-devops/blob/main/docs/chapters/ch08.md) · Run a two-node PyTorch `AllReduce` test and compare logs across ranks.
- [**Observability**](https://github.com/dongdonglog/gpu-devops/blob/main/docs/chapters/ch12.md) · Correlate DCGM metrics with Kubernetes events and training logs.

## Selected projects

- [**Ubuntu K3s installer**](https://github.com/dongdonglog/Ubuntu-k3s-install) · Deploy single-node or high-availability K3s clusters with Ansible.
- [**MongoDB exporter**](https://github.com/dongdonglog/Exporter) · Monitor slow queries, connections, and disk usage in MongoDB.
- [**DevOps Interview Agent**](https://github.com/dongdonglog/DevOps-Engineer-Interview-Agent) · Practice Kubernetes and GPU troubleshooting with an AI interviewer.

<details>
  <summary>Contribution snake · 查看贡献动画</summary>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dongdonglog/dongdonglog/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/dongdonglog/dongdonglog/output/github-snake.svg" width="100%" alt="A snake follows my GitHub contribution graph" />
  </picture>
</details>
