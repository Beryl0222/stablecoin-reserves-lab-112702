# 数据契约

发行单位等于计价币分，一单位银行已清算入金可支持一单位发行；银行手续费不支持铸币。cashMinBps针对流通负债加未付赎回债务，合格储备总额也须覆盖这两类责任；储备issuer集中度按合格估值计算。银行退汇以original定位原流水，晚到重发不再次退。赎回以客户销毁为依据，收币但未销毁只是待办；客户合法更换收款账户需要可验证的客户同意，不改变销毁消费身份。冻结账户的欠款保持对原客户归属。

session.json 的 entities 为初始登记资料，events 为按 sequence 送达的事实或用户请求。observedAt 是导入观察时间；业务生效时点取载荷中的 date、at、effective、block 等字段，不因数组位置改变这些时点。type 标识记录类别，payload 保留原始业务字段；请求不是已经发生的结果。例中回报用可读 instruction、request、trade、group 等关联键；实际执行可为请求生成稳定身份并在查询中返回映射。

金额和数量采用十进制整数字符串；业务协议明确的小数率、价格和风险值使用十进制字符串，不使用二进制浮点隐式改写输入。Bps为万分比，时间为UTC；未提供业务日期的报价在观察日生效。status中的pending或未知不等于失败，显式的done/paid/settled/accepted依其事件种类解释。

事件种类与载荷字段：
- mint_request：amount, customer, id, reference。
- bank_credit：fee, gross, id, references, settled。
- allocation：amount, credit, request。
- mint_confirm：amount, block, final, request。
- redeem_request：amount, customer, id。
- burn：amount, final, request。
- bank_reversal：amount, original。
- maturity_receipt：amount, asset。
- payment_report：amount, request, status。
- bank_freeze：account。

这些输入可复制并修改为新的独立会话；它们没有预存成交分配、决策结果或业务账目。

alternative.json 是独立会话，改变了一项实际输入事实；不要把两个会话合并成同一业务事件流。

maturity_receipt的observedAt是银行实际收到到期款的时点；储备的matures是合同到期日，尚未到期且没有出售到账记录的资产不构成即期现金。
