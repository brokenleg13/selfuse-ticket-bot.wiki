## 飞书机器人配置
飞书官方教程：https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot

保存添加好机器人后获取到的`https://open.feishu.cn/open-apis/bot/v2/hook/xxxxxxxxxxxxxxxxx`链接

## 抓取自己的customId
首次打开演出时按F12会被网站的反爬机制拦住

拦住时被ban的行右键点击这个

<img width="389" height="416" alt="image" src="https://github.com/user-attachments/assets/71666edd-f83b-4016-b0e6-e555e09d1a46" />

然后关闭下面的工具 再重新进入就可以绕过拦截

<img width="258" height="133" alt="image" src="https://github.com/user-attachments/assets/a6ca4de8-7867-41f1-87d2-43b8f6153b67" />

打开任意一个演出后打开F12 然后随便点击一个选区找到GetBookWholeFN这条请求 `idCustomer`就是要获取的字段

<img width="921" height="585" alt="image" src="https://github.com/user-attachments/assets/71844d6a-2e23-4284-ae4b-0d6f7b3312af" />

## 配置刷票
<img width="497" height="534" alt="image" src="https://github.com/user-attachments/assets/269c3b72-aec6-4cad-82a9-40aad277e113" />
打开刷票配置

- ConcertID是你要买票的页面后面这串数字
<img width="627" height="47" alt="image" src="https://github.com/user-attachments/assets/c501067b-db8b-4ac8-862d-04011fe62d4e" />

- FeishuBotURL 填写上面获取到的机器人地址

- 年月日根据演出页面实际对应信息填写
<img width="726" height="430" alt="image" src="https://github.com/user-attachments/assets/af8943eb-9126-4c6e-b203-f4c8a356d8c9" />

- 选区

通常演唱会主页面这个红色数字就是选区 填写想刷的选区用,分割

<img width="639" height="452" alt="image" src="https://github.com/user-attachments/assets/7a9153bb-f7b3-43cb-9fe0-91a67acb0cc6" />

如果没有显示或者不确定的话打开F12 手动去点击一下对应的选区然后查看请求里的block参数
<img width="879" height="330" alt="image" src="https://github.com/user-attachments/assets/9ec0508b-fdcc-4b90-9a34-a18b52d2553b" />


## 启动刷票
配置完成后点击booking按钮 一般来说就会正常选择相应的场次进行刷票了 效果如下：
检查有console有正常输出以及在正确请求即正确

演示如下：

https://github.com/user-attachments/assets/11d1eb8f-5365-4b9c-983a-a768a995268e


因为被ban掉时yes24实际并不会拦截接口请求只是返回数据都为空 所以启动后几分钟内需要检查一下接口能正常返回数据：（一般稳定运行几分钟没有被ban那就可以一直跑）

<img width="912" height="340" alt="image" src="https://github.com/user-attachments/assets/c2f43af7-bdc4-455a-ab8a-f116aa1b156a" />


## 抢票成功后进入付款
当飞书机器人收到这两条消息 说明锁票成功了

> [2025/11/27 14:04:56]座位接口锁定成功: block:3 seat:9900225

> [2025/11/27 14:04:56]抢票成功 successBlock:3 successId:9900225


这个时候如果页面没有自动跳转就去点击相应的分区和座位 手动进入付款流程

## 常见问题

### 被yes24 ban掉怎么办
手动去微调这两个参数控制(如果觉得刷票太慢也可以尝试调快)

<img width="749" height="158" alt="image" src="https://github.com/user-attachments/assets/923f05e4-cae7-4255-a985-d84cad7d4683" />






