# base-stocks-deploy

Base Stocks（测试网）手机单页部署工具：OKX App 内置浏览器打开本页，按第 0–3 步大按钮点完即可完成过桥提示、部署 Setup、执行一笔定投。

- 只用测试钱包 0x111111cab58e134a2e3ecd8d3fb72488cf01fefa、只在测试网（Ethereum Sepolia → Base Sepolia），不是真钱。
- 页面内嵌的 Setup 字节码与管线已编译产物逐字节一致；页面里有硬校验：地址或网络（Base Sepolia, chainId 84532）不对会拦住后续按钮。
