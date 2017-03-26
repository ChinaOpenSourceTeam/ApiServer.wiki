# ApiServer说明文档

### 项目说明
> 项目是使用maven构建，使用springboot技术，其中涉及的技术选型包括jwt（JSON Web Tokens）、springMVC、spring、mybatis等。项目运行的环境是jre8。开发需要的软件环境jdk8、maven、mysql、redis、等。

> 项目的组织结构是按照功能划分。具体体现在，代码是安装功能划分不同的包结构    

### 代码结构
 com.chinaopensource.apiserver

   * base
       * configure
       * constant
       * controller
       * filter
       * util
          * encryption
          * jwt
          * redis
   * system
       * login
          * controller
          * data
       * user
          * controller
          * data
          * mapper
          * service
             - imp



