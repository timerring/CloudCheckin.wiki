## CircleCI 注册流程

### 创建 Organization

Organization 随便起名就好，示例为 `CloudCheckin`。注意，无法起重复的名字。

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-05-29-14-36-34.png)

### 创建 Project

接着选择 Create a project

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-05-29-14-41-57.png)

选择 `Build, test, and deploy your software application`

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-05-29-14-43-09.png)

命名随意，示例是 `CloudCheckin`

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-05-29-15-10-15.png)

Pipeline 命名随意，示例为 `dailycheckin`:

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-05-29-15-45-34.png)

然后直接 `connect Github` 即可

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-05-29-15-48-07.png)

按照指导安装即可，注意最好 access 只选择访问 CloudCheckin 仓库（实际场景中，这里应该是 `你的 github 用户名/CloudCheckin`）：

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-05-29-16-10-24.png)

然后会自动识别到该仓库 Repo 下的配置：

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-05-30-12-43-25.png)

这里选择添加新的 trigger。

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-06-01-17-23-39.png)

**接着 trigger 的名称自定义即可，branch 分支填写 main。然后你就会获得生成的 Webhook 的url，将 secret 替换 <SECRET> 部分形成完整的 url，作为变量 `CIRCLECI_WEBHOOK_URL` 填写在 Github Actions 的 secrets 中**。

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-06-01-17-17-16.png)


到此结束所有配置：

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-06-01-17-27-40.png)

（如果觉得多余，可以创建完成以后，在 setting 中删除多余的 trigger，仅保留 webhook 的方式）

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-06-01-17-28-14.png)