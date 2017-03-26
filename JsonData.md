## Json接口数据格式

> ApiServer采用Restful api设计风格。接口按功能模块划分。      
登入接口不需要token，其他接口都需要添加。添加方式是：在请求head中添加Authorization：token值        
同时在head还要带上loginName值 ，供后台校验。

### 系统接口

* 登录接口
   * 登入[接口](system_login_signIn)
   * 登出
   * 获取验证码
* 用户接口
   * 保存用户信息[接口](system_user_saveUser)
   * 删除用户信息
   * 通过登录名查找用户信息
   * 通过登录名查找所有用户信息

