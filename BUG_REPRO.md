# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

并网合环被拒绝时返回的状态码不对，麻烦帮我修一下。这个直接影响我们上层的重试逻辑。

背景：孤岛并网前要校验同步条件（频率差、电压差、相角差）。
参数不满足容差时应当拒绝合环，这属于「当前条件不允许、稍后可以再试」的业务冲突。
我们的调度上层是按状态码分流的：4xx 表示条件不满足，隔几秒重新采样再试；5xx 视为服务故障，直接告警并把这条并网流程挂起等人工。

复现（服务默认监听 :56574）：
1. 建计划 s3，走到 begin-reconnect，状态 reconnecting
2. POST /plans/s3/complete-reconnect，body 里相角差给 30 度（默认容差是 15 度）
3. 实际返回 500
   body: {"error":"synchronisation check failed for plan s3: synchronisation parameters out of range: phase difference 30.000 deg exceeds 15.000 deg"}

错误文案是对的，参数确实超容差，拒绝合环也是对的，计划状态也正确地停在 reconnecting。
问题只在状态码：这明显是条件不满足，却回了 500，上层当成服务故障，把本来几秒后就能自动合环的流程挂起等人工，值班人员半夜被叫起来好几次。
对比一下：状态机不允许的转换、SOC 不足、告警未复归这些拒绝都是 409，只有同步条件这一类是 500。

期望：同步参数超容差被拒绝时返回 409，错误信息仍然说明是哪个量、超了多少；
计划不存在仍然 404，其他既有错误的状态码不变。

请修复，修复后 go test ./... -count=1 要全绿。

## 含 Bug 版本

- 仓库：11DingKing/go-eb409f-t013-03
- 仓库地址：https://github.com/11DingKing/go-eb409f-t013-03.git
- parent SHA：2e60a35a4d15477cda459a381b89d8666dc64a32

## 复现步骤

```bash
git clone -- https://github.com/11DingKing/go-eb409f-t013-03.git bug-repro
cd bug-repro
git checkout --detach 2e60a35a4d15477cda459a381b89d8666dc64a32
go test ./internal/app/ -run "^TestServiceCompleteReconnectBadSync$|^TestServiceLifecycle$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/app/ -run "^TestServiceCompleteReconnectBadSync$|^TestServiceLifecycle$" -count=1 -v
=== RUN   TestServiceLifecycle
--- PASS: TestServiceLifecycle (0.00s)
=== RUN   TestServiceCompleteReconnectBadSync
    service_test.go:178: err = synchronisation check failed for plan p1: synchronisation parameters out of range: phase difference 30.000 deg exceeds 15.000 deg, want ErrSyncOutOfRange
--- FAIL: TestServiceCompleteReconnectBadSync (0.00s)
FAIL
FAIL	ejina-microgrid/internal/app	0.026s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/app/ -run "^TestServiceCompleteReconnectBadSync$|^TestServiceLifecycle$" -count=1 -v
=== RUN   TestServiceLifecycle
--- PASS: TestServiceLifecycle (0.00s)
=== RUN   TestServiceCompleteReconnectBadSync
    service_test.go:178: err = synchronisation check failed for plan p1: synchronisation parameters out of range: phase difference 30.000 deg exceeds 15.000 deg, want ErrSyncOutOfRange
--- FAIL: TestServiceCompleteReconnectBadSync (0.00s)
FAIL
FAIL	ejina-microgrid/internal/app	0.001s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向复现命令在修复前失败、修复后通过（exit 0）。
同步参数超容差时 POST /plans/{id}/complete-reconnect 返回 409，且错误信息仍指出超限的具体量与数值。
计划不存在仍返回 404；状态机非法转换、SOC 不足、告警未复归等既有错误的状态码不变。
被拒绝后计划状态仍保持 reconnecting，重新采样合格后可正常合环。
go test ./... -count=1 -timeout=300s 与 go test -race ./... -count=1 -timeout=600s 全绿。
go build ./...、go vet ./... 通过，gofmt -l . 无输出。
只修改生产代码；不得新增、删除、改写或跳过任何 *_test.go 中的测试与断言。
linux/amd64 与 linux/arm64 两个架构上结果一致。
