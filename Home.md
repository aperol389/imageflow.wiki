### 输出队列
每个支持后置Node的Node实例，都有一个或者多个输出队列，输出队列的深度可配置。  
输出队列的作用是将Node处理完的帧缓存起来，等待其后置Node把帧取走。每个Node实例接收到SYSTEM_CMD_NEW_DATA的命令后，做的第一个操作就是从其前置Node对应的输出队列中把帧取走。  
每个Node所拥有的输出队列的个数跟后置Node的个数一致，部分Node没有输出队列，大部分Node有一个输出队列，少部分Node有多个输出队列。
### NodeId
每个Node都会预先分配一个唯一的NodeId，用来标识该Node。
### Node管理器
管理进程中的所有Node，使用Node的各个进程需各自初始化一个Node管理器，每个Node必须按照要求向Node管理器注册。Node实例创建起来以后，用户对于Node的所有操作都需要通过Node管理器辅助完场。
