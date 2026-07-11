# 失败方法留痕示例（HANDOFF 第 7 项）

第 7 项「已尝试但失败的方法」是 HANDOFF 里 ROI 最高的一节——它直接决定下一个 session 会不会重复踩同一个坑。本文件给出三种典型场景的具体写法范本，可直接复制改写。

## 为什么必须留痕

用户原话（来自本次会话的真实提示词）：

> 7. 已尝试但失败的方法 - 每个方法：做了什么 → 结果如何 → 代码是否已回滚
> 不要重蹈覆辙

下一个 session 的 AI 拿到 HANDOFF 后，如果没有这一节，几乎必然会把前一个 session 已经放弃的死路再走一遍——浪费 token、时间，还可能因为新死的进程/资源把环境搞脏。

---

## 范本 A · 技术方案否决（最常见）

```markdown
## 7. 已尝试但失败的方法

| # | 尝试 | 结果 | 是否回滚 |
|---|------|------|----------|
| 1 | 用 `subprocess.run(['cmd', arg])` 调外部工具 | Windows 上 `cmd.exe` 不存在，FileNotFoundError；改用绝对路径可解但失去跨平台 | 是，已改回纯 Python 实现 |
| 2 | 把 SQLite 换 Postgres（用 Docker 起 PG 16） | docker pull + 启动 + 建表 + 迁移共 4 分钟，deadline 不够；且团队成员没装 docker | 是，回滚到 SQLite |
| 3 | 用 `pandas.read_csv` 读 4GB CSV | 进程 OOM 被 kill（peak RSS 12GB > 机器内存 16GB 留给系统的 8GB） | 是，改用 `csv` stdlib 流式读 + 1000 行一批 |
| 4 | 用 `requests.Session` + 长连接池调 1000 次 API | 连接池满后 `ConnectionPoolError: Pool reached maxsize` | 是，改成每请求新建 Session 或用 `httpx` async |
```

要点：
- 「结果」列写**具体现象**（报错信息 / 数字 / 现象），不要写"不好用"
- 「是否回滚」必须是 `是` 或 `否`，必要时附 commit hash
- 至少 1 条，没失败就写"暂无失败记录"

---

## 范本 B · 调试方向否决（对 debugging 类项目特别重要）

```markdown
| # | 尝试 | 结果 | 是否回滚 |
|---|------|------|----------|
| 1 | 怀疑是 N+1 SQL 查询导致慢，加 eager loading | 性能从 3.2s 降到 2.8s，提升不够；profile 显示主要时间在 JSON 序列化 | 否（保留作为部分优化），主线继续查序列化 |
| 2 | 把 `datetime.utcnow()` 全换成 `datetime.now(UTC)` | 引入 timezone-aware 后所有 DB 查询都报 `TypeError: can't compare offset-naive and offset-aware datetimes` | 是，已 revert（commit abc1234） |
| 3 | 升 SQLAlchemy 1.4 → 2.0 修上面报错 | 整个 ORM 查询语法要重写（`Query` API 没了），scope 爆炸 | 否，pin 在 1.4.x，单独 issue 处理 |
| 4 | 加 Redis 缓存热点数据 | 本地启动要再起一个服务，dev 环境摩擦大；命中率 < 30% | 是，回滚，延后到 v2 |
```

要点：
- 调试类项目的失败方法要带 commit hash 或 PR 链接，方便反查
- 区分「部分有效保留」和「完全无效回滚」，不要二选一强制选一个
- 「主线继续查 XXX」这种记录对下一个 session 价值巨大——直接告诉你下一步方向

---

## 范本 C · 用户决策否决（产品/需求层面）

```markdown
| # | 方案 | 原因 | 决策 |
|---|------|------|------|
| 1 | 给 XX 模块加 admin 后台 | 用户原话："后台不做，先把 CLI 跑通" | 否，永久搁置 |
| 2 | 用 React 重写前端 | 用户偏好 + 团队不熟 React，时间不够 | 否，继续 Vue 2 |
| 3 | 把数据从 CSV 换 JSON Lines | 用户说下游消费者还是吃 CSV | 否 |
```

要点：
- 产品/需求否决要**引用用户原话**，不要自己解读
- 标 "永久搁置" 而不是只写 "不做"，让下一个 session 别再问

---

## 反面写法（不要这样写）

❌ 泛泛："试过一些方法但都不行"
❌ 没结果："用 Redis，没用"
❌ 没回滚状态："换成了 Pandas"（不知道是不是当前代码状态）
❌ 没线索："时间不够，所以没用"（下一个 session 没法判断是否还能捡起来）

---

## 留痕的最低标准

- 至少 1 条（没失败就写"暂无"）
- 每条都有「做了什么 → 结果 → 是否回滚」三要素
- 技术类带 `commit-hash` 或 `PR 链接` 反查路径
- 调试类带「主线接下来查什么」接续线索
- 用户否决类带原话引用

按这个标准写，HANDOFF 第 7 项才有价值；否则等于没写。