# Topic删除

Topic删除之后数据不可恢复，请务必⼩⼼操作。

对于存在存量数据的 Topic，请勿通过删除后重建同名 Topic 的方式变更配置。可能出现消息重复消费、消费顺序错乱等问题。

消息类型为 `Lite` 的 Topic 若绑定了 Group，需先删除所有绑定的 Group，才能删除该 Topic。

![topic_delete](/rocketmq/images/topic_delete.png)