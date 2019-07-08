# 雪浪OS对接

## 0. 算盘前期准备

### 0.1 新建算盘服务

登陆算盘主页，在左侧菜单中选择 `应用部署`，右键 `我的项目` 中的目录。
在弹出的对话框中选择 `新建服务`。

<div><img src="https://raw.githubusercontent.com/xuelang-group/suanpan-docs/master/pictures/xuelang-os/step_01_create_service.png"/></div>
<br>
输入服务名，点击确认。
<div><img src="https://raw.githubusercontent.com/xuelang-group/suanpan-docs/master/pictures/xuelang-os/step_02_create_service.png"/></div>


### 0.2 新建服务组件

点击全部组件上的 `加号` 按钮，选择服务组件。

<div><img src="https://raw.githubusercontent.com/xuelang-group/suanpan-docs/master/pictures/xuelang-os/step_03_create_component.png"/></div>

接下来的步骤和配置服务组件相关，对于前端和后端组件会分别介绍。

#### 0.2.1 前端组件

- 代码类型: 选择 DashboardPage
- 自定义Docker镜像: 填入自己镜像的地址
- 自定义入口命令: node /home/app/server.js
- 第1操作：标签填写为“打开页面”，端口选择 7000 。

<div><img src="https://raw.githubusercontent.com/xuelang-group/suanpan-docs/master/pictures/xuelang-os/step_04_edit_component.png"/></div>

#### 0.2.2 后端组件

todo

## 1. 准确前端镜像

### 1.1 设置算盘变量占位符

修改项目代码，使得如下代码片段出现在前端打包后的 index.html 中。

```html
<script>
    window.appConfig = {url: '{{host}}', appId: '{{appId}}', nodeId: '{{nodeId}}'}
</script>
```

对于使用 ant design pro 的项目，修改的方法是在 document.ejs 中添加。

### 1.2 docker镜像相关

server.js 文件在使用 express 对外提供服务前，会依据算盘传入的命令行参数，替换 index.html 中的host, appId, nodeId 占位符。

@邱林豪 把文件上传一下，完善。

<div><img width="350" height="350" src="https://raw.githubusercontent.com/xuelang-group/suanpan-docs/master/pictures/xuelang-os/wechat-front.png"/></div>

## 2.初始化 sp 对象

前端通过 suanpan-sdk-js.min.js 中提供的 window.sp 对象，与后端在算盘上进行交互。

### 2.1 引入 sp 资源文件

```html
<script src="/common_public/dashboard/suanpan-sdk-js.min.js"></script>
```
### 2.2 构造函数

```javascript
window.spSocket = window.sp({
    url: window.appConfig.url,
    path: `/socket/${window.appConfig.appId}`
    });
```

通过替换后的 url 以及 appId 生成 spSocket。

### 2.3 订阅消息

```javascript
window.spSocket.subscribe({
    eventName: `call-${window.appConfig.nodeId}`,
    callback: function (data) {
        console.log(data);
    }
});
```

每当后端返回新消息，spSockert 的 subscribe 方法中 传入的 callback 就会被执行。

### 2.4 发送消息

```javascript
const userInstalledData = {
    event: 'queryInstalledApps',
    data: { id: '123' }
}

window.spSocket.send({
    eventName: `call-${window.appConfig.nodeId}`,
    data: {
    success :true,
    out1: JSON.stringify(userInstalledData),
    }
});
```

spSocket 的 send 方法用于前端主动向后端传递消息。

例子中通过了一个 userInstalledData 对象，定义了与后台交互的信息格式。

- event：封装了前端期待后端完成的任务
- data：传递的数据

## 3. Java 后端

Java 后端使用 suanpan-java-sdk 对接算盘中基于 Redis stream 的消息队列。

这是目前雪浪OS后端的代码，可以进行参考。

[spos-backend.zip](https://raw.githubusercontent.com/xuelang-group/suanpan-docs/master/attachments/xuelang-os/spos-backend-2019-07-08.zip)

下面会先介绍一下代码中如何与前端进行交互。

### 3.1 subscribeQueue

```java
public class ApplicationStartup implements ApplicationListener<ApplicationReadyEvent> {

    @Autowired
    private GlobalEnv globalEnv;
    @Autowired
    private AliyunStoreOption aliyunStoreOption;
    @Autowired
    private StreamOption streamOption;
    @Autowired
    private MessageRecvHandler messageRecvHandler;
    @Autowired
    private UserAppService userAppService;

    private void subscribeToMq() {
        MqClient mqClient = streamOption.buildRedisClient();
        Consumer consumer = Consumer.builder()
                .queue(streamOption.getRecvQueue())
                .group(streamOption.getNodeGroup())
                .name(streamOption.getNodeId())
                .delay(streamOption.getRecvQueueDelay())
                .build();
        log.info("subscribe queue: {}, group: {}, consumer: {}",
                consumer.getQueue(), consumer.getGroup(), consumer.getName());

        mqClient.subscribeQueue(
                consumer,
                this.messageRecvHandler,
                new LogExceptionMessageHandler()
        );
    }

    @Override
    public void onApplicationEvent(ApplicationReadyEvent applicationReadyEvent) {
        loggingInputOptions();

        userAppService.syncInitialAppInformation();
        log.info("app data synced to aliyun oss");

        ExecutorService executorService = Executors.newFixedThreadPool(1);
        Future future = executorService.submit(this::subscribeToMq);
        try {
            future.get();
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
        executorService.shutdown();
    }

    private void loggingInputOptions() {
        ...
    }
}
```

当程序完成启动时，`subscribeToMq` 方法会被执行，监听消息队列。

当有新消息发送过来时，`subscribeToMq` 会将封装好的消息数据交给 `MessageRecvHandler` 进行处理。

### 3.2 MqEventDto

```java
// com.xuelang.spos.mq.dto.MqEventDto
public class MqEventDto {
    public static final String EMPTY_EVENT = "empty_event";

    private String event = EMPTY_EVENT;

    private JSONObject data;
}
```

`MqEventDto` 与 2.4 节中的 `userInstalledData` 对应，用于接收前端传入的数据。

### 3.3 MessageRecvHandler

该类中的 `dispatchEvent` 依据传入 event 类型，将数据分发给不同的业务类进行处理。

- 处理成功：使用 `sendSuccessMessage` 方法向队列发送成功信息，消息中包括了事件类型以及业务类返回的信息
- 捕获异常：使用`sendErrorMessage` 方法向队列发送失败的消息

```java
private void dispatchEvent(MqEventDto eventDto) {
        MqClient mqClient = streamOption.buildRedisClient();
        try {
            switch (eventDto.getEvent()) {
                case MqEventType.QUERY_INSTALLED_APP:
                    String installedApp = aliyunStoreUserAppService.fetchInstalledAppContent();
                    sendSuccessMessage(mqClient, eventDto.getEvent(), installedApp);
                    break;
                case MqEventType.QUERY_ALL_APP:
                    String allApp = aliyunStoreUserAppService.fetchAllAppContent();
                    sendSuccessMessage(mqClient, eventDto.getEvent(), allApp);
                    break;
                ...
            }
        } catch (Exception e) {
            log.error("dispatchEvent {} failed", eventDto.getEvent());
            sendErrorMessage(mqClient, eventDto.getEvent());
        } finally {
            mqClient.destroy();
        }
    }
```