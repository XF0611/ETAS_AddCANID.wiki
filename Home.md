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
![port添加](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/ab115f6f-a940-4406-bbae-dc9409fdc5fc)

#####在OUTP_SWC和INP_SWC中添加发送和接收Port
![发送报文port添加](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/0f177480-c5bc-42c2-885d-68159495903b)
![接收报文添加](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/393ad3fa-7060-4a44-96f1-9c3cfcb7363d)

#####在OUTP_SWC的IB_OUTP_SWC中Runnable(即RTE中的发送函数如RE_OUTP_SWC)的DataSendPoints中添加发送报文的data send points(这里的发送报文只是简单的数据发送接口，也可以定义其他的接口如服务接口)
![发送报文datasendpoints](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/67042633-527f-4811-a552-24ec17f264de)

#####在INP_SWC的IB_INP_SWC中Runnable(即RTE中的函数接收函数如RE_INP_SWC)的DataReceivePointbyArguments中添加接收报文的data receive points(这里的接收报文只是简单的数据接收接口，也可以是服务接口或者DataReceivePointbyValues)
![接收datareceivepoints](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/bafa5e3f-b0c9-4339-886d-cb48f8e87154)

#####在ETAS_FlatView中添加portprototype(发送接口添加pportprototype，接收接口添加rportprototype)
![发送报文flatviewport](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/e99866dc-0077-414f-b604-d07ff4283a18)
![接收报文flatviewport](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/0bf0cb06-645c-48bd-b5e3-09131ea86c5e)

#####在ETAS_FlatView的Delegation Connection目录下添加DelegationSwConnector
![发送报文delegation连接](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/e85cdf73-ba32-402b-b410-85e82b223fdc)
![接收报文delegation连接](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/9fd4c067-598c-4db2-9096-ebc15fcc7af8)

#####由于新增了发送报文和接收报文，所以需要重新进行SendReceiverToSignal的mapping
![发送接收报文重新mapping](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/ad27e1c0-af37-41f4-ad0a-f400bbbe052c)
![接收报文重新mapping](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/98768bf2-4346-4c14-b2f2-8834cc652251)

#####在ETAS_FlatMap中新增发送报文和接收报文的信号并完成Upstreamreference和Ecuextractreference的关联
![发送报文flatmap](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/22040413-19b7-406f-8acb-5068a2f40672)
![接收报文flatmap](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/9c9ab15b-45f2-445b-b113-962b27c5a14f)

#####添加CAN接收的call back接口

![callbcak1](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/f8790c0e-f42b-4386-a9fb-e2cb09913b19)
![callback2](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/e168a9f6-bf62-42f1-a6a4-6225e549a65c)
![callback3](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/314edd0d-0b11-44f0-be64-f3263a4eda65)
![callback4](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/3821c69f-33cf-4473-8f59-cc12ef0a7bf8)

#####注意添加CAN发送ID和接收ID后，注意MCAL的Mail_box顺序与ISOLAR配置顺序一致
![CAN_MailBox顺序修改](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/9216d647-34a0-442c-b5d5-59b0cc0b1fb5)
![CanCfg配置](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/66bd3e7a-d40a-4945-a968-a076dc1c845a)
![CanPbcfg配置](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/4a6947bb-f2ca-42b0-b63c-4842155e8741)


#####另外需要对应的CanHwFilterCode一致
![CANHwFilterCode修改](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/516d06f1-e1c7-4124-b095-ee60073f7b7e)

#####编译错误修改
![额外配置1](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/bcb09bb9-9dd0-4219-acbb-e5871afcef03)
![OS配置1](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/eef2be64-aebb-4a35-932f-92a6de9356c3)
![OS配置2](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/39502c34-21a1-4beb-a487-d0400dd0b608)






