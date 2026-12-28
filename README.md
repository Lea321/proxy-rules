# proxy-rules

代理规则 / 复写 / 插件合集，适配 **Quantumult X** 与 **Loon**。

## 目录结构

```
Quantumult-X/
├── Rules/      # 分流规则（filter_local / 远程规则）
├── Rewrite/    # 复写规则（.snippet，可直接作为 rewrite_remote 链接导入）
├── Scripts/    # 复写用到的 JS 脚本
└── IMG/        # 用到的图片资源

Loon/
├── Rules/      # 分流规则
└── Plugin/     # 插件（.plugin）
```

## 说明

- 规则均为个人自用整理，按服务分类存放。
- 订阅方式：使用对应文件的 Raw 链接，例如
  `https://raw.githubusercontent.com/Lea321/proxy-rules/main/Quantumult-X/Rules/xxx.list`
- Quantumult X 复写可直接用 Raw 链接导入 `[rewrite_remote]`，例如
  `https://raw.githubusercontent.com/Lea321/proxy-rules/main/Quantumult-X/Rewrite/unicom.snippet`
- 复写里引用的脚本与图片均已指向本仓库 Raw 链接，无需在本地放置任何文件。
- 新增内容请放进对应平台的对应目录，并注明来源。
