# 设计器二开

::: tip
- 当内置的设计器和接口不满足业务需求时，可进行二开设计器

:::

## 1 下载设计器源码，改造 

如果内置的接口不满足或者不够支持实际业务开发，可在业务系统中增加接口，设计器配置该接口地址


- warm-flow
    - warm-flow-plugin:                         插件模块
        - warm-flow-plugin-ui:                     设计器插件模块
            - warm-flow-plugin-ui-core:              设计器后端核心模块
            - warm-flow-plugin-ui-sb-web:            设计器后端springboot web接口和starter启动模块
            - warm-flow-plugin-vue3-ui:              设计器前端编译后jar包引入模块
    - warm-flow-ui:                              设计器前端模块, 基于logic-flow开发

设计器源码在仓库根目录的 **`warm-flow-ui/`**（Vue 3 + Vite + LogicFlow），不属于 Maven 反应堆。`warm-flow-plugin-vue3-ui` 保存的是编译后的静态资源，不应直接修改压缩 JS / CSS。

<div><img src="/img/62e2f1b9_2218307.png" alt="1 下载设计器源码，改造" width="400"></div>
<div><img src="/img/ae415296_2218307.png" alt="1 下载设计器源码，改造"></div>

## 2 源码调试
- 设计器需要配置业务系统的代理地址，否则无法访问业务系统
- 独立启动该设计器
- 业务系统配置设计器的地址

在 `warm-flow-ui/` 执行 `yarn dev`；代理与 API 前缀沿用项目的 Vite / `.env.development` 配置。同源 Cookie 自动携带；宿主使用请求头认证时，按[内存凭证桥接](../primary/designerIntroduced.md#_4-1-iframe-内存凭证桥接)接入，不在 URL 传 token。

<div><img src="/img/82d1314c_2218307.png" alt="2 源码调试"></div>
<div><img src="/img/a17821eb_2218307.png" alt="2 源码调试"></div>

## 3 部署
### 3.1 先排除原依赖的前端代码

```xml
<dependency>
    <groupId>io.github.sgs98</groupId>
    <artifactId>warm-flow-plugin-ui-sb-web</artifactId>
    <exclusions>
        <exclusion>
            <artifactId>warm-flow-plugin-vue3-ui</artifactId>
            <groupId>io.github.sgs98</groupId>
        </exclusion>
    </exclusions>
</dependency>
```

### 3.2 设计器不分离部署(部署方案一)
- 将 `dist` 内的文件复制到业务系统的 `src/main/resources/warm-flow-ui/`，或 `src/main/resources/META-INF/resources/warm-flow-ui/`；这两个目录对应内置 `/warm-flow-ui/**` 静态资源映射，不要误放到 `src/main/META-INF/resources`。
- 独立服务

<div><img src="/img/41e4ce38_2218307.png" alt="3.2 设计器不分离部署(部署方案一)" width="400"></div>

### 3.3 设计器独立部署/分离部署(部署方案二)
- 打包项目，把打包后的文件`dist`复制到nginx的html目录下,改名为warm-flow-ui
- 访问地址改为(请注意地址少了`/warm-flow-ui`)：http://localhost:81/index.html?id=xxx&disabled=false

**nginx配置示例**

```
server {
       listen       82;
       server_name  localhost;
	   
	   location / {
	       root   D:/software/nginx-1.16.1/html/warm-flow-ui;
	   	   try_files $uri $uri/ /index.html;
	   	   index  index.html index.htm;
	   }
	   
	   location /warm-flow-ui/ {
	       proxy_set_header Host $http_host;
	       proxy_set_header X-Real-IP $remote_addr;
	       proxy_set_header REMOTE-HOST $remote_addr;
	       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
	       proxy_pass http://localhost:8080/warm-flow-ui/;
	   }

       error_page   500 502 503 504  /50x.html;
       location = /50x.html {
           root   html;
       }
}
```

### 3.4 同步回内置插件

继续使用内置设计器 jar 时，不排除 `warm-flow-plugin-vue3-ui` 依赖；修改源码后在 `warm-flow-ui/` 执行：

```bash
yarn build:prod
yarn sync:plugin
```

再回到 `warm-flow/` 仓库根目录安装插件：

```bash
mvn -pl warm-flow-plugin/warm-flow-plugin-ui/warm-flow-plugin-vue3-ui -am -DskipTests install
```

- `sync:plugin` 会检查源码 / 构建配置是否比 `dist/index.html` 更新；过期时拒绝同步，必须先重新构建。
- 同步会**整体替换**插件的 `src/main/resources/warm-flow-ui/` 目录，不是增量合并；执行前确认目录内没有需要保留的手工改动，并做好备份。
- `mvn clean install` 不会编译 `warm-flow-ui`，不能代替上面的两个前端命令。
- 核对插件入口 `index.html` 引用的 JS / CSS 与最新 `dist` 一致；业务宿主更新依赖后需要重启，并重新打开 iframe。未保存的流程修改先保存或导出备份。
- 本地安装只更新本地 Maven 仓库，不会部署文档站或发布到 Maven 中央仓库。
