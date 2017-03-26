## 登录接口
> 请求URL：
```
http:xxxx:xx/system/login/signIn
```
> 输入参数

| 参数名                  | 参数类型         | 是否必须     |备注         |
| -------------           |---------------- | ----------- |-----------  |
| loginName               | string          | 是          |             |
| password                |  string         | 是          |             |
  
> 返回数据

```
{  
	“code”: 0 ， //返回码  
	“result”： {    
		“token”: ”xxxxxxxx” //注册之后立即登录的token  
	}，
        “message”：“成功”
}

```