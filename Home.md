# UAC Minecraft 服务器备份 API

欢迎阅读 Wiki，此处会介绍此 API 的使用方法。

## 服务端配置

### 生成并生效 Token

```python
>>> from api import tokens
>>> token = tokens.generate_token()  # 生成 Token
>>> tokens.update_token(token)  # 生效 Token
>>> print(token)  # 输出 Token 到终端
```

### 启动 API

```bash
python main.py -d /path/to/server
```

#### 参数
```
-h, --help                             帮助菜单
-s HOST, --host HOST                   HTTP API 监听的主机。（默认值：0.0.0.0）
-p PORT, --port PORT                   HTTP API 监听的端口。（默认值：45850）
-d DIRECTORY, --directory DIRECTORY    所需备份的文件夹
-x PREFIX, --prefix PREFIX             备份文件前缀。
```

## 备份端配置

### 获取备份

向服务端请求一份 Token，通过 API `http://<HOST>:<PORT>/get-backup?token=<TOKEN>` 获取备份。

#### 参数

```
HOST    主机名。
PORT    端口。
TOKEN   在服务端申请的 Token。
```

### API 使用限制

每个 Token 在 5 分钟内最多可请求 5 次，在时间限定内的请求返回结果一致，若超过次数限制，则返回状态码 401 并返回消息 `Requests are too frequent.`。

### API 返回

#### 正常返回

返回状态码为 200 或 206，返回文件类型为 `application/x-tar`。

解压后 `.tar.zst` 后缀文件为服务器备份存档，`.sig` 后缀文件为存档的 PGP 签名。

#### 错误返回

|消息|状态码|原因|
|:----:|:----:|:----:|
|No token provided.|400|未提供 Token|
|Invalid token.|401|所提供的 Token 无效|
|Requests are too frequent.|403|请求超过 [API 使用限制](https://github.com/UAC-Org/mcserver-backup-api/wiki/Home#api-%E4%BD%BF%E7%94%A8%E9%99%90%E5%88%B6)|
|Internet Server Error|500|内部错误|

<small>注：如果遇到 500 错误建议提出反馈。</small>
