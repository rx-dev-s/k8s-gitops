test(qa): v3-probe 增加 UI /api 同源判据（200 + X-Trace-ID + body 一致）

## 实现内容

core 直连 `/api/health` 回 200 **不能**证明浏览器走的那条路通：浏览器只走 Ingress → `tellurion-ui-svc:80` → nginx:8080 → `/api` 反代到 core。2026-12-11 就是这条链断着（nginx resolver 不套 search 后缀，裸服务名 NXDOMAIN ⇒ `/api` 全 502）而三个 pod 探针全绿 —— blackbox 的 `http_2xx` 与既有三条 check 都看不见这个形态。

`platform/v3-probe-cronjob.yaml` 的 `probe.sh` 新增 `check_ui_api`：

- 请求 `http://tellurion-ui-svc.qa.svc.cluster.local/api/health`，断言 **200**；
- 断言响应头有 **`X-Trace-ID`**（nginx 透传上游头；缺失说明反代的不是接线版 core，或头被吃掉）；
- 取直连 core（`analysis-service-svc.qa.svc.cluster.local:8085/api/health`）的 body 做对照，断言与 UI 侧**一致**；
- 对照本身取不到时明确报「对照取样失败」，不把「对照没取到」当成通过；断言按根因优先级逐条报（先 200，再对照，再 trace，最后 body），避免「502 却说 body 不一致」误导排查。

失败语义与既有三条 check **完全相同**：打一条 `FAIL` 到 stdout、置 `fail=1`、脚本最终非零退出 → Job failed → `kube_job_failed` 被 Alertmanager 抓到。没有「告警级/仅记录」的中间档。

## 部署前提

- `tellurion-ui-svc` 在 `qa`（`apps/tellurion-ui/workload.yaml`：Service:80 → nginx:8080），`NGINX_BACKEND=analysis-service.qa.svc.cluster.local:8085`（FQDN，nginx resolver 不套 search 后缀）；core 的 `/api/health` 免鉴权，`platform/probes.yaml` 已在查同一个 URL。
- 本文件随 `qa-platform` Application 递归同步 `platform/`：**合进 main 即下发**，无需手工 `kubectl apply`。ConfigMap 改了脚本后，下一个 cron 周期（≤10 分钟）取到新脚本；已在跑的 Job 不会热更。
- 探针跑在 `observability`，不占 qa 的 4C/8Gi 配额（脚本 GET 次数 3 → 5）。
- 该 Job 依赖 self-hosted 集群自身的调度；与 GitHub Actions 的 schedule 无关（K8s CronJob，`concurrencyPolicy: Forbid`，不受「仓库 60 天无活动暂停」影响）。

## 未验证项（均未运行，不能算通过）

- **探针 Job 未跑过**：沙箱没有 kubectl，未 apply、未手工触发过一次 Job，判定逻辑在集群里完全未实测。
- 只在本地用 mock HTTP server（把 URL 改到 127.0.0.1）跑过 6 个分支：全绿 / 无 `X-Trace-ID` / body 不同 / UI 502 / core 对照 500 / 仅尾换行不同，结果符合预期 —— 这是**逻辑级冒烟**，不是集群验证。
- 静态检查：YAML 解析通过；从 ConfigMap 抽出 `probe.sh` 后 `sh -n` 与 `shellcheck -s sh`（0 告警）通过。
- nginx 是否原样透传 `X-Trace-ID`、`location /api` 是否保留 `/api` 前缀，均未实测（见下）。

## 高风险点：body 逐字节一致

- 这条判据成立的前提是 **`/api/health` 响应体是确定性的**。若 core 在 body 里回请求级字段（trace id / 时间戳 / host / 进程 uptime），两个请求的 body 天然不同，这条会**恒红**。
- 同样依赖 **nginx 保留 `/api` 前缀**（`proxy_pass <backend>;` 保留，`proxy_pass <backend>/;` 会剥掉）。若实际是剥离前缀，UI 侧会打到 core 的 `/health` 而不是 `/api/health`，同样恒红。
- 首个周期请**人工看一次 Job 日志**再判断：若属于上述两种情况，应改为比对归一化后的字段（或修正 UI 侧请求路径），**不允许把判据放宽成「200 就算过」**——那正好丢掉这条检查的唯一价值。
- 尾换行差异被有意忽略（命令替换会吃掉末尾换行），只比正文。
