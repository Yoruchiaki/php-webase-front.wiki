# 说明
## 依赖条件
本项目前置依赖：
1.已经正确安装并部署了 Webase 的相关服务：Sign 服务，Node 节点。
2.可以正常访问 Webase 的Node节点前置服务。例如：http://10.0.200.118:5002/WeBASE-Front/#/home

使用本项目可以方便的调用Node前置节点提供的各种服务，可实现的功能与WeBASE-FRONT完全一致，并且使用各种对象封装使接口更加清晰易懂。

> WeBASE-Front是和FISCO-BCOS节点配合使用的一个子系统。此分支支持FISCO-BCOS 2.0以上版本，集成web3sdk，对接口进行了封装，可通过HTTP请求和节点进行通信。另外，具备可视化控制台，可以在控制台上开发智能合约，部署合约和发送交易，并查看交易和区块详情。还可以管理私钥，对节点健康度进行监控和统计。
>

# 安装

本项目使用 Composer 对依赖项目进行管理

**当前项目处于迭代阶段，使用方法尚不稳定，请自行决定是否使用**

1.执行下面的安装命令
```shell
composer require yoruchiaki/php-webase-front=dev-main
```
2.【可选】使用Laravel发布配置文件
```
php artisan vendor:publish --tag="webase-front"
```
3.【可选】在Laravel的 config/webase-front.php 中修改 frontUrl或在环境变量中创建
```env
WEBASE_FRONT_URL=XXX
```

**安装完毕**