# 路牌码制的可逆编译与地址归并

街区及编码均为合成。alias 指同一入口的另一个写法，choose 记录填写人明确给出的片区。mounted 标签已实际挂出。target.chars 为字符数，不能取子串当原号码。 窄牌长度在规范化后计算。旧单关联绑定入口身份，而不是展示串。

资料目录 inputs 包含 coding.sign、street.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
