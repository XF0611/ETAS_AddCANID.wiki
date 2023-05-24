# WRS311G ETAS工程ISOLAR配置CAN(修改CAN ID、增加CAN发送ID、增加CAN接收ID)
## 首先需要配置CAN DBC文件，配置图如下：
![dbcConfigure](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/1399de0a-2669-4263-9580-66b20bdcee38)
打开ISOLAR工具，基本的操作步骤如下：
1. 删除原有的DBC_SysDesc_Can_Network.arxml。
2. 点击RUN按钮下的External Tools按钮，配置DBC Importer工具。
3. 生成新的DBC_SysDesc_Can_Network.arxml。
4. 点击Generate ECU Configuration Wizard按钮。
5. 点击Generate RTA-BSW按钮生成BSW代码。
6. 点击Generate RTA-RTE按钮生成RTE代码。

###BSW代码生成过程中的注意点以及错误解决方法
####修改CANID
1. 报the number of instance of element DemApplicationDataType这类错误，直接去对应的地方删除多余的element。
![错误1](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/14183198-1a62-44d7-b76e-edba2488347a)
2. 如果我们修改了CAN ID如ComTx_0x97修改成ComTx_0x98，那么通常会报system mapping不正确，我们修改完之后需要重新mapping一下。
![错误2](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/5dfc46a6-50fc-4f8d-a401-311b86e8f03c)
![错误3](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/3a30fc9f-97f1-4bb8-8c2b-cf1a2c985cf3)
![错误4](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/2b290dfa-cc90-4cf7-929c-0a25e5b344c6)
![错误5](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/4fd198b0-356d-4d4d-994d-24f566a25342)
3. 报the numner of instance of element "DemDataElementDataSize"这类错误，直接去对应地方添加DemDataElementDataType。
![错误6](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/adf133b4-d662-45b5-94cc-fb7fe37c9021)
4. 如果没有错误，则会报显示成功。
![成功1](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/5fb2649c-6582-4c94-8c1d-c75b94e3ed9d)

###RTE代码生成过程中的注意点以及错误解决方法
####修改CANID
由于重新修改了CAN ID原先的RTE接口需要重新手动增加配置来生成。
![RTE修改1](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/715ca400-d297-4cec-869a-e11efb3cbe62)
![RTE修改2](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/6ab57f10-f42a-4f96-b45f-8f22cdf29809)
![RTE修改3](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/f03e2281-3900-4e68-8f37-27af30699560)
![RTE修改4](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/d5cc07b5-1e03-41dc-a105-f71813ff6df3)
![RTE修改5](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/b7d6812e-3e4c-41d2-b2e7-386619ae9cea)
![RTE修改6](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/68dda3e8-cf0a-4152-9bdb-602ce43c061f)
####增加CAN发送ID和CAN接收ID
#####添加发送和接收接口
#####在OUTP_SWC和INP_SWC中添加发送和接收Port
#####在OUTP_SWC的IB_OUTP_SWC中Runnable(即RTE中的发送函数如RE_OUTP_SWC)的DataSendPoints中添加发送报文的data send points(这里的发送报文只是简单的数据发送接口，也可以定义其他的接口如服务接口)
#####在INP_SWC的IB_INP_SWC中Runnable(即RTE中的函数接收函数如RE_INP_SWC)的DataReceivePointbyArguments中添加接收报文的data receive points(这里的接收报文只是简单的数据接收接口，也可以是服务接口或者DataReceivePointbyValues)
#####在ETAS_FlatView中添加portprototype(发送接口添加pportprototype，接收接口添加rportprototype)
#####在ETAS_FlatView的Delegation Connection目录下添加DelegationSwConnector
#####由于新增了发送报文和接收报文，所以需要重新进行SendReceiverToSignal的mapping
#####在ETAS_FlatMap中新增发送报文和接收报文的信号并完成Upstreamreference和Ecuextractreference的关联







