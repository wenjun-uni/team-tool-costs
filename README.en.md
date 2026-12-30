# Team tool trial · Time and cost calculator

![Team Tool Costs](showcase/cover.svg)

[简体中文](README.md) · [Architecture & roadmap · 中文](DEVELOPMENT.md) · [Checks](https://github.com/wenjun-uni/team-tool-costs/actions/workflows/checks.yml) · **[Try it online](https://wenjun-uni-projects.wenjunzeng.chatgpt.site/demo/team-tool-costs/)** · [Releases](https://github.com/wenjun-uni/team-tool-costs/releases)

Estimate the value of time saved during a tool trial. Pair a repeatable task with a quality threshold, rehearse the discussion and plan a week of evaluation.

![Team Tool Costs · Sample session](showcase/preview.png)

## Run the example

Open `index.html` in a browser. No server or packages are needed. Choose a scenario and delivery criteria. In section 4, enter the time before and after the trial.

The defaults assume three people each repeating a task 20 times a month, saving ten minutes per run. Ten hours at CNY 120 per hour are worth CNY 1,200. Subtract CNY 80 per person and a CNY 160 one-time fee to get CNY 800 for the first month.

Set both durations equal. The result should drop to negative CNY 400. Change the quality result to **未达到约定标准** and review the recommendation.

## Limits

The calculation measures estimated time value. Record actual expenses and quality outcomes separately. The dialogue uses fictional examples and only allows copying after permission is confirmed. It sends no messages. Refreshing resets the inputs.

## Related projects

[Service Catalog](https://github.com/wenjun-uni/service-catalog-demo) · [Business Scenario Lab](https://github.com/wenjun-uni/business-scenario-lab) · [All projects](https://github.com/wenjun-uni/wenjun-uni)

## License

[MIT](LICENSE) applies to the original code contributed here. Upstream code, third-party data, assets and trademarks retain their own terms.
