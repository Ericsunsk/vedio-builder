# Adaptation Guide

后续给不同公司适配时，只改“公司层”，不要破坏“部门层”。

## 公司层

建议每个公司单独建立项目或配置目录，例如：

```text
projects/company-a/
projects/company-b/
```

每家公司优先替换：

1. 品牌调性
2. 常用表达与禁用表达
3. 审美风格
4. 客户群体
5. 商品卖点偏好
6. 平台重点

## 部门层

以下内容尽量保持通用：

1. Intake -> Script -> Visual -> Master -> Adaptation -> Revision 的链路
2. 母版优先
3. 版本号管理
4. 回改单制度

## 推荐适配方式

为每家公司建立单独目录，并复制这些模板：

- `templates/client-brief.md`
- `rules/brand-rules.md`
- `rules/platform-rules-*.md`
- `templates/delivery-package-template.md`

这样你只改客户和品牌信息，不改部门主骨架。
