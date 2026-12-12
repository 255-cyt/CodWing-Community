# 码翼 CodWing 社区

这里接收 Codex、Claude 桌面版和 Antigravity 的皮肤与扩展投稿。只需一个 GitHub 账号和一个公开作品仓库。

[投稿皮肤](https://github.com/255-cyt/CodWing-Community/issues/new?template=theme.yml) · [投稿扩展](https://github.com/255-cyt/CodWing-Community/issues/new?template=extension.yml) · [查看审核进度](https://github.com/255-cyt/CodWing-Community/issues)

## 作品归属与使用许可

作品及素材的权利归原作者和其他权利人所有。CodWing 维护收录目录和投稿审核。第三方作品按原始许可使用，收录不授予额外转载或商用权利。请保留作者、原作链接和许可声明。

[查看逐项来源、许可与下架方式](ATTRIBUTION.md) · [主题收录目录](market/collection.json) · [审核通过的投稿](market/themes.json)

客户端统一在「CodWing 社区」展示随附配色、适配主题、外部作品引用和通过审核的投稿。外部作品仍从原站读取，第三方主题包和图片不在这里重新发布。

## 分享皮肤

1. 在皮肤编辑器中导出主题配置。在自己的公开 GitHub 仓库根目录上传下表对应的 JSON 文件，每个客户端各一份，文件最大 3 MiB。
2. 打开文件所在的提交，复制完整的 40 位提交编号。填写皮肤投稿表单，附上预览图、授权说明和来源。请先检查主题内嵌的照片和文字，截图请隐藏私人内容。
3. 维护者核对配置、预览效果和授权后，将审核过的版本登记到[皮肤目录](market/themes.json)。后续更新请重新提交新版本。用户安装时会核对文件摘要。

| 客户端 | 文件名 | 内容 |
| --- | --- | --- |
| Codex | `theme.json` | Codex 导出的配色与外观配置，不包含本机壁纸文件 |
| Claude 桌面版 | `claude-theme.json` | 导出的 Claude 主题，host 为 claude |
| Antigravity | `antigravity-theme.json` | 导出的 Antigravity 主题，host 为 antigravity |

## 分享扩展

1. 可在「扩展中心」发布自己的扩展，或准备包含 `codexpp.json` 的公开 GitHub 仓库。确认目标客户端、版本、安装包、使用说明和权限声明齐全。
2. 在仓库的 About 中添加对应的 GitHub topic，Codex 用 `codexpp-extension`，Claude 桌面版用 `codwing-claude-extension`，Antigravity 用 `codwing-antigravity-extension`。
3. 填写扩展投稿表单。维护者审核后按客户端加入[社区名单](market/index.json)。仅发布仓库或添加标签不会自动上架。社区名单按仓库收录，作者之后可以发布新版本。精选另行审核并锁定到具体提交，安装前请检查来源、版本和权限。

## 审核与下架

公开投稿会显示在 Issues 中，只有本仓库有写入权限的维护者可以发布目录。请勿上传令牌、账户数据、未经授权的图片或代码。需要补充资料时在原投稿中回复。申请下架请在原投稿中说明原因和作品地址，或填写对应表单并在标题注明下架。下架不删除用户已安装的本地副本。

初始扩展目录保留来自 [BigPizzaV3/CodexPlusPlusScriptMarket](https://github.com/BigPizzaV3/CodexPlusPlusScriptMarket/tree/05ed683c52b01679c29287d9a2645f0230f8f662) 的作者、历史审核和许可证归属。DreamSkin.cc 和 BigPizzaV3 的主题市场由各自维护者管理。
