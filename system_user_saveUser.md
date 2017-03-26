## 保存用户接口
> Post请求URL：
```
http:xxxx:xx/system/user/saveUser
```
> 输入参数

| 参数名                  | 参数类型         | 是否必须     |备注         |
| -------------           |---------------- | ----------- |-----------  |
| loginName               | string          | 是          |             |
| password                | string          | 是          |             |
|userName                 | string          | 否          |             |
|age                      | int             | 否          |             |
|phone                    | string          | 否          |             |
|photo                    | string          | 否          |             |
|address                  | string          | 否          |             |
|email                    | string          | 否          |             |
> 返回数据

```
{  
	“code”: 0 ， //返回码  
        “message”：“成功”
}

```