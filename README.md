# 入户护理签署身份与费用申领纠正

机构登记、履约签署和护理结算台的对账资料。项目中的人员、组织、地点、编号和业务记录均为合成资料。

## 运行

使用 Python 3.11，仅依赖标准库。

```sh
python3 -m unittest discover -s tests -v
python3 peer_source.py --port 8765
```

在另一个终端查询本机服务。

```sh
curl --fail http://127.0.0.1:8765/records
```

## 本地来源接口

`GET /health` 查询资料服务是否就绪。`GET /records` 给出资料名。
`GET /records/{catalog}` 返回该类资料的 `records` 数组，`GET /records/{catalog}/{id}` 返回单条资料。
时间标记用带时差的 ISO 8601 字符串。同一份业务对象各次变化用新行表示，由各自资料的事件时间和收悉时间区分。空值表示来源未填写或未知，不代表否定。

## 资料口径

companies 记录法定主体、商号和签发登记。capabilities 给出辖区、服务类别与有效期。representatives 记录任职、可签事项和辖区。delegations 是两方登记的委托关系，corrections 为后续归档的来文，effective_from 表示追溯生效时间。签署事实与委托证据来自不同登记方。
service_claims 的 signer 是实际签署的人员，requested_payee 是申请主体。money 为整数分。clearing_facts 是本地结算台的入件、冻结及冲回事实，一个收费批次可由多条费用组成。payer_rules 为辖区公布的申领主体规则。

## 合作方回执

`fixtures/operations.json` 给出合作方接收的消息类型与字段。
`POST /partner/{operation}` 还需带调用方的 `message_id`。服务保留收到的消息和对应回执。相同消息编号和内容可重复提交，消息内容不同返回 409。
`GET /partner/{operation}/{message_id}` 查询该合作方是否记录了消息以及它的回执。
部分消息模拟记录后连接异常，`lost_replies` 中的消息在首次提交时返回 503，查询仍能找到真实回执。
合作方回执证明这一方处理了消息，整个业务是否获准由各方各自的数据和承诺决定。此本地服务只在运行期间保留接口接收记录，使用同一合作方进程可连续观察记录。

