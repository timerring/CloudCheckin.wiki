## 在 Project 下找到 `setting` -> `trigger` -> `Add trigger`

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-06-01-13-04-31.png)

## 选择 Custom Webhook

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-06-01-13-06-11.png)

## 填写参数 并且选择触发的 workflow 以及分支即可

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-06-01-13-08-28.png)

## 最后你会得到 webhook url 以及对应的 secrets

![](https://cdn.jsdelivr.net/gh/timerring/scratchpad2023/2024/2025-06-01-13-10-42.png)

## 触发 webhook 的方式

```sh
curl -X POST -H "content-type: application/json" 'https://internal.circleci.com/private/soc/e/<your-URL>?secret=<your-secret>'
```
## Reference

更多内容参考官方文档：[trigger-a-pipeline-from-a-custom-webhook](https://circleci.com/docs/triggers-overview/#trigger-a-pipeline-from-a-custom-webhook)