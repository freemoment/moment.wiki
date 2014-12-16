可修改有伞，没伞状态

1，更改状态（有/无伞）  -- harvey

输入：

当前登录的用户id

可查看有伞，没伞的人

2 取有伞&&顺路&&是异性的用户  -- harvey

输入：

当前登录的用户id

```
input:
curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{}' \
  https://leancloud.cn/1.1/functions/queryUmberOnes

output:
{"result":[{"__type":"Object","className":"_User","createdAt":"2014-06-27T10:00:09.485Z","email":"tom@gmail.com","emailVerified":false,"gender":1,"nickName":"Tom","objectId":"GRELiuFcG7","updatedAt":"2014-08-23T10:38:05.688Z","username":"tom"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:37:39.471Z","email":"jim@gmail.com","emailVerified":false,"gender":1,"nickName":"Jim","objectId":"PNiL1A7VyW","updatedAt":"2014-08-23T10:39:01.540Z","username":"jim"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:39:18.527Z","email":"sam@gmail.com","emailVerified":false,"gender":1,"nickName":"Sam","objectId":"tsAjIMjhbY","updatedAt":"2014-08-23T10:39:33.310Z","username":"sam"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:39:45.976Z","email":"mary@gmail.com","emailVerified":false,"gender":0,"nickName":"Mary","objectId":"VcgOvSc89Q","updatedAt":"2014-08-23T10:40:05.700Z","username":"mary"}]}
```

3 取无伞&&顺路&&是异性的用户  -- harvey

输入：
当前登录的用户id
```
input:
curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{}' \
  https://leancloud.cn/1.1/functions/queryNoUmberOnes


output:
{"result":[{"__type":"Object","className":"_User","createdAt":"2014-06-27T10:00:09.485Z","email":"tom@gmail.com","emailVerified":false,"gender":1,"nickName":"Tom","objectId":"GRELiuFcG7","updatedAt":"2014-08-23T10:38:05.688Z","username":"tom"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:37:39.471Z","email":"jim@gmail.com","emailVerified":false,"gender":1,"nickName":"Jim","objectId":"PNiL1A7VyW","updatedAt":"2014-08-23T10:39:01.540Z","username":"jim"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:39:18.527Z","email":"sam@gmail.com","emailVerified":false,"gender":1,"nickName":"Sam","objectId":"tsAjIMjhbY","updatedAt":"2014-08-23T10:39:33.310Z","username":"sam"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:39:45.976Z","email":"mary@gmail.com","emailVerified":false,"gender":0,"nickName":"Mary","objectId":"VcgOvSc89Q","updatedAt":"2014-08-23T10:40:05.700Z","username":"mary"}]}
```

可查看有多少人在共伞

4 取正在共伞的数量  
```
input:
curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{"status":31}' \
  https://leancloud.cn/1.1/functions/InOneUmberCount

output:
{"result":1}


input:
curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{"status":31}' \
  https://leancloud.cn/1.1/functions/InOneUmberCountwwwwww

output:(error output)
{"code":141,"error":"function not found"}
```

可发送一个或多个请求（一个请求对应一个人）

5 发一个请求
```
input：
  curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{"userId":"testone111","toUserId":"testtwo1"}' \
  https://leancloud.cn/1.1/functions/requestToSomeone

output:
{"result":"success"}

input：
  curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{"userId":"testone111","toUserId":"testtwo1"}' \
  https://leancloud.cn/1.1/functions/requestToSomeone222222

output:(error output)
{"code":141,"error":"function not found"}
```


可取消已经发送的请求


6 取消一个请求
```
input：
  curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{"userId":"testone11","toUserId":"testtwo1"}' \
  https://leancloud.cn/1.1/functions/cancelRequest

output:
{"result":"success"}
```


可拒绝、接受收到请求

7 拒绝一个请求
```
input：

当前用户id
被拒绝用户id

curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{"userId":"testone11","toUserId":"testtwo1"}' \
  https://leancloud.cn/1.1/functions/rejectRequest

output:
{"result":"success"}
```


8 接受一个请求
```
input：
当前登录用户id
被接受用户id

curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{"userId":"testone11","toUserId":"testtwo1"}' \
  https://leancloud.cn/1.1/functions/agreeRequest


output:
{"result":"success"}
```


