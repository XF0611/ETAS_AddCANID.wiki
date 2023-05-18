# WRS311G ETAS工程ISOLAR配置CAN(修改CAN ID、增加CAN发送ID、增加CAN接收ID)
## 首先需要配置CAN DBC文件，配置图如下：
![dbcConfigure](https://github.com/XF0611/ETAS_AddCANID/assets/113955042/1399de0a-2669-4263-9580-66b20bdcee38)
打开ISOLAR工具，基本的操作步骤如下：
1. 删除原有的DBC_SysDesc_Can_Network.arxml。
2. 点击RUN按钮下的External Tools按钮，配置DBC Importer工具。
3. 生成新的DBC_SysDesc_Can_Network.arxml。
4. 点击Generate ECU Configuration Wizard按钮。
4. 点击Generate RTA-BSW按钮生成BSW代码。
5. 点击Generate RTA-RTE按钮生成RTE代码。
