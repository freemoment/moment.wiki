`InOneUmberCount`
---------------------
求一起共伞的人数 其实是求某个状态的人数 不一定是共伞的 取决于入参的status是什么值,方法名有点不通用了

`requestToSomeone`
--------------------
参数为空错误提示有误

`rejectRequest`
-----------------
应该是把原始请求的记录active置为false即可，然后新增加一条拒绝的记录，这条记录不需要置active的状态

`modifyEndLocation`
----------------------
Route表中查不到记录的时候能执行成功吗？

`agreeRequest`
----------------
如果记录不存在说明对方已经取消请求，不应该再增加同意的请求，应该返回失败；如果找到了，应该把原始请求的active置为false，然后增加一条同意的记录

`queryNoUmberOnes`
-------------------
方法名不好，建议改成`queryUmberOwners`

`queryNoUmberOnes`
------------------
方法名不好，建议改成`queryUsersNeedUmber`

`queryRequestToMeList`
----------------------
- 错误提示中方法名错
- `var toUserId = request.params.userId;` 应该是 `var toUserId = User.currentUser` 具体语法不清楚，不应该是从入参取的
`fromUserCount`就叫`count`即可
`pageSize`和`count`一个意思，应该是`page`

`queryMyRequestList`
-------------------
 `var fromUserId = request.params.userId;`同上一个
