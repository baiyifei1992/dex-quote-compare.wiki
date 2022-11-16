# 简介
## 1. 项目介绍
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OKX限价订单协议是一组智能合约，可以在基于 EVM 的区块链（以太坊、币安智能链、OKC链）上运行。该协议支做市商通过接入OKX OpenAPI创建限价单并保存在OKX服务端PMM订单簿中，这些订单将为我们提供更好的流动性来源。当终端DEX用户执行询价或swap操作时，我们的聚合引擎将会对比PMM订单簿与AMM流动性池的价格，并提供最优报价。终端用户执行swap时，若PMM订单簿报价更优，订单将会在链上完成交易，当然这依赖于做市商的钱包授权。

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OKX DEX is an aggregator of various decentralized exchanges(DEXs) on different blockchanins, allowing multi-chain and cross-chain trading. The goal is to provide users with the best available prices through efficient routing.
OKX DEX will automatically find the liquidity pools with the optimal liquidity depth on chain, comprehensively calculate the price, slippage and transaction cost, and select the optimal quotation for users based on the comprehensive comparison of DEX and PMM quotations through the smart order splitting algorithm:
- Maximum liquidity
- Lowest slippage
- Optimal price

**When the PMM price is better than DEX, the market maker's order will be given priority**

<img width="665" alt="image" src="https://user-images.githubusercontent.com/30267626/202076798-8ab3d0b1-e348-47d1-8bbd-ce20a39b1f34.png">


## 2. 备忘录
站点域名：

# 接入流程
如果您是首次接入，我们推荐你按照以下步骤进行操作，可能会有效减少您的接入成本。

* step1：请于我们的工作人员取得联系，并发送接入申请邮件，邮件模板请参照：
* step2：收到我们邮件回复后，您将获得：api key、做市商编号、secret key，请妥善保存这些信息，尤其要绝对保密secret key，若泄露可能对您带来资产损失；
* setp3：资金授权与私钥配置，请参照：合约部分#做市商合约配置；
* step4：尝试构建请求头、请求签名，并在测试网络完成 /checkHealth调用，这表示您的请求头、签名正确；
* step5：阅读API文档部分内容，并在测试网络验证您的程序无误；
* step6：在生成网络运行您的量化程序；

