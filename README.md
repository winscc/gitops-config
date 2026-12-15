# gitops-config

ArgoCD GitOps 配置仓库，作为 Kubernetes 集群期望状态的唯一真相源。

## 工作原理

1. 业务仓库 CI 构建镜像并推送至 GHCR。
2. CI 自动更新本仓库 `apps/demo/deployment.yaml` 中的镜像 tag。
3. ArgoCD 持续对比 Git 期望状态与集群实际状态，自动同步、自愈并清理。

> CI 不直接访问集群，集群凭证始终保留在集群内部。

## 目录结构

```text
.
├── argocd/
│   └── demo-application.yaml   # ArgoCD Application 清单（不要放进被同步的业务目录）
└── apps/
    └── demo/
        └── deployment.yaml     # Deployment + Service
