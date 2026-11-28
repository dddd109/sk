# Anchor Repository

本仓库**只**保存研究实验的冻结索引与锚定元数据，作为外部时间锚定载体。

## 为什么单独一个仓库

| 理由 | 说明 |
|---|---|
| 最小暴露面 | 不含原始实验数据、不含项目代码，只有哈希与时间戳 |
| 可公开 | 便于后续用 GitHub `verified_at` 作为第三方时间证明 |
| 写入范围小 | 只有冻结索引与 anchor 文件，减少误改风险 |
| 与主项目解耦 | 主项目今后可独立演进，锚定历史不受影响 |

## 允许提交的内容

```
freeze-index/EXP-*.jsonl      冻结索引（哈希链）
anchors/EXP-*.anchor.json     锚定元数据
README.md                     本文件
```

## 禁止提交的内容

- 原始实验数据（`RUN-*.json`、`*_raw` 数组）
- 实验代码
- 任何含 `results` 字段的文件
- 密钥、令牌、个人路径之外的隐私信息

## 签名要求

提交必须使用 **SSH 签名**（`gpg.format=ssh`）。普通未签名 commit
不能作为外部锚定，因为签名记录才是 GitHub 生成 `verified_at` 的依据。

验证方式：

```bash
git log --show-signature
```

## 可信边界

`[Crit]` 即使完成 SSH 签名并推送，本仓库提供的仍是**服务方记录**，不是 RFC 3161 TSA：

| 能证明 | 不能证明 |
|---|---|
| 某个提交在 GitHub 记录的时间点已存在 | 该内容在此之前从未存在过 |
| 内容自推送后未被改写（有分支保护时） | 实验真实执行的时间 |
| 提交由持有该密钥的人签发 | 持钥人是否在真实时间点完成操作 |

`remote_verified_at` 必须来自 GitHub 的 `verification.verified_at`，
**不得**用本地 `committer date` 代替 —— Git 允许 `GIT_COMMITTER_DATE` 任意指定。

## 锚定流程（人工核验版）

由于当前环境无 `gh` CLI 与 API token，流程分为自动段与人工段：

### 自动段（本机可完成）

```bash
python tools/anchor_exp.py --index <idx> --exp-id EXP-XXX --repo <本仓库> \
    --remote origin --branch main
```

生成 `anchors/EXP-XXX.anchor.json`，其中：

- `git_commit_sha`：已签名的本地提交
- `freeze_index_sha256`：索引文件摘要
- `remote_verified_at`：此时为 `UNAVAILABLE`

### 人工段（需要网页或 token）

1. 推送：`git push origin main`
2. 打开 `https://github.com/<owner>/<repo>/commit/<sha>`，确认出现 **Verified** 标记
3. 记录页面显示的时间，或通过 API 取 `verification.verified_at`
4. 回填 anchor 文件：

```json
"remote_verified_at": "2026-11-28T12:34:56Z",
"remote_verified_at_source": "github_verification_verified_at_manual",
"remote_verified_by": "<你的账号>",
"remote_evidence": "https://github.com/<owner>/<repo>/commit/<sha>"
```

5. 再次提交（同样签名）并推送

`[Crit]` 第 4 步之前，该锚定**不成立**。`run_exp.py --require-anchor`
会因此拒绝启动下一次正式 RUN —— 这是有意设计。

## 校验

```bash
python tools/anchor_exp.py --verify anchors/EXP-XXX.anchor.json \
    --index freeze-index/exp-freeze-index.jsonl
```

校验项：

| 检查 | 失败含义 |
|---|---|
| `exp_sha256` 与冻结事件一致 | 锚定对象不是这个 EXP |
| `freeze_index_sha256` 与实际索引一致 | 索引在锚定后被改动 |
| `freeze_event_id` 存在于索引 | 锚定引用了不存在的事件 |
| `remote_verified_at != UNAVAILABLE` | 尚无服务方时间证明 |
