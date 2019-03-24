 # 项目说明
业务解耦，任务自动上报，配置修改及时更新至数据库
***


# 使用说明

*  安装zookeeper集群

* 配置eureka注册中心

* database中执行job.sql

* 修改 job-center-web配置文件

* install job-center-web ，然后发布war包

* install job-center-service，然后业务端引入pom 
  <dependency>
    <groupId>com.lianshang</groupId>
    <artifactId>job-center-service</artifactId>
    <version>0.0.1</version>
   </dependency>



* 业务端使用

> //简单任务类型

> @Component
> public class MyJob implements SimpleJob {
> .........
> }

> //流式任务类型
> @Component
> public class MyJob implements DataFlowJob {
>  ......... 
> }

> 添加注解EnableEventLog可以开启事件追踪
> 例如：

> @Component
> @EnableEventLog
> public class MyJob implements SimpleJob {
> .........
> }

***


### 其他
##  [elastic-job官网地址](http://elasticjob.io/)

## [elastic-job的github地址](https://github.com/elasticjob/elastic-job-lite)
