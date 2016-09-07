### 背景
#### 
   当下各应用系统需要做定时任务时，直接使用quartz或者spring cron单机跑，实现简单的调度。存在如下问题：
   1. 添加新任务调度机需要重启
   2. 采用quartz调度机存在死锁情况
   3. 单点、任务跟踪、告警等问题。
   4. 没有统一控台进行管理
   5. 调度线程不够导致misfire
   6. 不能多节点并行处理任务
   7. 任务依赖
   8. 服务治理

### 设计
####
   1. 采用quartz来触发job
   2. 远程调用采用dubbo，重写路由规则
   3. 自定义数据库
![架构设计](https://github.com/wacai/pt-goodjob/blob/master/config/img/design_001.jpg)

####
   任务依赖设计
![任务依赖](https://github.com/wacai/pt-goodjob/blob/master/config/img/design_006.jpg)



### 部分操作界面
####
* 任务列表

![任务列表](https://github.com/wacai/pt-goodjob/blob/master/config/img/design_002.png)

* 新增任务

![新增任务](https://github.com/wacai/pt-goodjob/blob/master/config/img/design_003.png)

* 修改任务

![修改任务](https://github.com/wacai/pt-goodjob/blob/master/config/img/design_004.png)

* 添加任务依赖

![任务依赖](https://github.com/wacai/pt-goodjob/blob/master/config/img/faq_005.png)

* 执行日志

![执行日志](https://github.com/wacai/pt-goodjob/blob/master/config/img/design_005.png)


* 执行日志-job日志

![job日志](https://github.com/wacai/pt-goodjob/blob/master/config/img/faq_006.png)