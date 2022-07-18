# 应用开发最佳实践: 开发一个数据库应用

本项目通过一个简单的数据库应用，展示使用[Spring Cloud Huawei][Spring Cloud Huawei]的最佳实践。首先给项目取一个简单的名字 `porter`， `porter` 项目包含如下章节内容：

* [User Story](porter-application/user-story)
* [微服务设计](porter-application/design)
* [开发网关](porter-application/porter-gateway)
* [开发Porter应用](porter-application/porter-app)
* [开发文件业务和用户中心](porter-application/dev-services)
* [使用MyBatis访问数据库](porter-application/dev-mybatis)
* [进行认证和鉴权设计](porter-application/authentication)

示例项目的出发点是帮助开发者开发一个完整的微服务应用。通过一个典型的应用场景，展现一个微服务应用需要解决哪些问题，在不同的章节里面，会详细解释解决解决这些问题的技术原理和实现过程。

这个应用场景，是通过收集了一些用户的真实业务场景提取出来的。具体包括：

1. 一个推荐的微服务设计方案；
2. 认证鉴权；
3. 使用mybatis访问数据库；
4. 使用html+js提供界面服务；
5. 上传文件；

本专题的涉及的代码均托管在github，参考 [Porter应用](https://github.com/huaweicloud/spring-cloud-huawei-samples/tree/master/porter) 。开发者可以clone一份供学习使用，或者作为正式项目的模板使用。

[Spring Cloud Huawei]: https://github.com/huaweicloud/spring-cloud-huawei/wiki)