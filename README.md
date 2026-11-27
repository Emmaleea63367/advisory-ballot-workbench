# 国际顾问会议的席位认证与密封表决

国际顾问会按议案开会和关票。委任事实由各成员单位报送，出席和票箱分别记录。示例会议的联系人标识是本地代号。 数据只在本地演练使用。

## 运行

使用 Python 3.11 标准库、SQLite 3.40。没有需要下载的 Python 包。资料服务默认监听回环地址。它提供来源观测和独立收件箱。

```sh
python3 peer.py --port 8765 --store intake.sqlite3
```

另开终端查询可用流，或运行本地资料服务测试。

```sh
curl --fail --silent http://127.0.0.1:8765/health
python3 -m unittest -v
```

## 容器运行

以下命令从当前目录构建镜像并启动资料服务。镜像固定为 Python 3.11.14，首次构建会取得公开基础镜像。端口仅映射到宿主机的回环地址，收件记录保存在命名卷。

```sh
docker build -t advisory-ballot-workbench . && \
  docker run --rm -p 127.0.0.1:8765:8765 -v advisory-ballot-workbench-data:/data advisory-ballot-workbench
```

服务启动后仍可从宿主机查询上述 `/health` 地址。构建镜像后可以独立运行资料和接口测试。

```sh
docker run --rm --network none advisory-ballot-workbench python3 -m unittest -v
```

## 来源协议

`GET /feeds/<source>` 返回来源对应的 `records` 与最后返回的 `cursor`。`after` 是互不通用的单来源游标，返回比它新的记录。`through` 是本次可观察到的最晚时刻，包含边界，仅由读取方指定。时间是样本共同参考点起算的秒数，`at` 是对方记录的发生时刻，`seen` 是报文到达的时刻。记录按 `seen` 递送，`record` 是来源给出的原始字段。

| 来源 | 记录 |
| --- | --- |
| `appointments` | `holder`、`replacement`、`retroactive` |
| `ballot` | `accepted`、`pending` |
| `meeting` | `checkin`、`closing-request`、`motion` |

同一会议席位用 `seat` 表示。机构委任按 `motion` 限定议案，`from_s` 含起点，`to_s` 不含终点。样本议案要求至少两个席位参与，选择为赞成、反对或弃权。票箱给出的 `ticket` 是票箱侧所见凭据编号，回执只说明处理状态与票轮；委任源使用真实席位标识。`pending` 表示票箱请求已进入等待，`accepted` 表示票箱已密封受理。`retroactive` 是机构对之前时段归属的更正，`replacement` 仅从指定时刻起换人。

## 本地收件箱

`POST /inbox/<peer>/<request>` 保存 JSON 对象，返回 202 表示已记下。同一收件方重复提交相同编号和内容时返回同样的回执。同一编号换内容返回 409。`GET /inbox/<peer>/<request>` 可查询收件内容，未登记返回 404。收件箱回执与各来源流提供的业务状态各自独立。

- `ballot`。票箱收件报文注明议案、票轮、凭据和选项。
