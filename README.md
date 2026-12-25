# hollson.github.io

个人 Hugo 博客的静态发布仓库，内容来自 [mafool-blog](https://github.com/hollson/mafool-blog)。

**站点地址**：<https://hollson.github.io>

## 说明

- 本仓库只存放构建产物，由 GitHub Actions 自动发布，无需手动修改。
- 文章、配置与主题请到源码仓库 [mafool-blog](https://github.com/hollson/mafool-blog)。
- 主题：[hugo-theme-dooz](https://github.com/hollson/hugo-theme-dooz)。

## 发布流程

```mermaid
flowchart LR
  A["mafool-blog<br/>push master"] --> B["GitHub Actions<br/>安装 Hugo · 构建"]
  B --> C["hollson.github.io<br/>master 分支"]
  C --> D["GitHub Pages<br/>hollson.github.io"]

  classDef source fill:#EEF2FF,stroke:#6366F1,stroke-width:2px,color:#312E81
  classDef build fill:#ECFDF5,stroke:#10B981,stroke-width:2px,color:#064E3B
  classDef deploy fill:#FFF7ED,stroke:#F59E0B,stroke-width:2px,color:#78350F
  classDef site fill:#FDF2F8,stroke:#EC4899,stroke-width:2px,color:#831843

  class A source
  class B build
  class C deploy
  class D site
```
