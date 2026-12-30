# 团队工具评测与成本测算

![Team Tool Costs](showcase/cover.svg)

[English](README.en.md) · [架构、开发与路线图](DEVELOPMENT.md) · [自动测试](https://github.com/wenjun-uni/team-tool-costs/actions/workflows/checks.yml) · **[在线演示](https://wenjun-uni-projects.wenjunzeng.chatgpt.site/demo/team-tool-costs/)** · [发布版本](https://github.com/wenjun-uni/team-tool-costs/releases)

用一组可复测的任务，判断团队试用新工具后能节约多少时间。页面提供需求选择、沟通演练、质量检查、成本计算和一周试用计划。

![Team Tool Costs · 示例画面](showcase/preview.png)

## 如何使用

下载源码，直接使用浏览器打开 `index.html`。无需安装依赖或配置服务端。选择场景和交付条件后，在第 4 节填写试用前后的用时。只有明确选择已取得沟通许可时，才可复制演练示例。页面不发送消息。

## 复算示例

默认假设有 3 人，每人每月重复 20 次，每次节省 10 分钟，每小时内部成本为 120 元。每月节约 10 小时，对应工时价值 1,200 元。减去每人 80 元新增成本和 160 元一次性费用，当月净工时价值为 800 元。

把两次用时调成相同，结果应变为负 400 元。切换到“未达到约定标准”还会改变建议。工时价值只反映输入假设，实际现金支出和质量收益需另行记录。

公开版采用虚构金额与通用演练对话，未保留品牌、联系人、业务报价或站外链接。刷新页面会重置输入。

## 相关项目

[Service Catalog](https://github.com/wenjun-uni/service-catalog-demo) · [Business Scenario Lab](https://github.com/wenjun-uni/business-scenario-lab) · [作品目录](https://github.com/wenjun-uni/wenjun-uni)

## 许可范围

本项目的原创代码采用 [MIT 许可](LICENSE)。上游代码、第三方数据、素材和商标分别遵循原有条款。
