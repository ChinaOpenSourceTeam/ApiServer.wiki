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

### 数据传输格式
>定义前后端采用统一数据交换格式。采用json的数据传输格式。     
#### 基本返回格式
```
{
    "code": 0,
    "data":[{}],
    "message":"ok"
}
```
#### 注释         
   code 返回的参数码 0表示成功 其他[错误码](ErrorCode)     
   data 返回的数据内容        
   message 返回的提示信息      
   
#### 例子     
```
{
    "code": 0,
    "data": [
        {
            "catId": 201591,
            "catName": "电影",
            "catOrder": 10001,
            "catPid": 2000,
            "createTime": "2014-08-11 11:49:50",
            "siteId": 2000
        },
        {
            "catId": 201592,
            "catName": "精彩片花",
            "catOrder": 10000,
            "catPid": 201591,
            "createTime": "2014-08-11 11:51:54",
            "siteId": 2000
        },
        {
            "catId": 201593,
            "catName": "片库",
            "catOrder": 10000,
            "catPid": 201591,
            "createTime": "2014-08-11 11:51:54",
            "siteId": 2000
        }
    ],
    "message": "OK"
}  
```