可查看接收到的请求列表


10 取请求自己的列表  -- harvey

输入：当前登录用户id
```
input:
curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{}' \
  https://leancloud.cn/1.1/functions/queryUmberOnes


output:
{"result":[{"__type":"Object","className":"_User","createdAt":"2014-06-27T10:00:09.485Z","email":"tom@gmail.com","emailVerified":false,"gender":1,"nickName":"Tom","objectId":"GRELiuFcG7","updatedAt":"2014-08-23T10:38:05.688Z","username":"tom"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:37:39.471Z","email":"jim@gmail.com","emailVerified":false,"gender":1,"nickName":"Jim","objectId":"PNiL1A7VyW","updatedAt":"2014-08-23T10:39:01.540Z","username":"jim"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:39:18.527Z","email":"sam@gmail.com","emailVerified":false,"gender":1,"nickName":"Sam","objectId":"tsAjIMjhbY","updatedAt":"2014-08-23T10:39:33.310Z","username":"sam"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:39:45.976Z","email":"mary@gmail.com","emailVerified":false,"gender":0,"nickName":"Mary","objectId":"VcgOvSc89Q","updatedAt":"2014-08-23T10:40:05.700Z","username":"mary"}]}
```

11 取自己请求别人的列表  -- harvey

输入：当前登录用户id
```
input:
curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{}' \
  https://leancloud.cn/1.1/functions/queryMyRequestList


output:
{"result":[{"__type":"Object","className":"_User","createdAt":"2014-06-27T10:00:09.485Z","email":"tom@gmail.com","emailVerified":false,"gender":1,"nickName":"Tom","objectId":"GRELiuFcG7","updatedAt":"2014-08-23T10:38:05.688Z","username":"tom"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:37:39.471Z","email":"jim@gmail.com","emailVerified":false,"gender":1,"nickName":"Jim","objectId":"PNiL1A7VyW","updatedAt":"2014-08-23T10:39:01.540Z","username":"jim"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:39:18.527Z","email":"sam@gmail.com","emailVerified":false,"gender":1,"nickName":"Sam","objectId":"tsAjIMjhbY","updatedAt":"2014-08-23T10:39:33.310Z","username":"sam"},{"__type":"Object","className":"_User","createdAt":"2014-08-23T10:39:45.976Z","email":"mary@gmail.com","emailVerified":false,"gender":0,"nickName":"Mary","objectId":"VcgOvSc89Q","updatedAt":"2014-08-23T10:40:05.700Z","username":"mary"}]}
```


12.  完成注册
```
input:
curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{}' \
  https://leancloud.cn/1.1/functions/finishRegister

output:
{"result":{"__type":"Object","className":"_User","createdAt":"2014-06-27T10:00:09.485Z","email":"tom@gmail.com","emailVerified":false,"gender":1,"nickName":"Tom","objectId":"GRELiuFcG7","updatedAt":"2014-08-23T10:38:05.688Z","username":"tom"}}
```

13.  完成登陆
```
input:
curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{}' \
  https://leancloud.cn/1.1/functions/finishlogin
 
output:
{"result":{"__type":"Object","className":"_User","createdAt":"2014-06-27T10:00:09.485Z","email":"tom@gmail.com","emailVerified":false,"gender":1,"nickName":"Tom","objectId":"GRELiuFcG7","updatedAt":"2014-08-23T10:38:05.688Z","username":"tom"}}
```

14. 查看某人详细资料
```
input:
curl -X POST \
  -H "X-AVOSCloud-Application-Id: xmsqdqztg1mm2rotcpg5u72q46n7kc8lok80e2ah7knlaoif" \
  -H "X-AVOSCloud-Application-Key: qupdvalvuwn08sohmq8pmyvoj4o8c4fajvh37ja46reqybec" \
  -H "X-AVOSCloud-Application-Production: 0" \
  -d '{}' \
  https://leancloud.cn/1.1/functions/queryDescForUserName
 
output:
{"result":{"__type":"Object","className":"_User","createdAt":"2014-06-27T10:00:09.485Z","email":"tom@gmail.com","emailVerified":false,"gender":1,"nickName":"Tom","objectId":"GRELiuFcG7","updatedAt":"2014-08-23T10:38:05.688Z","username":"tom"}}
```