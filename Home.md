欢迎光临！
**`有些链接自备梯子`**

[toc]

# 大数据架构总览

![](http://pbpkien9l.bkt.clouddn.com/18-8-13/36870448.jpg)
https://blog.csdn.net/tom_fans/article/details/78437684

# **安装包地址**

* Hadoop: 
http://www.apache.org/dyn/closer.cgi/hadoop/common
* JDK: 
http://www.oracle.com/technetwork/java/javase/downloads
* HBase 
http://mirror.bit.edu.cn/apache/hbase/
* Zookeeper 
http://mirror.bit.edu.cn/apache/zookeeper/
* Hive 
http://mirror.bit.edu.cn/apache/hive/
* Kafka
http://kafka.apache.org/downloads
* Storm
http://storm.apache.org/downloads.html 

-------------------------------------------------------
# **整个集群正确的启动和关闭**

## 启动
* hadoopfirststart（如果是`第一次`运行集群的话，在主节点启动）
* starthdfs（在主节点启动即可）
* startyarn（在主节点启动即可）
* startzookeeper（每台机器都要启动）
* startsql（未知，由于hive本身不支持集群，应该不需要每台都启动）
* starthbase（在主节点启动）
* startstorm（分为主节点和从节点，分别启动）
    * master上startstormmaster
    * slave上startstormslave
    * startstormui
* startkafka
`以上简写都定义在~/.bashrc里`

## 关闭
* kafka直接杀进程或者直接服务器关机
* storm直接杀进程或者直接服务器关机
* stophbase
* stopsql
* stopzookeeper（每台机器都要执行关闭）
* stopyarn
* stophdfs

# 系统前期准备

## **修改hostname，添加ip映射**

* vim /etc/sysconfig/network
```
NETWORKING=yes
HOSTNAME=master不同的主机不同的名称
```
* vim /etc/hostname,要么sudo hostname master，然后重启。
* vim /etc/cloud/templates/hosts.redhat.tmpl
例如添加一行：
```
172.16.16.10 master
172.16.16.17 slave1
172.16.16.14 slave2
```
修改完记得ping一下
**`不要在127.0.0.1后面添加master或者slave`**，否则会出现hadoop集群启动成功但是live node为0的情况。
![](http://pbpkien9l.bkt.clouddn.com/18-8-1/5384403.jpg)
具体原因为：设置时在127.0.0.1后面添加了hadoop01，这样hadoop在启动的时候，根据配置文件监听的时候监听的是hadoop01的9000端口，而这个hadoop01被解析成了127.0.0.1，这样hadoop01节点就不会监听192.168.116.101的9000端口，来自hadoop02和hadoop03的信息不会被hadoop01节点接收到，也就会出现hadoop02和hadoop03节点日志里面的内容，live node一直为0。
[参考链接点这里](https://blog.csdn.net/meoop/article/details/50806724)

## **ssh免密码登录**

在每一台主机上生成ssh密钥
ssh-keygen -t rsa -P ''
![](http://pbpkien9l.bkt.clouddn.com/18-7-18/13537687.jpg)

生成的密钥在`/root/.ssh/id_rsa.pub`里，将所有主机上的密钥都放在`/root/.ssh/authorized_keys`文件里，然后使用scp命令，将文件传输到另一个host上。scp -r /root/.ssh/authorized_keys root@172.16.16.17:/root/.ssh
最终/root/.ssh/authorized_keys文件中的内容如下图
![](http://pbpkien9l.bkt.clouddn.com/18-7-18/94833747.jpg)
传输完成后使用ssh互相连接，以互相建立信任连接
master节点：
```
ssh slave1
ssh slave2
```
两个slave同理

## **检查集群主机的时间是否一致**

date命令检查

## **设置后续要使用的命令的快捷命令（别名）**
**`根据自己的版本信息设置快捷命令`**
```
#some more aliases
alias cdhadoop='cd /opt/hadoop/hadoop2.8'
alias cdhbase='cd /opt/hbase/hbase1.2'
alias cdhive='cd /opt/hive/hive1.2'
alias cdzookeeper='cd /opt/zookeeper/zookeeper3.4'

alias hadoopfirststart='/opt/hadoop/hadoop2.8/bin/hdfs namenode -format'
alias starthdfs='/opt/hadoop/hadoop2.8/sbin/start-dfs.sh'
alias startyarn='/opt/hadoop/hadoop2.8/sbin/start-yarn.sh'
alias stophdfs='/opt/hadoop/hadoop2.8/sbin/stop-dfs.sh'
alias stopyarn='/opt/hadoop/hadoop2.8/sbin/stop-yarn.sh'

alias starthbase='/opt/hbase/hbase1.2/bin/start-hbase.sh'
alias stophbase='/opt/hbase/hbase1.2/bin/stop-hbase.sh'

alias startzookeeper='/opt/zookeeper/zookeeper3.4/bin/zkServer.sh start'
alias stopzookeeper='/opt/zookeeper/zookeeper3.4/bin/zkServer.sh stop'
alias statuszookeeper='/opt/zookeeper/zookeeper3.4/bin/zkServer.sh status'
```
![](http://pbpkien9l.bkt.clouddn.com/18-7-18/92063925.jpg)

别忘了**`source ~/.bashrc`**

## **设置环境变量**
vim /etc/profile
**`根据自己的版本来设置`**，注意：下面并没有给出storm和kafka的信息，因为这两个的版本还没敲定
```
#Java Config
export JAVA_HOME=/opt/java/jdk1.8
export JRE_HOME=/opt/java/jdk1.8/jre
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:$JRE_HOME/lib
# Zookeeper Config
export ZK_HOME=/opt/zookeeper/zookeeper3.4
# HBase Config
export HBASE_HOME=/opt/hbase/hbase1.2
# Hadoop Config
export HADOOP_HOME=/opt/hadoop/hadoop2.8
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export HADOOP_OPTS="-Djava.library.path=$HADOOP_HOME/lib"
# Hive Config
export HIVE_HOME=/opt/hive/hive1.2
export HIVE_CONF_DIR=${HIVE_HOME}/conf

export PATH=.:${JAVA_HOME}/bin:${HADOOP_HOME}/bin:${HADOOP_HOME}/sbin:${ZK_HOME}/bin:${HBASE_HOME}/bin:${HIVE_HOME}/bin:$PATH
```
修改完记得**`source /etc/profile`**

## **配置java**

按照/etc/profile文件里的目录路径配置java文件，
执行java -version检查java是否成功配置以及版本是否正确

# **Hadoop**

## 配置

按照/etc/profile文件里的目录路径配置hadoop文件的路径
**`修改yarn-site和mapreduce-site的参数`**
[参考链接点这里](https://blog.csdn.net/dxl342/article/details/52840455)

* 修改core-site.xml
```
<configuration>
<property>
    <name>hadoop.temp.dir</name>
    <value>/root/hadoop/tmp</value>
  </property>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://master:9000</value>
  </property>
<!-- eclipse连接hive 的配置-->
<property>
  <name>hadoop.proxyuser.root.hosts</name>
  <value>*</value>
 </property>
 <property>
  <name>hadoop.proxyuser.root.groups</name>
  <value>*</value>
</property>
</configuration>
```
* 修改hadoop-env.sh，把相对路径改为绝对路径
```
export JAVA_HOME=/opt/java/jdk1.8
```
* 修改hdfs-site.xml
```
<configuration>
 <property>
    <name>dfs:replication</name>
    <value>2</value>
  </property>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>/root/hadoop/name</value>
  </property>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>/root/hadoop/data</value>
  </property>
</configuration>
```
* 修改mapred-site.xml
```
<configuration>
<property>
       <name>mapreduce.framework.name</name>
       <value>yarn</value>
</property>
</configuration>
```
* 修改yarn-site.xml
```
<configuration>

<!-- Site specific YARN configuration properties -->
<property>
        <name>yarn.resourcemanager.hostname</name>
        <value>master</value>
   </property>
   <property>
        <name>yarn.resourcemanager.address</name>
        <value>${yarn.resourcemanager.hostname}:8032</value>
   </property>
   <property>
        <description>The address of the scheduler interface.</description>
        <name>yarn.resourcemanager.scheduler.address</name>
        <value>${yarn.resourcemanager.hostname}:8030</value>
   </property>
   <property>
        <description>The http address of the RM web application.</description>
        <name>yarn.resourcemanager.webapp.address</name>
        <value>${yarn.resourcemanager.hostname}:8088</value>
   </property>
   <property>
        <description>The https adddress of the RM web application.</description>
        <name>yarn.resourcemanager.webapp.https.address</name>
        <value>${yarn.resourcemanager.hostname}:8090</value>
   </property>
   <property>
        <name>yarn.resourcemanager.resource-tracker.address</name>
        <value>${yarn.resourcemanager.hostname}:8031</value>
   </property>
   <property>
        <description>The address of the RM admin interface.</description>
        <name>yarn.resourcemanager.admin.address</name>
        <value>${yarn.resourcemanager.hostname}:8033</value>
   </property>
   <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
   </property>
   <property>
        <name>yarn.scheduler.maximum-allocation-mb</name>
        <value>4096</value>
        <discription>每个节点可用内存,单位MB,默认8182MB</discription>
   </property>
   <property>
        <name>yarn.nodemanager.vmem-pmem-ratio</name>
        <value>2.1</value>
   </property>
   <property>
        <name>yarn.nodemanager.resource.memory-mb</name>
        <value>2048</value>
</property>
   <property>
        <name>yarn.nodemanager.vmem-check-enabled</name>
        <value>false</value>
</property>
</configuration>
```
* 修改slaves
vim slaves
```
slave1
slave2
```

## **主从配置同步**
```
scp -r /opt/java root@slave1:/opt
scp -r /opt/java root@slave2:/opt
scp -r /opt/hadoop root@slave1:/opt
scp -r /opt/hadoop root@slave2:/opt
scp -r /etc/profile root@slave1:/etc
scp -r /etc/profile root@slave2:/etc
scp -r ~/.bashrc root@slave1:~/
scp -r ~/.bashrc root@slave2:~/
```

## **启动**

由于设置了aliases，依次执行hadoopfirststart，starthdfs，startyarn来启动集群，同时由于设置了ssh免密码登录，所以不需要再输入任何密码，只需要在必要的时候确认授权即可
**`不到万不得已，不要format hdfs`**
**如果需要格式化hdfs，先删除/hadoop/tmp,var,name,dfs等文件夹**
通过web端口http://134.175.25.242:50070来可视化检查。

# **zookeeper**

## **配置**
* mkdir /opt/zookeeper/data
mkdir /opt/zookeeper/dataLog

* 在/opt/zookeeper/data下touch myid
master里面写0
slave1写1
slave2写2

* 进入zookeeper3.4/conf
cp zoo_sample.cfg zoo.cfg
修改添加
```
dataDir=/opt/zookeeper/data
dataLogDir=/opt/zookeeper/dataLog
server.0=master:2888:3888
server.1=slave1:2888:3888
server.2=slave2:2888:3888
```
说明：client port，顾名思义，就是客户端连接zookeeper服务的端口。这是一个TCP port。dataLogDir里是放到的顺序日志(WAL)。而dataDir里放的是内存数据结构的snapshot，便于快速恢复。为了达到性能最大化，一般建议把dataDir和dataLogDir分到不同的磁盘上，这样就可以充分利用磁盘顺序写的特性。dataDir和dataLogDir需要自己创建，目录可以自己制定，对应即可。server.1中的这个1需要和master这个机器上的dataDir目录中的myid文件中的数值对应。server.2中的这个2需要和slave1这个机器上的dataDir目录中的myid文件中的数值对应。server.3中的这个3需要和slave2这个机器上的dataDir目录中的myid文件中的数值对应。当然，数值你可以随便用，只要对应即可。2888和3888的端口号也可以随便用，因为在不同机器上，用成一样也无所谓。
1.tickTime：CS通信心跳数 
Zookeeper 服务器之间或客户端与服务器之间维持心跳的时间间隔，也就是每个 tickTime 时间就会发送一个心跳。tickTime以毫秒为单位。 
tickTime=2000 
2.initLimit：LF初始通信时限 
集群中的follower服务器(F)与leader服务器(L)之间初始连接时能容忍的最多心跳数（tickTime的数量）。 
initLimit=10 
3.syncLimit：LF同步通信时限 
集群中的follower服务器与leader服务器之间请求和应答之间能容忍的最多心跳数（tickTime的数量）。 
syncLimit=5

## **主从配置同步**

## **启动**

在**每一台**服务器上启动zookeeper，由于设置了别名，所以直接使用startzookeeper命令就行了。
启动完成之后，可以使用statuszookeeper（设置了别名）来查看当前主机的角色（leader或者follower）


# **HBase**

## **配置**
* 准备目录树，环境变量配置

* 修改/opt/hbase/hbase1.x/conf/hbase-env.sh，`根据自己的版本设置`
```
export JAVA_HOME=/opt/java/jdk1.8
export HADOOP_HOME=/opt/hadoop/hadoop2.8
export HBASE_HOME=/opt/hbase/hbase1.2
export HBASE_CLASSPATH=/opt/hadoop/hadoop2.8/etc/hadoop
export HBASE_PID_DIR=/root/hbase/pids
export HBASE_MANAGES_ZK=false
```

* 修改hbase-site.xml
```
<property>
 <name>hbase.rootdir</name>
 <value>hdfs://master:9000/hbase</value>
 <description>The directory shared byregion servers.</description>
</property>
 <!-- hbase端口 -->
<property>
 <name>hbase.zookeeper.property.clientPort</name>
 <value>2181</value>
</property>
<!-- 超时时间 -->
<property>
 <name>zookeeper.session.timeout</name>
 <value>120000</value>
</property>
<!--防止服务器时间不同步出错 -->
<property>
<name>hbase.master.maxclockskew</name>
<value>150000</value>
</property>
<!-- 集群主机配置 -->
<property>
 <name>hbase.zookeeper.quorum</name>
 <value>master,slave1,slave2</value>
</property>
<!--   路径存放 -->
<property>
 <name>hbase.tmp.dir</name>
 <value>/root/hbase/tmp</value>
</property>
<!-- true表示分布式 -->
<property>
 <name>hbase.cluster.distributed</name>
 <value>true</value>
</property>
  <!-- 指定master -->
  <property>
    <name>hbase.master</name>
    <value>master:60000</value>
  </property>
```

* 修改regionservers
指定hbase的主从关系，类似hadoop的主从关系配置
添加slave1和slave2即可

##  **主从配置同步**
scp -r /opt/hbase root@slave1:/opt
scp -r /opt/hbase root@slave2:/opt

## **启动**

starthbase（别名），在各个主机上使用jps查看进程
master上是HMaster，slave1上是HRegionServer
查看web端口http://134.175.25.242:16010，有两个slave表示配置成功
![](http://pbpkien9l.bkt.clouddn.com/18-7-19/19009697.jpg)

# **Hive**

**`Hive和Hbase的版本兼容性`**看[这里](https://blog.csdn.net/u012102306/article/details/52301215)
![](http://pbpkien9l.bkt.clouddn.com/18-8-4/44777601.jpg)
目前只需要在一台主机上进行配置即可，这里使用**`MySQL`**作为元数据库

## **MySQL配置**

### 卸载先前的MySQL（安全起见）
[参考链接点这里](https://blog.csdn.net/typa01_kk/article/details/49057073)

* 查看MySQL是否安装
    * 方式1
    执行命令后看Installed Packages里有没有MySQL相关的组件
    
    ```
    yum list installed mysql*
    ```
    * 方式2
    执行命令后看Installed Packages里有没有MySQL相关的组件
    
    ```
    rpm -qa | grep -i mysql
    ```
* 卸载MySQL
使用yum remove命令remove掉上述两个命令中出现的组件即可
* 卸载MySQL其他相关目录
不执行这一步的话，SQL的password可能不更新
```
rm -rf /usr/lib/mysql
rm -rf /usr/share/mysql
rm –rf /usr/my.cnf
rm -rf /root/.mysql_sercret
<!-- 删除自启服务-->
chkconfig --list | grep -i mysql
chkconfig --del mysqld
```

### 安装MySQL
----------------------
#### 下载mysql的repo源，例如5.7.20版本
```
cd /usr/local/src
wget http://repo.mysql.com/mysql57-community-release-el7-8.noarch.rpm
rpm -ivh mysql57-community-release-el7-8.noarch.rpm
```
---------------------
#### 安装MySQL
```
yum -y install mysql-server
```
---------------------
#### 测试安装是否成功
```
rpm -qa | grep mysql
```
应该列出几个mysql相关的组件名称
![](http://pbpkien9l.bkt.clouddn.com/18-7-15/11973843.jpg)

--------------------
#### 更换密码（mysql的要求，否则后续造作不能进行）
```
service mysqld restart
grep "password" /var/log/mysqld.log
```
找到一行`A temporary password is generated for root@localhost:xxxx`，xxxx即为临时密码
![](http://pbpkien9l.bkt.clouddn.com/18-7-15/41282579.jpg)
使用临时密码登录来更换密码
```
mysql -u root -p
```
输入刚刚的临时密码进行登录，此时虽然登录了，但是`不能进行任何操作`，此处的新密码要求较高，未达到要求的密码将会被驳回。
```
ALTER USER 'root'@'localhost' identified by 'new_password';
exit;
```
--------------------
#### 使用新密码登录，并刷新远程登录权限
```
mysql -u root -p
flush privileges;
grant all on *.* to 'root'@'%' identified by 'new_password' with grant option;
```
![](http://pbpkien9l.bkt.clouddn.com/18-7-15/87891663.jpg)

--------------------
#### 修改mysql的root密码
```
mysql -u root -p
set password for 'root'@'localhost' = password('new_password');
```
修改完后记得刷新权限并赋予远程登录能力。

#### 远程登录

使用SQLyog工具测试远程登录数据库，可以看到数据库和表都能正常的显示。**（SQLyog）是试用版**
![](http://pbpkien9l.bkt.clouddn.com/18-7-15/78798760.jpg)

## **配置hive&mysql**

### 建立相关hadoop文件夹
```
hadoop fs -ls /
hadoop fs -mkdir /hive
hadoop fs -mkdir /hive/warehouse
hadoop fs -chmod 777 /hive
hadoop fs -chmod 777 /hive/warehouse
```
### 修改hive-site.xml

复制hive-default.xml.template为hive-site.xml
修改或添加：

    <!-- 指定HDFS中的hive仓库地址 -->  
      <property>  
        <name>hive.metastore.warehouse.dir</name>  
        <value>/root/hive/warehouse</value>  
      </property>  
    
    <property>
        <name>hive.exec.scratchdir</name>
        <value>/root/hive</value>
      </property>
    
      <!-- 该属性为空表示嵌入模式或本地模式，否则为远程模式 -->  
      <property>  
        <name>hive.metastore.uris</name>  
        <value></value>  
      </property>  
    
    <!-- 指定mysql的连接 -->
     <property>
            <name>javax.jdo.option.ConnectionURL</name>
            <value>jdbc:mysql://master:3306/hive?createDatabaseIfNotExist=true</value>
        </property>
    <!-- 指定驱动类 -->
        <property>
            <name>javax.jdo.option.ConnectionDriverName</name>
            <value>com.mysql.jdbc.Driver</value>
        </property>
       <!-- 指定用户名 -->
        <property>
            <name>javax.jdo.option.ConnectionUserName</name>
            <value>root</value>
        </property>
        <!-- 指定密码 -->
        <property>
            <name>javax.jdo.option.ConnectionPassword</name>
            <value>123456</value>
        </property>
        <property>
       <name>hive.metastore.schema.verification</name>
       <value>false</value>
        <description>
        </description>
     </property>

`注意vim可以使用快捷命令 '/' 来快速搜索定位。`
注意javax.jdo.option.ConnectionURL这一项中的master是主机名称。
此外，将配置文件中**`所有`**的**`${system:java.io.tmpdir}`**替换成**`/opt/hive/tmp`**，将所有的**`${system:user.name}`**替换成**`root`**。
### 修改hive-env.sh

从hive-env.sh.template复制过来。
根据`自己的版本`添加：

    export  HADOOP_HOME=/opt/hadoop/hadoop2.8
    export  HIVE_CONF_DIR=/opt/hive/hive1.2/conf
    export  HIVE_AUX_JARS_PATH=/opt/hive/hive1.2/lib

### 驱动包
向hive1.2/lib中上传mysql驱动包。mysql-connector-java-5.1.28.jar

## **启动**
`第一次启动时`，切换到bin目录，执行
```
schematool  -initSchema -dbType mysql
```
![](http://pbpkien9l.bkt.clouddn.com/18-7-15/3493832.jpg)
之后可以进入hive命令行进行操作
**`使用正确的mysql-connector的jar包，确保所有的路径都配置正确，hadoop上的文件夹要事先建立好`**

配置完成之后，无论在哪里新建数据库或者表，都会在mysql中进行，不会像之前那样，在哪里执行hive就会在哪里建立新的数据库。

sql开启关闭操作参考[这个链接](https://blog.csdn.net/gghh2015/article/details/78281585)

# **Storm**

## **配置**

修改/conf/storm.yaml（暂时先配置这么多）**`storm依赖zookeeper集群`**，特别注意storm.yaml配置的时候注意空格，不同版本的stotm配置时，**`nimbus.seeds可能换成nimbus.host`**。另外需要注意旧版本为**`backtype`**，而新版本为**`org.apache`**.
更多配置请参考[这里](https://github.com/apache/storm/blob/1.1.x-branch/conf/storm.yaml.example)
```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
 storm.zookeeper.servers:
     - "master"
     - "slave1"
     - "slave2"
 storm.local.dir: "/root/storm"
 nimbus.seeds: ["master"]
 supervisor.slots.ports:
    - 6700
    - 6701
    - 6702
    - 6703
 java.library.path: "/opt/java/jdk1.8"
 storm.messaging.transport: "backtype.storm.messaging.netty.Context"
########### These MUST be filled in for a storm configuration
# storm.zookeeper.servers:
#     - "server1"
#     - "server2"
#
# nimbus.seeds: ["host1", "host2", "host3"]
#
#
# ##### These may optionally be filled in:
#
## List of custom serializations
# topology.kryo.register:
#     - org.mycompany.MyType
#     - org.mycompany.MyType2: org.mycompany.MyType2Serializer
#
## List of custom kryo decorators
# topology.kryo.decorators:
#     - org.mycompany.MyDecorator
#
## Locations of the drpc servers
# drpc.servers:
#     - "server1"
#     - "server2"

## Metrics Consumers
## max.retain.metric.tuples
## - task queue will be unbounded when max.retain.metric.tuples is equal or less than 0.
## whitelist / blacklist
## - when none of configuration for metric filter are specified, it'll be treated as 'pass all'.
## - you need to specify either whitelist or blacklist, or none of them. You can't specify both of them.
## - you can specify multiple whitelist / blacklist with regular expression
## expandMapType: expand metric with map type as value to multiple metrics
## - set to true when you would like to apply filter to expanded metrics
## - default value is false which is backward compatible value
## metricNameSeparator: separator between origin metric name and key of entry from map
## - only effective when expandMapType is set to true
# topology.metrics.consumer.register:
#   - class: "org.apache.storm.metric.LoggingMetricsConsumer"
#     max.retain.metric.tuples: 100
#     parallelism.hint: 1
#   - class: "org.mycompany.MyMetricsConsumer"
#     max.retain.metric.tuples: 100
#     whitelist:
#       - "execute.*"
#       - "^__complete-latency$"
#     parallelism.hint: 1
#     argument:
#       - endpoint: "metrics-collector.mycompany.org"
#     expandMapType: true
#     metricNameSeparator: "."

## Cluster Metrics Consumers
# storm.cluster.metrics.consumer.register:
#   - class: "org.apache.storm.metric.LoggingClusterMetricsConsumer"
#   - class: "org.mycompany.MyMetricsConsumer"
#     argument:
#       - endpoint: "metrics-collector.mycompany.org"
#
# storm.cluster.metrics.consumer.publish.interval.secs: 60
```
* 记得建立/root/storm文件夹
* storm.zookeeper.servers是指定zookeeper的服务地址。
因为storm的存储信息在zookeeper上，所以要配置zookeeper的服务地址。如果zookeeper是单机就只用指定一个！
* storm.local.dir 表示存储目录。
Nimbus和Supervisor守护进程需要在本地磁盘上存储一个目录来存储少量的状态（比如jar，confs等等）。可以在每台机器创建，并给于权限。
* nimbus.seeds 表示候选的主机。
worker需要知道那一台机器是主机候选(zookeeper集群是选举制)，从而可以下载 topology jars 和confs。
* supervisor.slots.ports 表示worker 端口。
对于每一个supervisor机器，我们可以通过这项来配置运行多少worker在这台机器上。每一个worker使用一个单独的port来接受消息，这个端口同样定义了那些端口是开放使用的。如果你在这里定义了5个端口，就意味着这个supervisor节点上最多可以运行5个worker。如果定义3个端口，则意味着最多可以运行3个worker。在默认情况下(即配置在defaults.yaml中)，会有有四个workers运行在 6700, 6701, 6702, and 6703端口。
supervisor并不会在启动时就立即启动这四个worker。而是接受到分配的任务时，才会启动，具体启动几个worker也要根据我们Topology在这个supervisor需要几个worker来确定。如果指定Topology只会由一个worker执行，那么supervisor就启动一个worker，并不会启动所有。
使用scp将文件复制到各个节点上。

## **解决storm进程自动结束问题**

按照官网给出的[解决方案](http://storm.apache.org/releases/current/Command-line-client.html)，**`Launches the nimbus daemon. This command should be run under supervision with a tool like daemontools or monit. See Setting up a Storm cluster for more information.`**，我们可以使用daemontools来监控并拉起相关服务。

* 前期准备GCC编译器，yum install gcc即可。
* 到/opt目录，`wget http://cr.yp.to/daemontools/daemontools-0.76.tar.gz`，解压，进入./admin/daemontools-0.76/src，vim error.h，把**`extern int errno;`**替换成**`#include <errno.h>`**，执行package/install命令编译。没有错的话，会出现如下log
```
Copying commands into ./command...  
Creating symlink daemontools -> daemontools-0.76...  
Making command links in /command...  
Making compatibility links in /usr/local/bin...  
Creating /service...  
Adding svscanboot to inittab...  
init should start svscan now. 
```
* 配置启动命令
```
cd /service
mkdir nimbus supervisor ui
cd nimbus
vim run
    #!/bin/bash
    exec 2>&1
    exec /opt/storm/storm1.1/bin/storm nimbus
chmod 755 run
cd ../supervisor
vim run
    #!/bin/bash
    exec 2>&1
    exec /opt/storm/storm1.1/bin/storm supervisor
chmod 755 run
cd ../ui
vim run
    #!/bin/bash
    exec 2>&1
    exec /opt/storm/storm1.1/bin/storm  ui
chmod 755 run
```
* 启动进程
在各个节点上按照自己的规划启动
```
nohup supervise /service/nimbus &
nohup supervise /service/supervisor &
nohup supervise /service/ui &
```

* 如何杀掉被保护的进程
```
ps -ef|grep supervise
```
找到相关的进程，kill -9。然后再jps，再kill -9具体的进程。

## **启动**（不建议这样启动）
在启动之前先确保zookeeper已经正常运行，可以使用jps命令进行查看
master上storm nimbus > /dev/null 2>&1
slave上storm supervisor >/dev/null 2>&1 &
启动完成之后在storm的bin目录下运行 ./storm ui,可以用storm的web ui来监测storm运行情况。

# **Kafka**

## **配置**

**kafka依赖zookeeper**，所以先确保集群已经安装zookeeper并且能够正常启动。
**浪费了一整天的时间debug**结果bug很简单（至少现在集群没有崩溃）

建立目录树 /opt/kafka/kafka2.12
在/root/kafka/kafka-logs/logs建立一个用于存放日志的文件
配置环境变量/etc/profile，添加bin目录
修改配置文件kafka/config/server.properties
1. 修改broker.id **id和zookeeper的myid一致**（应该是这样，这个bug我查了一天），每个主机的id都不一样，每次修改前，需要确认（或者干脆删除）kafka日志文件（/root/kafka/kafka-logs/metaxxxx中的id是否和broker.id一致）
2. 修改zookeeper.connect和zookeeper.connection.timeout.ms

    zookeeper.connect=master:2181,slave1:2181,slave2:2181
    zookeeper.connection.timeout.ms=6000
3. 修改logdir（记得必须先创建文件，kafka不会自己创建文件夹）
4. 修改两处listener（vim使用/listener查找），手动添加hostname（例如master,slave1,slave2），其实按照文档，只需要修改一处即可。
```
# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#    http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

# see kafka.server.KafkaConfig for additional details and defaults

############################# Server Basics #############################

# The id of the broker. This must be set to a unique integer for each broker.
broker.id=0

############################# Socket Server Settings #############################

# The address the socket server listens on. It will get the value returned from
# java.net.InetAddress.getCanonicalHostName() if not configured.
#   FORMAT:
#     listeners = listener_name://host_name:port
#   EXAMPLE:
#     listeners = PLAINTEXT://your.host.name:9092
listeners=PLAINTEXT://master:9092

# Hostname and port the broker will advertise to producers and consumers. If not set,
# it uses the value for "listeners" if configured.  Otherwise, it will use the value
# returned from java.net.InetAddress.getCanonicalHostName().
advertised.listeners=PLAINTEXT://master:9092

# Maps listener names to security protocols, the default is for them to be the same. See the config documentation for more details
#listener.security.protocol.map=PLAINTEXT:PLAINTEXT,SSL:SSL,SASL_PLAINTEXT:SASL_PLAINTEXT,SASL_SSL:SASL_SSL

# The number of threads that the server uses for receiving requests from the network and sending responses to the network
num.network.threads=3

# The number of threads that the server uses for processing requests, which may include disk I/O
num.io.threads=8

# The send buffer (SO_SNDBUF) used by the socket server
socket.send.buffer.bytes=102400

# The receive buffer (SO_RCVBUF) used by the socket server
socket.receive.buffer.bytes=102400

# The maximum size of a request that the socket server will accept (protection against OOM)
socket.request.max.bytes=104857600


############################# Log Basics #############################

# A comma separated list of directories under which to store log files
log.dirs=/root/kafka/kafka-logs

# The default number of log partitions per topic. More partitions allow greater
# parallelism for consumption, but this will also result in more files across
# the brokers.
num.partitions=1

# The number of threads per data directory to be used for log recovery at startup and flushing at shutdown.
# This value is recommended to be increased for installations with data dirs located in RAID array.
num.recovery.threads.per.data.dir=1

############################# Internal Topic Settings  #############################
# The replication factor for the group metadata internal topics "__consumer_offsets" and "__transaction_state"
# For anything other than development testing, a value greater than 1 is recommended for to ensure availability such as 3.
offsets.topic.replication.factor=1
transaction.state.log.replication.factor=1
transaction.state.log.min.isr=1

############################# Log Flush Policy #############################

# Messages are immediately written to the filesystem but by default we only fsync() to sync
# the OS cache lazily. The following configurations control the flush of data to disk.
# There are a few important trade-offs here:
#    1. Durability: Unflushed data may be lost if you are not using replication.
#    2. Latency: Very large flush intervals may lead to latency spikes when the flush does occur as there will be a lot of data to flush.
#    3. Throughput: The flush is generally the most expensive operation, and a small flush interval may lead to excessive seeks.
# The settings below allow one to configure the flush policy to flush data after a period of time or
# every N messages (or both). This can be done globally and overridden on a per-topic basis.

# The number of messages to accept before forcing a flush of data to disk
#log.flush.interval.messages=10000

# The maximum amount of time a message can sit in a log before we force a flush
#log.flush.interval.ms=1000

############################# Log Retention Policy #############################

# The following configurations control the disposal of log segments. The policy can
# be set to delete segments after a period of time, or after a given size has accumulated.
# A segment will be deleted whenever *either* of these criteria are met. Deletion always happens
# from the end of the log.

# The minimum age of a log file to be eligible for deletion due to age
log.retention.hours=168

# A size-based retention policy for logs. Segments are pruned from the log unless the remaining
# segments drop below log.retention.bytes. Functions independently of log.retention.hours.
#log.retention.bytes=1073741824

# The maximum size of a log segment file. When this size is reached a new log segment will be created.
log.segment.bytes=1073741824

# The interval at which log segments are checked to see if they can be deleted according
# to the retention policies
log.retention.check.interval.ms=300000

############################# Zookeeper #############################

# Zookeeper connection string (see zookeeper docs for details).
# This is a comma separated host:port pairs, each corresponding to a zk
# server. e.g. "127.0.0.1:3000,127.0.0.1:3001,127.0.0.1:3002".
# You can also append an optional chroot string to the urls to specify the
# root directory for all kafka znodes.
zookeeper.connect=master:2181,slave1:2181,slave2:2181/kafka

# Timeout in ms for connecting to zookeeper
zookeeper.connection.timeout.ms=6000


############################# Group Coordinator Settings #############################

# The following configuration specifies the time, in milliseconds, that the GroupCoordinator will delay the initial consumer rebalance.
# The rebalance will be further delayed by the value of group.initial.rebalance.delay.ms as new members join the group, up to a maximum of max.poll.interval.ms.
# The default value for this is 3 seconds.
# We override this to 0 here as it makes for a better out-of-the-box experience for development and testing.
# However, in production environments the default value of 3 seconds is more suitable as this will help to avoid unnecessary, and potentially expensive, rebalances during application startup.
group.initial.rebalance.delay.ms=0

delete.topic.enable=true
```

## **启动**
cd /${KAFKA_HOME}
```
bin/kafka-server-start.sh config/server.properties -daemon > /root/kafka/kafka-logs/logs &
```
指定日志的存放地点为/root/kafka/kafka-logs/logs
使用jps命令查看kafka是否配置成功。

# **记一次服务器被黑客攻击**

起因：kafka启动总是异常（kafka进程启动一两分钟后自动退出），日志却没有记录

- [ ] 系统运行情况查看工具top，关于top的介绍点[这里](https://www.cnblogs.com/zhoug2020/p/6336453.html) 
- [ ] 重新配置kafka，检查各个配置项，仍然宕机
- [ ] 重新配置与kafka相关联的zookeeper，仍然宕机
- [ ] 关闭不需要的进程，例如hbase,yarn,storm,hdfs，重启kafka，仍然宕机
- [ ] 重启服务器，重新开启各个进程，顺序为hdfs,yarn,zookeeper,hbase,storm,kafka，仍然宕机
- [ ] 重启服务器，更换kafka版本，仍然宕机
- [ ] 发现kafka总是宕机的服务器cpu占用几乎100%，而master却正常，100%的cpu占用由java进程贡献，具体执行任务未知。
- [ ] google发现，hadoop集群有cpu占用过高的风险，参考[这个](https://linux.cn/article-3183-1.html?pr)链接，怀疑datanode导致cpu占用过高，原因是linux内核内存申请优化对hadoop的副作用。
- [ ] 关闭hadoop相关进程（只剩jps）cpu占用仍然是100%，但是master节点cpu正常，100%的cpu占用由java进程贡献，具体执行任务未知。
- [ ] 尝试启动kafka，master正常，slave失败，slave节点cpu占用仍然是100%
- [ ] 重启所有集群服务器，实时检测cpu动态(top命令），先启动zookeeper，正常，再启动kafka，所有节点正常
- [ ] 挨个启动其他服务。hdfs无影响，yarn无影响，zookeeper无影响，hive无影响,hbase启动后cpu飙升100%，导致kafka宕机,具体导致宕机的进程为regionserver。
- [ ] 启动除了hbase其他所有服务，一切正常。原因未知。
- [ ] 第二天一早服务器宕机
- [ ] 百度重新配置了yarn框架参数
- [ ] 重启服务器仍然宕机
- [ ] 参考[这里](https://community.cloudera.com/t5/Cloudera-Manager-Installation/Yarn-consumes-all-the-CPU-Running-tmp-java-c-tmp-w-conf/td-p/67053)和[这里](https://labitacoranet.wordpress.com/2018/05/16/forensic-analysis-of-a-cryptocurrency-mining-attack-in-a-big-data-cluster/)的链接有理由相信云服务器被黑了。
- [ ] 暂时的解决方案![](http://pbpkien9l.bkt.clouddn.com/18-7-24/63105509.jpg)
- [ ] 咨询腾讯云客服，修改了安全组配置，关闭了8088端口。
![](http://pbpkien9l.bkt.clouddn.com/18-7-24/71953340.jpg)
- [ ] 所有组件运行正常，之前怀疑是hbase的原因是，病毒文件的执行需要一定的时间，而在这段时间里，我刚好启动了hbase，也有可能是病毒文件需要依赖hbase作为数据库？

# **配置eclipse开发环境**

**`以下环境适用于hadoop,storm,kafka开发，hbase和hive还没有测试`**

## 安装配置
* Eclipse软件随意，我选取**`eclipse-java-mars-2-win32-x86_64`**
* 必要的插件
1. hadoop-eclipse-plugin-x.x.x.jar 
插件下载点[这里](https://github.com/HuangDongdong666/Hadoop-eclipse-plugin-2.8.3),或者[这里](https://github.com/winghc/hadoop2x-eclipse-plugin)，区别为支持的版本不同。
2. apache-maven-x.x.x-bin.zip
下载地址点[这里](http://www-eu.apache.org/dist/maven/maven-3/)
配置参考[这个链接](https://blog.csdn.net/u012052268/article/details/78916196)
3. winutils.exe,hadoop.dll
下载地址点[这里](https://github.com/amihalik/hadoop-common-2.6.0-bin)
将这两个文件放在C:\Windows\System32目录下。

* 修改系统环境变量
java环境配置参考[这个链接](https://www.cnblogs.com/eagle6688/p/7873477.html)，推荐使用jdk1.8即java8版本。
System variables里添加HADOOP_HOME，指向hadoop压缩包地址（bin目录上一层），添加MAVEN_HOME（bin目录上一层），

* 配置eclipse连接hadoop
参考链接点[这里](https://blog.csdn.net/u012052268/article/details/78916196)

* 建立java项目或者maven项目都需要正确放置如下文件

1. core-site.xml
2. hdfs-site.xml
3. mapred-site.xml
4. hbase-site.xml

    运行时如果出现`权限问题` ，需要指定JVM用户名称，具体在run configuration里的arguments里面添加-DHADOOP_USER_NAME=root（因为云上的hadoop用户名为root）

* 设置本地ip映射
为了不再代码里使用过多的IP地址，可以采用修改windows中`host文件`的方式来设置ip映射，类似于云上修改/etc/cloud/template/hosts.rexxx的方式。

## maven使用注意事项（建议使用Maven构建项目）
* 指定用户设置settings.xml，路径设置在window->preferences->maven->user settings->global/user settings。为了避免依赖包下载失败，需要在settings.xml里`设置镜像地址`。settings.xml文件如下，好像阿里云的镜像已经不管用了。实际上使用的好像是中央仓库1或者2。
```
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <pluginGroups>
  </pluginGroups>
  <proxies>
  </proxies>
  <servers>
  </servers>
  <mirrors>
     <mirror>
        <id>nexus-aliyun</id>
        <mirrorOf>*</mirrorOf>
        <name>Nexus aliyun</name>
        <url>http://maven.aliyun.com/nexus/content/groups/public</url>
     </mirror> 
          <!-- 中央仓库1 -->
     <mirror>
         <id>repo1</id>
         <mirrorOf>central</mirrorOf>
         <name>Human Readable Name for this Mirror.</name>
         <url>http://repo1.maven.org/maven2/</url>
     </mirror>
     <!-- 中央仓库2 -->
     <mirror>
         <id>repo2</id>
         <mirrorOf>central</mirrorOf>
         <name>Human Readable Name for this Mirror.</name>
         <url>http://repo2.maven.org/maven2/</url>
     </mirror>
  </mirrors>
  <profiles>
  </profiles>
</settings>
```
* maven默认使用J2SE-1.5来构建项目，这和电脑上安装java8不一致，可以在项目pom文件中进行设置
```
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <source>1.8</source>
                <target>1.8</target>
            </configuration>
        </plugin>
    </plugins>
</build>
```
此外，由于设置了别的构建版本，需要配置可执行jre目录。window->preferences->java->installed jres->excution environment，在这个选项卡里点击`J2SE-1.5`和`JavaSE1.8`，在右侧选择相应的jre目录。
![](http://pbpkien9l.bkt.clouddn.com/18-8-1/11398543.jpg)

* 在编写完pom.xml文件后，需要执行maven->update project命令来下载相关的jar包。如果出现了missing artifact xxx错误，请三步走，参考链接点[这里](https://blog.csdn.net/a128953ad/article/details/53289512)
1. 到报错的那个jar包的磁盘地址，看一下有没有lastupdated字样作为后缀的文件，如果有的话，删除该jar包整个文件夹，重新update project。
2. 如果对应磁盘位置里没有上述文件，检查是否有对应的jar包，如果没有的话，到[这里](http://mvnrepository.com/)下载对应的jar包和pom文件，手动放到本地仓库中，然后update project。
3. 如果上述两步没有用的话，百度谷歌看缘分。

* 在添加了kafka依赖包之后，如果有一个叫kafka-avro-serializerxxx.jar的文件如果报错的话，解决方案点[这里](https://stackoverflow.com/questions/43488853/confluent-maven-repository-not-working)

* 使用maven编译时，使用cmd进入项目位置，哪里有pom文件就cd到哪里，之后先执行**`mvn clean`**来清理项目，再使用**`mvn package`**进行打包。生成的jar包在项目的target文件夹里，`不要使用`开头有origin字样的jar包

* 附一份可用的开发storm+kafka+hdfs的**`pom.xml`**，这个文件里需要注意以下几个地方：
1. 使用maven-shade-plugin而不是maven-assembly-plugin来构建项目。原因看[这里](http://storm.apache.org/releases/1.1.2/storm-hdfs.html)
2. 对于hadoop,storm,kafka依赖项而言，**`指定版本`**尤为重要。特别注意的是，hadoop2.2，storm1.0，kafka0.10是非常重要的分水岭。之上和之下的版本尽量不要混用。
3. 所有的dependency尽量使用**`provided`**作为scope参数，例如如果storm-kafka这一个dependency如果不使用provided，那么编译时将会出现错误:
    ```
    [ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.1:compile (default-compile) on project maventest: Compilation failure: Compilation failure:
    [ERROR] /D:/EclipseWorkspace/maventest/src/main/java/cn/colony/cloud/stormhdfs/StormToHDFS.java:[17,34] package org.apache.storm.hdfs.bolt does not exist
    ```
    报错的编译插件为maven-compiler-plugin，和我们的环境没有半点关系，所以极难找错。（花了我两天时间）
    ```
    <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
      <modelVersion>4.0.0</modelVersion>
      <groupId>cn.colony</groupId>
      <artifactId>maventest</artifactId>
      <version>1.0.0</version>
      <build>
            <plugins>
                <plugin>
        			<groupId>org.apache.maven.plugins</groupId>
        			<artifactId>maven-shade-plugin</artifactId>
        			<version>2.4.1</version>
        			<configuration>
        				<source>1.8</source>
        				<target>1.8</target>
           			    <createDependencyReducedPom>false</createDependencyReducedPom>
        			</configuration>
        			<executions>
            			<execution>
                			<phase>package</phase>
                			<goals>
                		    	<goal>shade</goal>
                			</goals>
                			<configuration>
               		    		<transformers>
               		        		<transformer
                 	 	                implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                 		       		<transformer
                		                implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                		            	<mainClass>cn.colony.cloud.stormhdfs.MyKafkaTopology</mainClass>
                		        	</transformer>
                 		   		</transformers>
                			</configuration>
            			</execution>
        			</executions>
    			</plugin>
    			
    			<plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <configuration>
                        <source>1.8</source>
                        <target>1.8</target>
                    </configuration>
                </plugin>
            </plugins>
     	</build>
     	
     	<dependencies>
      	<dependency>
        	<groupId>org.apache.storm</groupId>
        	<artifactId>storm-core</artifactId>
        	<version>1.1.1</version>
        	<scope>provided</scope>
    	</dependency>
    	<dependency>
            <groupId>org.apache.storm</groupId>
            <artifactId>storm-hbase</artifactId>
            <version>1.1.1</version>
            <scope>provided</scope>
        </dependency>
    	<dependency>
        	<groupId>org.apache.storm</groupId>
        	<artifactId>storm-kafka-client</artifactId>
        	<version>1.1.1</version>
        	<scope>provided</scope>
    	</dependency>
    	<dependency>
        	<groupId>org.apache.storm</groupId>
        	<artifactId>storm-kafka</artifactId>
        	<version>1.1.1</version>
        	<scope>provided</scope>
    	</dependency>	
    	<dependency>
        	<groupId>org.apache.kafka</groupId>
        	<artifactId>kafka_2.10</artifactId>
        	<version>0.10.2.1</version>
        	<exclusions>
            	<exclusion>
                	<groupId>org.apache.zookeeper</groupId>
                	<artifactId>zookeeper</artifactId>
            	</exclusion>
            	<exclusion>
                	<groupId>log4j</groupId>
                	<artifactId>log4j</artifactId>
            	</exclusion>
        	</exclusions>
    	</dependency>
    	<dependency>
        	<groupId>org.apache.kafka</groupId>
        	<artifactId>kafka-clients</artifactId>
        	<version>0.10.2.1</version>
    	</dependency>
    	<dependency>
    	    <groupId>org.apache.storm</groupId>
    	    <artifactId>storm-hdfs</artifactId>
    	    <version>1.1.1</version>
    	    <scope>provided</scope>
    	</dependency>
        <dependency>
        	<groupId>org.apache.hadoop</groupId>
        	<artifactId>hadoop-client</artifactId>
        	<version>2.8.0</version>
        	<exclusions>
            	<exclusion>
                	<groupId>org.slf4j</groupId>
                	<artifactId>slf4j-log4j12</artifactId>
            	</exclusion>
        	</exclusions>
    	</dependency>
    	<dependency>
        	<groupId>org.apache.hadoop</groupId>
        	<artifactId>hadoop-hdfs</artifactId>
        	<version>2.8.0</version>
        	<exclusions>
            	<exclusion>
                	<groupId>org.slf4j</groupId>
                	<artifactId>slf4j-log4j12</artifactId>
            	</exclusion>
        	</exclusions>
    	</dependency>
      </dependencies>
    </project>
    ```

# **使用hadoop**

## 安装后测试hadoop

1. 把本地的文件上传到hadoop的hdfs文件系统中，hadoop fs -put xxx hdfs://test1:9000/（最后一个/不要省略，表示放在根目录下）
2. 将本地文件删除,rm -rf xxx；然后从hdfs文件系统中恢复文件。hadoop fs -get hdfs://test1:9000/xxx（文件的路径）
3. 使用mapreduce跑hadoop自带的样例，例如计算圆周率。/share里面有个/hadoop/mapreduce，里面有个examples的jar包，使用hadoop jar（正常的java是使用java jar）hadoop jar hadoop-mapreduce-examples-2.8.4.jar pi 5 6（5和6是pi这个程序的参数）（5，6在腾讯云上跑不了，换成2，3，减少计算量）
4. 跑一个字符统计的程序，首先需要把数据放到集群上去，可以使用hadoop命令创建目录，hadoop fs -mkdir xxx，创建好的目录可以在web端进行访问，hadoop jar xxx wordcount /inputdir /outputdir

## HDFS机制简介

（真简介，深入探究自行解决）

* hdfs通过分布式集群存储文件，为客户端提供了一个web访问方式，提供了一个虚拟目录结构，例如在ip:50070上看到的目录实际上并不存在
* 文件被存储到集群时会被切分为block
* 文件的block存放在若干datanode上
* hdfs文件系统中的文件与真实的block之间的映射关系由namenode管理
* 可以配置每一个block的副本数量，提高并发能力和可靠性
* 50070端口查看namenode状态http://ip:50070
* 50075端口查看datanode状态
* 50090端口查看secondarynamenode
* 50030 端口，查看JobTracker
* 50060 端口，查看TaskTracker

## HDFS的shell命令

* 查看帮助
```
hadoop fs -help
```
* 文件操作帮助
```
hadoop fs（故意写错让系统进行提示）
```
* 上传
```
hadoop fs -put PathOfLinux PathOfHDFS
```
* 查看文件内容
```
hadoop fs -cat PathOfHDFS
```
* 查看文件列表
```
hadoop fs -ls /
```
* 下载文件
```
hadoop fs -get PathOfHDFS PathOfLinux
```
* 修改文件权限
```
hadoop fs -chmod xxx FilePath
```

## NameNode元数据管理机制简介
NameNode 的作用是管理文件目录结构，是管理数据节点的。名字节点维护两套数据，一套是文件目录与数据块之间的关系，另一套是数据块与节点之间的关系。前一套数据是静态的，是存放在磁盘上的，通过fsimage 和edits 文件来维护；后一套数据是动态的，不持久化到磁盘的，每当集群启动的时候，会自动建立这些信息。

## RPC机制
- [ ] 挖坑，日后填

## Mapreduce框架

### 问题引入
![](http://pbpkien9l.bkt.clouddn.com/18-7-13/55418114.jpg)
map+reduce机制
![](http://pbpkien9l.bkt.clouddn.com/18-7-13/39826730.jpg)
上图用于统计超大文本中的qq.com数量，每个map统计一部分，汇总到reduce中。

### MR的执行流程

* 客户端提交一个mr的jar包给JobClient(提交方式：hadoop jar ...)
* JobClient通过RPC和JobTracker进行通信，返回一个存放jar包的地址（HDFS）和jobId
* client将jar包写入到HDFS当中(path = hdfs上的地址 + jobId)
* 开始提交任务(任务的描述信息，不是jar, 包括jobid，jar存放的位置，配置信息等等)
* JobTracker进行初始化任务
* 读取HDFS上的要处理的文件，开始计算输入分片，每一个分片对应一个MapperTask
* TaskTracker通过心跳机制领取任务（任务的描述信息）
* 下载所需的jar，配置文件等
* TaskTracker启动一个java child子进程，用来执行具体的任务（MapperTask或ReducerTask）
* 将结果写入到HDFS当中

原理示意图：
![](http://pbpkien9l.bkt.clouddn.com/18-7-13/18360811.jpg)
从图中可以看出来，reduce是在map执行之后才执行的，reduce需要等待所有的map都计算出了结果才能进行reduce（汇总，不是减少的意思）

### 实现hadoop包中自带的测试样例wordcount
![](http://pbpkien9l.bkt.clouddn.com/18-7-13/95152141.jpg)
1. 编写WCMapper
```
package cn.colony.hadoop.mr.wordcount;

import java.io.IOException;

import org.apache.commons.lang.StringUtils;
import org.apache.hadoop.io.LongWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Mapper;


//四个泛型前两个指定mapper输入数据的类型，KEYIN是输入的Key的类型，VALUEIN是输入的value的类型
//map和reduce的数据输入输出都是用key-value对的形式进行的
//默认情况下，框架传送给我们的mapper的输入数据中，key是要处理的文本中一行的起始偏移量，这一行的内容作为value
public class WCMapper extends Mapper<LongWritable,Text,Text,LongWritable>{

	//mapreduce框架每读一行数据就调用一次这个方法
	@Override
	protected void map(LongWritable key,Text value,Context context) throws IOException,InterruptedException{
		//具体的业务逻辑就写在这个函数中，函数所需要的数据已经由框架传递过来，在参数 key和value中
		//key是要处理的文本中一行的起始偏移量，这一行的内容作为value
		
		//将这一行的内容转换成String类型，将文本按照特定的字符进行切分
		String line = value.toString();
		String[] words = StringUtils.split(line, " ");
		//遍历并发送给框架（数据从框架中来，送到框架中去）
		for (String word : words){
			context.write(new Text(word), new LongWritable(1));
		}
	}
}
```
2. 编写WCReducer
```
package cn.colony.hadoop.mr.wordcount;

import java.io.IOException;

import org.apache.hadoop.io.LongWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Reducer;

public class WCReducer extends Reducer<Text, LongWritable, Text, LongWritable>{
	//框架在map处理完成之后，将所有的key-value对缓存，然后传递一个组，调用一次reduce方法
	//<hello,{1,1,1,.....,1}>
	@Override
	protected void reduce(Text key, Iterable<LongWritable> values, Context context)
			throws IOException,InterruptedException{
		long count = 0;
		for (LongWritable value:values){
			count += value.get();
		}
		//输出这一个单词的统计结果
		
		context.write(key, new LongWritable(count));
	}
}

```
3. 编写WCRunner
```
package cn.colony.hadoop.mr.wordcount;

import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.LongWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

public class WCRunner {
	//用来描述一个特定的作业
	//比如该作业使用哪个类作为逻辑处理中的map，哪些是reduce
	//指定该作业要处理的数据所在的路径
	//指定该作业输出的结果放到哪里
	public static void main(String[] args) throws Exception{
		Configuration conf = new Configuration();
		Job wcjob = Job.getInstance(conf);
		
		//设置整个job所使用的类在哪个jar包里
		wcjob.setJarByClass(WCRunner.class);
		
		//本job使用的map和reduce的类
		wcjob.setMapperClass(WCMapper.class);
		wcjob.setReducerClass(WCReducer.class);
		
		//reduce的输出
		wcjob.setOutputKeyClass(Text.class);
		wcjob.setOutputValueClass(LongWritable.class);
		
		wcjob.setMapOutputKeyClass(Text.class);
		wcjob.setMapOutputValueClass(LongWritable.class);
		
		//输入数据的路径
		FileInputFormat.setInputPaths(wcjob, new Path("/wc/srcdata"));
		
		//输出数据的路径
		FileOutputFormat.setOutputPath(wcjob, new Path("/wc/output"));
		
		//将job提交给集群
		wcjob.waitForCompletion(true);
	}
}
```
注意使用hadoop jar运行的时候必须指定主类的全路径

## **yarn框架**

### YARN主体框架机制

![](http://pbpkien9l.bkt.clouddn.com/18-7-14/8363691.jpg)
步骤说明：
1. hadoop接收到wc.jar包准备执行wc.jar的代码，集群首先启动RunJar进程，该进程向resource manager申请一个job
2. resource manager响应申请，返回信息给RunJar进程，该信息包含该job相关资源的提交路径和一个唯一的jobID
3. RunJar接收到resource manager的响应后向hdfs提交相关资源
4. 提交完毕之后，RunJar会向resource manager汇报结果
5. resource manager将job加入任务队列（集群同时可能有很多job在运行）
6. node manager 根据心跳机制和resource manager 通信，当发现有新任务时，向resource manager领取任务
7. yarn框架为领取了任务的node manager分配运行资源，例如CPU，内存资源
8. yarn让resource manager在分配的资源区域内启动mapreduceAppMaster（MRAppMaster）用于管理mapreduce
9. node manager在启动了MRAppMaster之后向resource manager注册
10. MRAppManager在各个领取了任务的node manager上运行map task（yarn child进程），
11. map task完成之后MRAppMaster启动reduce task
12. 整个job完成之后，MRAppMaster向resource manager提交相关信息并注销自己
![](http://pbpkien9l.bkt.clouddn.com/18-7-14/4756617.jpg)

### 实现流量统计样例

**这个样例的重点在于可以自定义一个数据结构，从而能够处理更复杂的信息**

* 自定义数据类型FlowBean.class

```
package cn.colony.hadoop.mr.flowsum;

import java.io.DataInput;
import java.io.DataOutput;
import java.io.IOException;

import org.apache.hadoop.io.Writable;

public class FlowBean implements Writable {
	
	private String phoneNB;
	private long upFlow;
	private long downFlow;
	private long sumFlow;
	
	//在反序列化时，反射机制需要调用一个空参数的构造函数，所以需要显示定义
	public FlowBean(){}
	
	//为了对象初始化方便，加入一个带参数的构造函数
	public FlowBean(String phoneNB, long upFlow, long downFlow) {
		this.phoneNB = phoneNB;
		this.upFlow = upFlow;
		this.downFlow = downFlow;
		this.sumFlow = upFlow + downFlow;
	}

	/**
	 * 从数据流中反序列化出对象的数据
	 */
	@Override
	public void readFields(DataInput in) throws IOException {
		//按照序列化时的顺序进行反序列化
		phoneNB = in.readUTF();
		upFlow = in.readLong();
		downFlow = in.readLong();
		sumFlow = in.readLong();
	}

	/**
	 * 将对象数据序列化到流中，
	 * jdk中自带的序列化机制带有冗余（相对于hadoop而言）
	 * jdk中的序列化携带了类的继承信息，Hadoop值关心对象本身的信息，不携带类继承信息
	 */
	@Override
	public void write(DataOutput out) throws IOException {
		out.writeUTF(phoneNB);
		out.writeLong(upFlow);
		out.writeLong(downFlow);
		out.writeLong(sumFlow);
	}

	
	@Override
	public String toString() {
		return ""+upFlow+"\t"+downFlow+"\t"+sumFlow;
	}

	public String getPhoneNB() {
		return phoneNB;
	}
	public void setPhoneNB(String phoneNB) {
		this.phoneNB = phoneNB;
	}
	public long getUpFlow() {
		return upFlow;
	}
	public void setUpFlow(long upFlow) {
		this.upFlow = upFlow;
	}
	public long getDownFlow() {
		return downFlow;
	}
	public void setDownFlow(long downFlow) {
		this.downFlow = downFlow;
	}
	public long getSumFlow() {
		return sumFlow;
	}
	public void setSumFlow(long sumFlow) {
		this.sumFlow = sumFlow;
	}
}
```

* 实现mapper

```
package cn.colony.hadoop.mr.flowsum;

import java.io.IOException;

import org.apache.commons.lang.StringUtils;
import org.apache.hadoop.io.LongWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Mapper;

/**
 * FlowBean是自定义的数据类型，要在hadoop之间各个节点时间传输，应该遵循hadoop序列化机制
 * 就必须实现hadoop序列化的接口
 * @author ColonyAlbert
 *
 */
public class FlowSumMapper extends Mapper<LongWritable, Text, Text, FlowBean>{

	//读取日志中的一行数据，切分各个字段，抽取出需要的字段：手机号、上行流量、下行流量。
	//封装成k-v对发送出去
	@Override
	protected void map(LongWritable key, Text value, Mapper<LongWritable, Text, Text, FlowBean>.Context context)
			throws IOException, InterruptedException {
		String line = value.toString();
		String[] fields = StringUtils.split(line,"\t");
		//根据具体的数据定义字段的index，拿到字段
		String phoneNB = fields[1];
		long upFlow = Long.parseLong(fields[7]);
		long downFlow = Long.parseLong(fields[8]);
		
		//封装成k-v进行传输
		//reducer就会收到一个phoneNB，接着好多FlowBean这样的数据
		context.write(new Text(phoneNB), new FlowBean(phoneNB,upFlow,downFlow));
		
	}
	
}
```
* 实现reducer
```
package cn.colony.hadoop.mr.flowsum;

import java.io.IOException;

import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Reducer;

public class FlowSumReducer extends Reducer<Text, FlowBean, Text, FlowBean>{

	//框架每传递一组数据<12334234,{FlowBean,FlowBean,FlowBean...}>
	//遍历values进行累加求和再输出
	@Override
	protected void reduce(Text key, Iterable<FlowBean> values, Reducer<Text, FlowBean, Text, FlowBean>.Context context)
			throws IOException, InterruptedException {
		
		long upFlowCounter = 0;
		long downFlowCounter = 0;
		
		for (FlowBean bean:values){
			upFlowCounter += bean.getUpFlow();
			downFlowCounter += bean.getDownFlow();
		}
		context.write(key, new FlowBean(key.toString(), upFlowCounter, downFlowCounter));
	}

}
```
* 实现runner
```
package cn.colony.hadoop.mr.flowsum;

import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.conf.Configured;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;
import org.apache.hadoop.util.Tool;
import org.apache.hadoop.util.ToolRunner;


public class FlowSumRunner extends Configured implements Tool{

	@Override
	public int run(String[] args) throws Exception {
		Configuration conf = new Configuration();
		Job job = Job.getInstance(conf);
		
		job.setJarByClass(FlowSumRunner.class);
		
		job.setMapperClass(FlowSumMapper.class);
		job.setReducerClass(FlowSumReducer.class);
		
		job.setMapOutputKeyClass(Text.class);
		job.setMapOutputValueClass(FlowBean.class);
		job.setOutputKeyClass(Text.class);
		job.setOutputValueClass(FlowBean.class);
		
		FileInputFormat.setInputPaths(job, new Path(args[0]));
		FileOutputFormat.setOutputPath(job, new Path(args[1]));
		
		if (job.waitForCompletion(true) == true) return 0;
		else return 1;
	}

	public static void main(String[] args) throws Exception{
		int result = ToolRunner.run(new Configuration(), new FlowSumRunner(), args);
		System.exit(result);
	}
}
```
其余的步骤和wordcount没有区别，先上传jar包，再在hdfs集群里建立相关文件夹，使用hadoop jar运行jar包，再将结果get到本地查看。


# **使用Hive**

## 建表
create table table_name(id int, name string, storage string, price double)（建立新的表）
row format delimited
fields termiated by '\t'（指定按照什么分隔符分割文本得到对应的表的键值，这里是tab，还可以是,）
stored as sequencefile（表对应的文件的存储格式，这里是sequencefile，还有textfile
![](http://pbpkien9l.bkt.clouddn.com/18-7-16/17460253.jpg)

## 导入数据
load data local inpath 'path to filename' into table tablename（这里是本地文件，也可以是hdfs文件）

## 查询数据
    * select * from tablename;
    ![](http://pbpkien9l.bkt.clouddn.com/18-7-17/8877229.jpg)
    * select count(*) from tablename;
    耗时操作没跑出来。

## 用上传方式导入数据
直接用hadoop fs -put filepath/file tablepath，相当于直接将表数据当作文件上传到hdfs文件，hive照样可以读取表数据
**如果上传的数据不能和表的键相对应，那么会出现什么情况**缺少的键值会被当做null，多余的键值将会被舍弃

## 从hive的工作目录外面导入数据
之前的数据导入都是将文件放到hive/warehouse里面来进行数据的导入，如果数据不再hive的工作目录下呢？
![](http://pbpkien9l.bkt.clouddn.com/18-7-17/61884338.jpg)
上图说明，uuu.data现在是存放在/根目录下
![](http://pbpkien9l.bkt.clouddn.com/18-7-17/1687823.jpg)
hive面对外部数据仍然能够导入数据，但是这个时候hdfs的根目录下面的uuu.data已经没有了，而是自动地被剪切到hive/warehouse对应的表文件夹下。
**这样带来的问题是，数据会被强行地挪位置，对于一些依赖该数据路径工作的代码而言，是致命的错误**所以hive支持**external table**

## 建立external table（区别上一条）
![](http://pbpkien9l.bkt.clouddn.com/18-7-17/86208640.jpg)
![](http://pbpkien9l.bkt.clouddn.com/18-7-17/28880829.jpg)
建立external表并指定路径，在hdfs上可以查看原来的文件位置并没有改变，hive的工作目录里也没有添加新的数据**drop内部表的时候，整个表的文件都没有了，元数据也删了，但是drop外部表的时候，表内容仍然有，但是表没有了，类似于hive里的外部表只是一个链接**

## 从已有表的基础上建立新的表
![](http://pbpkien9l.bkt.clouddn.com/18-7-17/62847251.jpg)
创建出来的表会按照创建时候的命令自动索引数据并存储

## 更多语法
```
set hive.cli.print.header=true;

CREATE TABLE page_view(viewTime INT, userid BIGINT,
     page_url STRING, referrer_url STRING,
     ip STRING COMMENT 'IP Address of the User')
 COMMENT 'This is the page view table'
 PARTITIONED BY(dt STRING, country STRING)
 ROW FORMAT DELIMITED
   FIELDS TERMINATED BY '\001'
STORED AS SEQUENCEFILE;   TEXTFILE

//sequencefile
create table tab_ip_seq(id int,name string,ip string,country string) 
    row format delimited
    fields terminated by ','
    stored as sequencefile;
insert overwrite table tab_ip_seq select * from tab_ext;

//create & load
create table tab_ip(id int,name string,ip string,country string) 
    row format delimited
    fields terminated by ','
    stored as textfile;
load data local inpath '/home/hadoop/ip.txt' into table tab_ext;

//external
CREATE EXTERNAL TABLE tab_ip_ext(id int, name string,
     ip STRING,
     country STRING)
 ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
 STORED AS TEXTFILE
 LOCATION '/external/hive';

// CTAS  用于创建一些临时表存储中间结果
CREATE TABLE tab_ip_ctas
   AS
SELECT id new_id, name new_name, ip new_ip,country new_country
FROM tab_ip_ext
SORT BY new_id;

//insert from select   用于向临时表中追加中间结果数据
create table tab_ip_like like tab_ip;

insert overwrite table tab_ip_like
    select * from tab_ip;

//CLUSTER <--相对高级一点，你可以放在有精力的时候才去学习>
create table tab_ip_cluster(id int,name string,ip string,country string)
clustered by(id) into 3 buckets;

load data local inpath '/home/hadoop/ip.txt' overwrite into table tab_ip_cluster;
set hive.enforce.bucketing=true;
insert into table tab_ip_cluster select * from tab_ip;

select * from tab_ip_cluster tablesample(bucket 2 out of 3 on id); 

//PARTITION
create table tab_ip_part(id int,name string,ip string,country string) 
    partitioned by (part_flag string)
    row format delimited fields terminated by ',';
    
load data local inpath '/home/hadoop/ip.txt' overwrite into table tab_ip_part
     partition(part_flag='part1');
    
    
load data local inpath '/home/hadoop/ip_part2.txt' overwrite into table tab_ip_part
     partition(part_flag='part2');

select * from tab_ip_part;

select * from tab_ip_part  where part_flag='part2';
select count(*) from tab_ip_part  where part_flag='part2';


alter table tab_ip change id id_alter string;
ALTER TABLE tab_cts ADD PARTITION (partCol = 'dt') location '/external/hive/dt';

show partitions tab_ip_part;
   
//write to hdfs
insert overwrite local directory '/home/hadoop/hivetemp/test.txt' select * from tab_ip_part where part_flag='part1';    
insert overwrite directory '/hiveout.txt' select * from tab_ip_part where part_flag='part1';

//array 
create table tab_array(a array<int>,b array<string>)
row format delimited
fields terminated by '\t'
collection items terminated by ',';

示例数据
tobenbrone,laihama,woshishui     13866987898,13287654321
abc,iloveyou,itcast     13866987898,13287654321


select a[0] from tab_array;
select * from tab_array where array_contains(b,'word');
insert into table tab_array select array(0),array(name,ip) from tab_ext t; 

//map
create table tab_map(name string,info map<string,string>)
row format delimited
fields terminated by '\t'
collection items terminated by ';'
map keys terminated by ':';

示例数据：
fengjie			age:18;size:36A;addr:usa
furong	    age:28;size:39C;addr:beijing;weight:180KG


load data local inpath '/home/hadoop/hivetemp/tab_map.txt' overwrite into table tab_map;
insert into table tab_map select name,map('name',name,'ip',ip) from tab_ext; 

//struct
create table tab_struct(name string,info struct<age:int,tel:string,addr:string>)
row format delimited
fields terminated by '\t'
collection items terminated by ','

load data local inpath '/home/hadoop/hivetemp/tab_st.txt' overwrite into table tab_struct;
insert into table tab_struct select name,named_struct('age',id,'tel',name,'addr',country) from tab_ext;

//cli shell
hive -S -e 'select country,count(*) from tab_ext' > /home/hadoop/hivetemp/e.txt  
有了这种执行机制，就使得我们可以利用脚本语言（bash shell,python）进行hql语句的批量执行

select * from tab_ext sort by id desc limit 5;

select a.ip,b.book from tab_ext a join tab_ip_book b on(a.name=b.name);

//UDF
select if(id=1,first,no-first),name from tab_ext;

hive>add jar /home/hadoop/myudf.jar;
hive>CREATE TEMPORARY FUNCTION my_lower AS 'org.dht.Lower';
select my_upper(name) from tab_ext;  
```

# **使用HBase**

hbase不提供表的关联，处理表之间关系的能力弱。如果需要处理很复杂的逻辑关系，不适合hbase

HIVE和HBASE`区别`点[这里](https://www.cnblogs.com/justinzhang/p/4273470.html)
HBASE的运行**`必须`**依赖zookeeper

## HBase表结构

### 常规表结构
![](http://pbpkien9l.bkt.clouddn.com/18-7-18/95025599.jpg)
表的字段是事先定义好的，如果想临时添加字段，就必须改变整个表结构，既麻烦，也浪费了存储空间。
### HBASE表结构
![](http://pbpkien9l.bkt.clouddn.com/18-7-18/43268302.jpg)
定义表的时候，没有列，而是列族。插入数据时，列族中可以存储任意多个列（KV，列名&列值）
要查询某一个字段的值，需要指定的坐标：表名->行键->列族(ColumnFamily)：列名(Qualifier)->版本。如果不指定版本，那么默认最新版本的值。
巨大的表被切分为很多个region，region放在服务器上，这些服务器被称为region server。
![](http://pbpkien9l.bkt.clouddn.com/18-8-13/12745203.jpg)
上图有两个table1的region，一个table2的region。每个region被存放在hdfs上，称为一个HFile。
事实上，为了数据存取方便，往往region server和datanode运行在同一台机器上。
为了管理很多region server，Hbase提供了HMaster机制，它不负责存储表数据，而是管理region server的状态，并负责负载均衡。
## 表寻址机制
![](http://pbpkien9l.bkt.clouddn.com/18-7-18/35526679.jpg)
root表由zookeeper（zookeeper **`必须`** 使用三台及以上节点组成集群才能真正发挥作用）来管理，因此**HBase的使用必须依赖集群**

## HBase系统架构

![](http://pbpkien9l.bkt.clouddn.com/18-7-19/70989668.jpg)

**MenStore是HBase支持高速随机访问的关键**，它把当前最热（频次最高的）数据放在MenStore里。

## HBase Shell操作

```
COMMAND GROUPS:
  Group name: general
  Commands: status, table_help, version, whoami

  Group name: ddl
  Commands: alter, alter_async, alter_status, create, describe, disable, disable_all, drop, drop_all, enable, enable_all, exists, get_table, is_disabled, is_enabled, list, locate_region, show_filters

  Group name: namespace
  Commands: alter_namespace, create_namespace, describe_namespace, drop_namespace, list_namespace, list_namespace_tables

  Group name: dml
  Commands: append, count, delete, deleteall, get, get_counter, get_splits, incr, put, scan, truncate, truncate_preserve

  Group name: tools
  Commands: assign, balance_switch, balancer, balancer_enabled, catalogjanitor_enabled, catalogjanitor_run, catalogjanitor_switch, close_region, compact, compact_rs, flush, major_compact, merge_region, move, normalize, normalizer_enabled, normalizer_switch, split, trace, unassign, wal_roll, zk_dump

  Group name: replication
  Commands: add_peer, append_peer_tableCFs, disable_peer, disable_table_replication, enable_peer, enable_table_replication, list_peers, list_replicated_tables, remove_peer, remove_peer_tableCFs, set_peer_tableCFs, show_peer_tableCFs

  Group name: snapshots
  Commands: clone_snapshot, delete_all_snapshot, delete_snapshot, list_snapshots, restore_snapshot, snapshot

  Group name: configuration
  Commands: update_all_config, update_config

  Group name: quotas
  Commands: list_quotas, set_quota

  Group name: security
  Commands: grant, list_security_capabilities, revoke, user_permission

  Group name: procedures
  Commands: abort_procedure, list_procedures

  Group name: visibility labels
  Commands: add_labels, clear_auths, get_auths, list_labels, set_auths, set_visibility

SHELL USAGE:
Quote all names in HBase Shell such as table and column names.  Commas delimit
command parameters.  Type <RETURN> after entering a command to run it.
Dictionaries of configuration used in the creation and alteration of tables are
Ruby Hashes. They look like this:

  {'key1' => 'value1', 'key2' => 'value2', ...}

and are opened and closed with curley-braces.  Key/values are delimited by the
'=>' character combination.  Usually keys are predefined constants such as
NAME, VERSIONS, COMPRESSION, etc.  Constants do not need to be quoted.  Type
'Object.constants' to see a (messy) list of all constants in the environment.

If you are using binary keys or values and need to enter them in the shell, use
double-quote'd hexadecimal representation. For example:

  hbase> get 't1', "key\x03\x3f\xcd"
  hbase> get 't1', "key\003\023\011"
  hbase> put 't1', "test\xef\xff", 'f1:', "\x01\x33\x40"

The HBase shell is the (J)Ruby IRB with the above HBase-specific commands added.
For more on the HBase Shell, see http://hbase.apache.org/book.html
```

* 建表
```
create 'table_name',{NAME=>'name',VERSIONS=>1},{NAME=>'name'}
```
![](http://pbpkien9l.bkt.clouddn.com/18-7-19/47264634.jpg)

* 查看表信息
```
describe 'table_name'
```
![](http://pbpkien9l.bkt.clouddn.com/18-7-19/83932266.jpg)

* 更多shell命令
点[这里](https://blog.csdn.net/szzt_lingpeng/article/details/78151777)和[这里](http://www.cnblogs.com/nexiyi/p/hbase_shell.html)

**`shell 脚本不是很方便`**，建议使用java api

## HBase+Eclipse

配置eclipse的时候注意必要的xml属性文件，建议使用maven。
如果没有使用maven，而是使用自己添加依赖的形式的话，项目配置完了之后的目录树长这样：
![](http://pbpkien9l.bkt.clouddn.com/18-7-20/60916276.jpg)
样例代码（代码的注释还没有写）
更多**`关于JUnit使用`**的介绍点[这里](http://wiki.jikexueyuan.com/project/junit/)
```
package cn.colony.cloudhadoop.hbase;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.hbase.Cell;
import org.apache.hadoop.hbase.HBaseConfiguration;
import org.apache.hadoop.hbase.HColumnDescriptor;
import org.apache.hadoop.hbase.HTableDescriptor;
import org.apache.hadoop.hbase.MasterNotRunningException;
import org.apache.hadoop.hbase.ZooKeeperConnectionException;
import org.apache.hadoop.hbase.client.Admin;
import org.apache.hadoop.hbase.client.Connection;
import org.apache.hadoop.hbase.client.ConnectionFactory;
import org.apache.hadoop.hbase.client.Get;
import org.apache.hadoop.hbase.client.Put;
import org.apache.hadoop.hbase.client.Result;
import org.apache.hadoop.hbase.client.ResultScanner;
import org.apache.hadoop.hbase.client.Scan;
import org.apache.hadoop.hbase.client.Table;
import org.apache.hadoop.hbase.filter.BinaryComparator;
import org.apache.hadoop.hbase.filter.BinaryPrefixComparator;
import org.apache.hadoop.hbase.filter.ByteArrayComparable;
import org.apache.hadoop.hbase.filter.ColumnPrefixFilter;
import org.apache.hadoop.hbase.filter.CompareFilter.CompareOp;
import org.apache.hadoop.hbase.filter.FamilyFilter;
import org.apache.hadoop.hbase.filter.Filter;
import org.apache.hadoop.hbase.filter.MultipleColumnPrefixFilter;
import org.apache.hadoop.hbase.filter.PrefixFilter;
import org.apache.hadoop.hbase.filter.QualifierFilter;
import org.apache.hadoop.hbase.filter.RegexStringComparator;
import org.apache.hadoop.hbase.filter.RowFilter;
import org.apache.hadoop.hbase.filter.SingleColumnValueFilter;
import org.apache.hadoop.hbase.filter.SubstringComparator;
import org.apache.hadoop.hbase.util.Bytes;
import org.junit.Before;
import org.junit.Test;
import org.apache.hadoop.hbase.TableName;

public class HbaseDemo {
	
	private Configuration testConf = null;
	
	@Before
	public void init(){
		testConf = HBaseConfiguration.create();
	}
	
	@Test
	public void testCreate() throws MasterNotRunningException, ZooKeeperConnectionException, IOException{
		Connection connection = ConnectionFactory.createConnection();
		Admin admin = connection.getAdmin();
		TableName name = TableName.valueOf("testTable");
		HTableDescriptor desc = new HTableDescriptor(name);
		HColumnDescriptor cd = new HColumnDescriptor("baseInfo");
		desc.addFamily(cd);
		admin.createTable(desc);
		admin.close();
	}
	
	@Test
	public void testDrop() throws MasterNotRunningException, ZooKeeperConnectionException, IOException{
		Connection connection = ConnectionFactory.createConnection();
		Admin admin = connection.getAdmin();
		TableName tablename = TableName.valueOf("testTable");
		admin.disableTable(tablename);
		admin.deleteTable(tablename);
		admin.close();
	}

	@Test
	public void testPut() throws IOException, Exception{
		Connection connection = ConnectionFactory.createConnection();
		Table table = connection.getTable(TableName.valueOf("testTable"));
		Put p = new Put(Bytes.toBytes("rk001"));//行键
		p.addColumn(Bytes.toBytes("baseInfo"), Bytes.toBytes("name"), Bytes.toBytes("dingqimin"));
		table.put(p);
		table.close();
		
	}
	
	@Test
	public void testInsert() throws IOException{
		
		Connection connection = ConnectionFactory.createConnection();
		Table table = connection.getTable(TableName.valueOf("testTable"));
		
		//不要使用String.getBytes()，可能会出现编码错误
		Put name = new Put(Bytes.toBytes("rk001"));//行键
		name.addColumn(Bytes.toBytes("baseInfo"), Bytes.toBytes("name"), Bytes.toBytes("one"));
		
		Put age = new Put(Bytes.toBytes("rk001"));//行键
		age.addColumn(Bytes.toBytes("baseInfo"), Bytes.toBytes("age"), Bytes.toBytes("6"));
		
		ArrayList<Put> puts = new ArrayList<>();
		puts.add(name);
		puts.add(age);
			
		table.put(puts);
		table.close();
	}
	
	@Test
	public void testGet() throws IOException{
		Connection connection = ConnectionFactory.createConnection();
		Table table = connection.getTable(TableName.valueOf("testTable"));
		Get get = new Get(Bytes.toBytes("rk001"));
//		get.setMaxVersions(3);
		Result result = table.get(get);
		List<Cell> cells = result.listCells();
		//使用 CellUtil.getRowByte(Cell, int)会有乱码
		for (Cell cell:cells){
			System.out.println(Bytes.toString(cell.getRow()));
			System.out.println(Bytes.toString(cell.getFamily()));
			System.out.println(Bytes.toString(cell.getQualifier()));
			System.out.println(Bytes.toString(cell.getValue()));
		}
		table.close();
	}
	
	@Test
	public void testScan() throws IOException{
		Connection connection = ConnectionFactory.createConnection();
		Table table = connection.getTable(TableName.valueOf("testTable"));
		Scan scan = new Scan(Bytes.toBytes("person_rk_bj_zhang_000001"), Bytes.toBytes("person_rk_bj_zhang_000002"));
		
		//前缀过滤器----针对行键
		Filter filter = new PrefixFilter(Bytes.toBytes("rk"));
		
		//行过滤器
		ByteArrayComparable rowComparator = new BinaryComparator(Bytes.toBytes("person_rk_bj_zhang_000001"));
		RowFilter rf = new RowFilter(CompareOp.LESS_OR_EQUAL, rowComparator);
		
		/**
         * 假设RowKey格式为：创建日期_发布日期_ID_TITLE
         * 目标：查找  发布日期  为  2014-12-21  的数据
         */
        rf = new RowFilter(CompareOp.EQUAL , new SubstringComparator("_2014-12-21_"));
		
		
		//单值过滤器 1 完整匹配字节数组
		new SingleColumnValueFilter("base_info".getBytes(), "name".getBytes(), CompareOp.EQUAL, "zhangsan".getBytes());
		//单值过滤器2 匹配正则表达式
		ByteArrayComparable comparator = new RegexStringComparator("zhang.");
		new SingleColumnValueFilter("info".getBytes(), "NAME".getBytes(), CompareOp.EQUAL, comparator);

		//单值过滤器2 匹配是否包含子串,大小写不敏感
		comparator = new SubstringComparator("wu");
		new SingleColumnValueFilter("info".getBytes(), "NAME".getBytes(), CompareOp.EQUAL, comparator);

		//键值对元数据过滤-----family过滤----字节数组完整匹配
        FamilyFilter ff = new FamilyFilter(
                CompareOp.EQUAL , 
                new BinaryComparator(Bytes.toBytes("base_info"))   //表中不存在inf列族，过滤结果为空
                );
        //键值对元数据过滤-----family过滤----字节数组前缀匹配
        ff = new FamilyFilter(
                CompareOp.EQUAL , 
                new BinaryPrefixComparator(Bytes.toBytes("inf"))   //表中存在以inf打头的列族info，过滤结果为该列族所有行
                );
		
        
       //键值对元数据过滤-----qualifier过滤----字节数组完整匹配
        
        filter = new QualifierFilter(
                CompareOp.EQUAL , 
                new BinaryComparator(Bytes.toBytes("na"))   //表中不存在na列，过滤结果为空
                );
        filter = new QualifierFilter(
                CompareOp.EQUAL , 
                new BinaryPrefixComparator(Bytes.toBytes("na"))   //表中存在以na打头的列name，过滤结果为所有行的该列数据
        		);
		
        //基于列名(即Qualifier)前缀过滤数据的ColumnPrefixFilter
        filter = new ColumnPrefixFilter("na".getBytes());
        
        //基于列名(即Qualifier)多个前缀过滤数据的MultipleColumnPrefixFilter
        byte[][] prefixes = new byte[][] {Bytes.toBytes("na"), Bytes.toBytes("me")};
        filter = new MultipleColumnPrefixFilter(prefixes);
 
        //为查询设置过滤条件
        scan.setFilter(filter);
        
        
		scan.addFamily(Bytes.toBytes("base_info"));
		ResultScanner scanner = table.getScanner(scan);
		for(Result r : scanner){
			/**
			for(KeyValue kv : r.list()){
				String family = new String(kv.getFamily());
				System.out.println(family);
				String qualifier = new String(kv.getQualifier());
				System.out.println(qualifier);
				System.out.println(new String(kv.getValue()));
			}
			*/
			//直接从result中取到某个特定的value
			byte[] value = r.getValue(Bytes.toBytes("base_info"), Bytes.toBytes("name"));
			System.out.println(new String(value));
		}
		table.close();
	}
	
	public static void createTable(String tableName, String[] familyNames, int[] maxVersions, Configuration conf) throws MasterNotRunningException, ZooKeeperConnectionException, IOException{
		Connection connection = ConnectionFactory.createConnection();
		Admin admin = connection.getAdmin();
		TableName tablename = TableName.valueOf(tableName);
		HTableDescriptor desc = new HTableDescriptor(tablename);
		for (int index = 0; index<familyNames.length; index++){
			HColumnDescriptor cd = new HColumnDescriptor(familyNames[index]);
			cd.setMaxVersions(maxVersions[index]);
			desc.addFamily(cd);
		}
		admin.createTable(desc);
		admin.close();
	}
	
	public static void dropTable(String tableName, Configuration conf) throws MasterNotRunningException, ZooKeeperConnectionException, IOException{
		Connection connection = ConnectionFactory.createConnection();
		Admin admin = connection.getAdmin();
		TableName tablename = TableName.valueOf(tableName);
		admin.disableTable(tablename);
		admin.deleteTable(tablename);
		admin.close();
	}
	
	public static void putData(String tableName, String rowKey, String columnFamily, String qualifier, String value, Configuration conf) throws IOException{
		Connection connection = ConnectionFactory.createConnection();
		Table table = connection.getTable(TableName.valueOf("testTable"));
		Put p = new Put(Bytes.toBytes(rowKey));
		p.addColumn(columnFamily.getBytes(), qualifier.getBytes(), value.getBytes());
		table.put(p);
		table.close();
	}
	

	
	public static void main(String[] args) throws MasterNotRunningException, ZooKeeperConnectionException, IOException{
		Configuration myConf = HBaseConfiguration.create();
//		String tableName = "testTable";
//		String[] familyNames = {"baseInfo","extraInfo"};
//		int[] maxVersions = {2, 2};
//		createTable(tableName, familyNames, maxVersions, myConf);
		dropTable("testTable", myConf);
	}
}

```

# **Hive整合Hbase**

* 版本兼容性：
![](http://pbpkien9l.bkt.clouddn.com/18-8-4/44777601.jpg)

* 在hive-site.xml文件中添加，如果使用2181这个默认端口的话，2181可以不写
```
<property>
    <name>hbase.zookeeper.quorum</name>
    <value>master:2181,slave1:2181,slave2:2181</value>
</property>
```

* 拷贝一些必要的jar包
从hbase/lib中拷贝一些jar到hive/lib中
1. hbase-protocal-xxx.jar
2. hbase-server-xxx.jar
3. hbase-client-xxx.jar
4. hbase-common-xxx.jar
5. 有test.jar的话也拷贝一下

* 在hbase里建表并添加测试数据
```
create 'student',{NAME=>'info'},{NAME=>'data'}
put 'student','rk0001','info:age','15'
put 'student','rk0001','info:name','zhangsan'
put 'student','rk0002','info:age','15'
put 'student','rk0002','info:name','lisi'
put 'student','rk0003','info:age','18'
put 'student','rk0003','info:name','wanger'
由于非关系型数据库的优越性，下面可以再自由插入新的列
put 'student','rk0001','data:date','11'
put 'student','rk0002','data:date','22'
put 'student','rk0003','data:date','33'
scan 'student'
```
![](http://pbpkien9l.bkt.clouddn.com/18-8-4/84156548.jpg)

* 在hive里建立映射关系
```
    > CREATE EXTERNAL TABLE hive_student (key string, name string, age string, data string)
    > STORED BY 'org.apache.hadoop.hive.hbase.HBaseStorageHandler'
    > WITH SERDEPROPERTIES ("hbase.columns.mapping" = ":key,info:name,info:age,data:date")
    > TBLPROPERTIES ("hbase.table.name" = "student");
```

* 使用hive操作表，支持HQL(HBase本身不支持)
```
select * from hive_student;
select * from hive_student where age >= 16;
```

* 更多操作点[这里](https://blog.csdn.net/qq_20641565/article/details/55212334)和[这里](https://www.cnblogs.com/zhaobingqing/p/8295632.html)

# **使用Storm**

（实时数据流处理，不缓存）
官网介绍：
Apache Storm is a free and open source distributed **`realtime computation system`**. Storm makes it easy to reliably process unbounded streams of data, doing for realtime processing what **`Hadoop did for batch processing`**. 

与其他架构组合示意图：
![](http://pbpkien9l.bkt.clouddn.com/18-7-23/38634375.jpg)

storm一般结合数据库或者消息队列来应用。消息队列是数据源，数据库是结果存放目的地。

## 基本概念
**Topologies** 拓扑，也称为一个任务
**Spouts** 拓扑的消息源
**Bolts** 拓扑的处理逻辑单元
**Tuple**消息元组
**Streams** 流
**Stream groupings** 流的分组策略
**Tasks** 任务处理单元
**Executor** 工作线程
**Workers** 工作进程
**Configuration** topology配置

* 一个topo描述了整个storm集群的部件组成和连接方式，如下图，spout组件是整个集群的输入（后面会看到kafka的consumer可以作为一个spout，从而`storm和kafka可以结合在一起`），输入的信息流会经过定义好的bolt组件，bolt之间`并发`，处理完消息之后，会传送到下一级bolt或者集群输出。一级bolt与另一级bolt之间的`连接方式可以自定义`，有按字段定义连接，也有按随机方式划分等等。 
![](http://pbpkien9l.bkt.clouddn.com/18-7-21/53904861.jpg)

* 集群物理结构（这里需要三台），nimbus节点作为主节点起着协调作用，**`它不能宕机，或者说宕机后要能够立即拉起并恢复工作`**，supervisor节点受nimbus节点管理，负责具体的计算任务。在配置文件中可以配置一个从节点最多可以有多少个**`worker`**，每一个worker里会根据代码的指定或者集群自己的自适应来生成**`executor`**来执行具体的**`task`**，这些worker,executor都是`分布式`的。
![](http://pbpkien9l.bkt.clouddn.com/18-7-21/50522293.jpg)

## storm java demo

![](http://pbpkien9l.bkt.clouddn.com/18-7-22/90491708.jpg)
任务场景，数据是一些手机品牌的名字，小写流式输入，先转换成大写，再添加日期，最后输出。

* RandomWordSpout.java作为数据源的输入，注意这里使用的低版本storm，`高版本需要重新进行依赖包的import`。
    ```
    package cn.colony.cloud.storm;
    
    import java.util.Map;
    import java.util.Random;
    
    import backtype.storm.spout.SpoutOutputCollector;
    import backtype.storm.task.TopologyContext;
    import backtype.storm.topology.OutputFieldsDeclarer;
    import backtype.storm.topology.base.BaseRichSpout;
    import backtype.storm.tuple.Fields;
    import backtype.storm.tuple.Values;
    import backtype.storm.utils.Utils;
    
    
    public class RandomWordSpout extends BaseRichSpout{
    
    	private static final long serialVersionUID = -927405933479827173L;
    	private SpoutOutputCollector collector;
    	//模拟一些数据
    	String[] words = {"iphone","xiaomi","mate","sony","sumsung","moto","meizu"};
    		
    	//告诉代码如何不断获取信息流
    	@Override
    	public void nextTuple() {
    		// TODO Auo-generated method stub
    		Random random = new Random();
    		int index = random.nextInt(words.length);
    		
    		String goodName = words[index];
    		
    		//将商品名称封装成tuple然后发送给下一个组件,emit方法在QT GUI的信号-槽机制的时候也用到
    		//注意，这里可声明多个字段
    		collector.emit(new Values(goodName));
    		//collector还可以指定流路径
    		//collector.emit(streamId, tuple)
    		
    		Utils.sleep(500);
    	}
    
    	//初始化方法，在spout组件实例化时调用一次
    	@Override
    	public void open(Map conf, TopologyContext context, SpoutOutputCollector collector) {
    		// TODO Auto-generated method stub
    		this.collector = collector;
    	}
    
    	//声明输出到tuple的数据类型
    	@Override
    	public void declareOutputFields(OutputFieldsDeclarer declarer) {
    		// TODO Auto-generated method stub
    		//注意，这里可以声明多个字段，但是要和collector.emit方法对应
    		//declarer.declare(new Fields("orignname","id","price"));
    		declarer.declare(new Fields("orignname"));
    		//同样，declare可以指定流
    		//declarer.declareStream(String arg0, Fields arg1);
    	}
    }
    
    ```

* UpperBolt.java将得到的数据流变成大写，`使用高版本同样需要重新导入包`。
    ```
    package cn.colony.cloud.storm;
    
    import backtype.storm.topology.BasicOutputCollector;
    import backtype.storm.topology.OutputFieldsDeclarer;
    import backtype.storm.topology.base.BaseBasicBolt;
    import backtype.storm.tuple.Fields;
    import backtype.storm.tuple.Tuple;
    import backtype.storm.tuple.Values;
    
    public class UpperBolt extends BaseBasicBolt{
    
    	private static final long serialVersionUID = 7761803499934346929L;
    
    	//业务处理逻辑
    	@Override
    	public void execute(Tuple tuple, BasicOutputCollector collector) {
    		// TODO Auto-generated method stub
    		//先获取到上一个组件传递过来的数据,数据在tuple里面，按照索引值来取
    		String godName = tuple.getString(0);
    		
    		//将商品名转换成大写
    		String godName_upper = godName.toUpperCase();
    		
    		//将转换完成的商品名发送出去
    		//其实应该emit一个tuple，但是Values是Tuple的一个子类，所以可以直接传Values
    		collector.emit(new Values(godName_upper));
    	}
    
    	@Override
    	public void declareOutputFields(OutputFieldsDeclarer declarer) {
    		// TODO Auto-generated method stub
    		declarer.declare(new Fields("uppername"));
    	}
    }
    ```

* SuffixBolt.java将上一步的结果加上日期。
    ```
    package cn.colony.cloud.storm;
    
    import java.io.FileWriter;
    import java.io.IOException;
    import java.util.Map;
    import java.util.UUID;
    
    import backtype.storm.task.TopologyContext;
    import backtype.storm.topology.BasicOutputCollector;
    import backtype.storm.topology.OutputFieldsDeclarer;
    import backtype.storm.topology.base.BaseBasicBolt;
    import backtype.storm.tuple.Tuple;
    
    
    public class SuffixBolt extends BaseBasicBolt{
    
    	private static final long serialVersionUID = 2567257599496393226L;
    	FileWriter fileWriter = null;
    	
    	@Override
    	public void prepare(Map stormConf, TopologyContext context) {
    		// TODO Auto-generated method stub
    		try {
    			fileWriter = new FileWriter("D:\\"+UUID.randomUUID());
    		} catch (IOException e) {
    			throw new RuntimeException(e);
    		}
    	}
    	@Override
    	public void execute(Tuple tuple, BasicOutputCollector collector) {
    		// TODO Auto-generated method stub
    		//先拿到上一个组件发送过来的商品名称
    		String upper_name = tuple.getString(0);
    		String suffix_name = upper_name + "_itisok";
    		
    		try {
    			fileWriter.write(suffix_name);
    			fileWriter.write("\n");
    			fileWriter.flush();
    			
    		} catch (IOException e) {
    			throw new RuntimeException(e);
    		}
    	}
    
    	@Override
    	public void declareOutputFields(OutputFieldsDeclarer arg0) {
    		// TODO Auto-generated method stub
    	}
    }
    ```

* 最后使用TopoMain.java来构建整个topo
    ```
    package cn.colony.cloud.storm;
    
    import backtype.storm.Config;
    import backtype.storm.LocalCluster;
    import backtype.storm.StormSubmitter;
    import backtype.storm.generated.StormTopology;
    import backtype.storm.topology.TopologyBuilder;
    
    /**
     * 组织各个处理组件形成一个完整的处理流程，就是所谓的topology(类似于mapreduce程序中的job)
     * 并且将该topology提交给storm集群去运行，topology提交到集群后就将永无休止地运行，除非人为或者异常退出
     *
     */
    public class TopoMain {
    
    	
    	public static void main(String[] args) throws Exception {
    		
    		TopologyBuilder builder = new TopologyBuilder();
    		
    		//将我们的spout组件设置到topology中去 
    		//parallelism_hint ：4  表示用4个excutor来执行这个组件
    		//setNumTasks(8) 设置的是该组件执行时的并发task数量，也就意味着1个excutor会运行2个task
    		builder.setSpout("randomspout", new RandomWordSpout(), 4).setNumTasks(8);
    		
    		//将大写转换bolt组件设置到topology，并且指定它接收randomspout组件的消息
    		//.shuffleGrouping("randomspout")包含两层含义：
    		//1、upperbolt组件接收的tuple消息一定来自于randomspout组件
    		//2、randomspout组件和upperbolt组件的大量并发task实例之间收发消息时采用的分组策略是随机分组shuffleGrouping
    		builder.setBolt("upperbolt", new UpperBolt(), 4).shuffleGrouping("randomspout");
    		
    		//将添加后缀的bolt组件设置到topology，并且指定它接收upperbolt组件的消息
    		builder.setBolt("suffixbolt", new SuffixBolt(), 4).shuffleGrouping("upperbolt");
    		
    		//用builder来创建一个topology
    		StormTopology demotop = builder.createTopology();
    		
    		
    		//配置一些topology在集群中运行时的参数
    		Config conf = new Config();
    		//这里设置的是整个demotop所占用的槽位数，也就是worker的数量
    		conf.setNumWorkers(4);
    		conf.setDebug(true);
    		//ack机制可以防止某一个任务执行失败而导致整个事务执行的失败，类似网络通信里的ack机制
    		conf.setNumAckers(0);
    		
    		//将这个topology提交给storm集群运行
    		StormSubmitter.submitTopology("demotopo", conf, demotop);
    //		
    //		LocalCluster cluster = new LocalCluster();
    //        cluster.submitTopology("demotopo", conf, builder.createTopology());
    	}
    }
    ```



![](http://pbpkien9l.bkt.clouddn.com/18-7-22/32794830.jpg)
除了上面提到的两种，还有很多
![](http://pbpkien9l.bkt.clouddn.com/18-7-22/52446554.jpg)

![](http://pbpkien9l.bkt.clouddn.com/18-7-22/99958099.jpg)

## 常用shell命令

* storm ui
* storm jar jar-name main-class
* storm list
* storm kill topology-name

## 学会查看日志
storm的日志在/${STORM_HOME}/logs里，master和slaved的日志是分开的。不管storm集群发生了什么，一定要先看日志。（血的教训）

## 进阶
分布式共享锁
事务topology实现机制
框架整合
数据入：flume/activeMQ/**`kafka`**(分布式消息队列系统)
数据出：redis/**`hbase`**/mysql cluster

# **使用KAFKA**

## 基本概念

* kafka是一个分布式的消息缓存系统
* kafka集群中的服务器叫做broker
* kafka有两种客户端，producer（消息生产者），consumer（消息消费者），客户端（两种）与kafka服务器之间使用tcp通信
* kafka中不同业务系统的消息可以通过topic进行区分，而且每一个消息topic都会被分区，以分担消息读写的负载
* 每一个分区可以有多个副本，防止数据的丢失
* 如果某个分区中的数据需要更新，必须通过该分区所有副本中的leader来更新
* 消费者可以分组，比如有两个消费者AB，共同消费一个topic:testTopic，AB所消费的消息不会重复，比如testTopic中有100个消息，编号为0-99，如果A消费0-49，那么B就消费50-99。消费者在消费时可以指定消息的起始偏移量
* kafka架构图：
![](http://pbpkien9l.bkt.clouddn.com/18-7-23/9446417.jpg)
producer是数据源，比如flume架构，consumer是数据的输出，例如storm架构。

* kafka服务器支持消息的分主题、分区。不同的子系统可以使用不同的主题。分区的意义在于负载均衡。
![](http://pbpkien9l.bkt.clouddn.com/18-7-23/72996702.jpg)

## kafka shell

* 创建话题
```
bin/kafka-topics.sh --create --zookeeper master:2181 --replication-factor 3 --partitions 1 --topic mytopics
```
创建的话题名称是有要求的`Due to limitations in metric names, topics with a period ('.') or underscore ('_') could collide. To avoid issues it is best to use either, but not both.`

* 如果在zookeeper里指定了kafka的目录，例如/kafka，那么在用shell进行topic操作的时候，需要指定被操作的topic所属的zookeeper目录，例如bin/kafka-topics.sh --create --zookeeper master:2181 **`/kafka`** --replication-factor 3 --partitions 1 --topic mytopics。（因为**`kafka的集群化是归zookeeper管的`**）

* 列出当前话题
```
bin/ kafka-topics.sh --list --zookeeper master:2181,slave1:2181,slave2:2181
```
* 删除话题
```
kafka-topics.sh --delete --zookeeper master:2181 --topic mytopics
```
注意由控制台的提示：`Note: This will have no impact if delete.topic.enable is not set to true.`可知，需要修改一下server.properties文件，在最后一行加上delete.topic.enable=true

* 创建一个生产者
```
kafka-console-producer.sh --broker-list master:9092 --topic t_test
```
* 创建一个消费者
```
kafka-console-consumer.sh --zookeeper master:2181 --from-beginning --topic t_test
```
* 查看话题状态信息
```
kafka-topics.sh --describe --zookeeper master:2181 --topic t_test
```
![](http://pbpkien9l.bkt.clouddn.com/18-7-24/57483869.jpg)
isr表示现在处于同步状态的broker，如果杀掉某一台服务器，例如杀掉leader:0的服务器，也就是0号服务器：master中的kafka进程。执行kill -9 pid
![](http://pbpkien9l.bkt.clouddn.com/18-7-24/99270596.jpg)
kafka会立即进行容灾处理，同时，生产和消费并不受影响。
再次恢复kafka进程，三台服务器又会立即同步。
![](http://pbpkien9l.bkt.clouddn.com/18-7-24/66970256.jpg)

## kafka java demo

推荐使用maven来构建项目，如果没有使用maven，导入kafka压缩包里的libs中的jar包即可
![](http://pbpkien9l.bkt.clouddn.com/18-7-24/62834406.jpg)

### 生产者样例

配置说明

* bootstrap.servers： kafka的地址。
* acks:消息的确认机制，默认值是0。
* acks=0 ：如果设置为0，生产者不会等待kafka的响应。
* acks=1 ：这个配置意味着kafka会把这条消息写到本地日志文件中，但是不会等待集群中其他机器的成功响应。 
* acks=all ：这个配置意味着leader会等待所有的follower同步完成。这个确保消息不会丢失，除非kafka集群中所有机器挂掉。这是最强的可用性保证。
* retries：配置为大于0的值的话，客户端会在消息发送失败时重新发送。
* batch.size:当多条消息需要发送到同一个分区时，生产者会尝试合并网络请求。这会提高client和生产者的效率。
* key.serializer: 键序列化，默认org.apache.kafka.common.serialization.StringDeserializer。
* value.deserializer:值序列化，默认org.apache.kafka.common.serialization.StringDeserializer。

添加完配置之后，producer就可以生产数据，使用producer.send()方法。传入的参数为topic,key,value。如果topic在kafka集群中还没有被创建，那么便会自动创建一个新的topic（新建的topic各个属性我不知道）
```
package cn.colony.cloudhadoop.kafka;

import java.util.Properties;

import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.common.serialization.StringSerializer;

public class ProducerDemo {

	public static void main(String[] args) throws InterruptedException{
		Properties props = new Properties();//配置项
		props.put("bootstrap.servers", "master:9092,slave1:9092,slave2:9092");//使用新的API指定kafka集群位置
		props.put("acks", "all");
        props.put("retries", 0);
        props.put("batch.size", 16384);
        props.put("key.serializer", StringSerializer.class.getName());
        props.put("value.serializer", StringSerializer.class.getName());
		KafkaProducer<String, String> producer = new KafkaProducer<String, String>(props);
		
		String messageStr = null;
		for (int i = 1;i<1000;i++){
			Thread.sleep(50);
			messageStr = "hello, this is "+i+"th message";
			producer.send(new ProducerRecord<String, String>("t_topic","Message",messageStr));
		}
		producer.close();
	}
}
```

### 消费者样例

配置说明

* bootstrap.servers： kafka的地址。
* group.id：组名 不同组名可以重复消费。例如你先使用了组名A消费了kafka的1000条数据，但是你还想再次进行消费这1000条数据，并且不想重新去产生，那么这里你只需要更改组名就可以重复消费了。
* enable.auto.commit：是否自动提交，默认为true。
* auto.commit.interval.ms: 从poll(拉)的回话处理时长。
* session.timeout.ms:超时时间。
* max.poll.records:一次最大拉取的条数。
* auto.offset.reset：消费规则，默认earliest 。 
* earliest: 当各分区下有已提交的offset时，从提交的offset开始消费；无提交的offset时，从头开始消费 。 
* latest: 当各分区下有已提交的offset时，从提交的offset开始消费；无提交的offset时，消费新产生的该分区下的数据 。 
* none: topic各分区都存在已提交的offset时，从offset后开始消费；只要有一个分区不存在已提交的offset，则抛出异常。
* key.serializer: 键序列化，默认org.apache.kafka.common.serialization.StringDeserializer。
* value.deserializer:值序列化，默认org.apache.kafka.common.serialization.StringDeserializer。

首先订阅一个topic，consumer就可以开始消费数据。
```
package cn.colony.cloudhadoop.kafka;

import java.util.Arrays;
import java.util.Properties;

import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.common.errors.InterruptException;
import org.apache.kafka.common.serialization.StringDeserializer;

public class ConsumerDemo implements Runnable{
	private final KafkaConsumer<String, String> consumer;
	private ConsumerRecords<String, String> msgList;
	private final String topic;
	private static final String GROUDID = "groupA";
	
	public ConsumerDemo(String topicName){
		Properties props = new Properties();
		props.put("bootstrap.servers", "master:9092,slave1:9092,slave2:9092");
        props.put("group.id", GROUDID);
        props.put("enable.auto.commit", "true");
        props.put("auto.commit.interval.ms", "1000");
        props.put("session.timeout.ms", "30000");
        props.put("auto.offset.reset", "earliest");
        props.put("key.deserializer", StringDeserializer.class.getName());
        props.put("value.deserializer", StringDeserializer.class.getName());
        this.consumer = new KafkaConsumer<String, String>(props);
        this.topic = topicName;
        this.consumer.subscribe(Arrays.asList(topic));
	}
	
	@Override
	public void run(){
		int messageNum = 1;
		try{
			for (;;){
				msgList = consumer.poll(500);
				if (msgList!=null && msgList.count()>0){
					for (ConsumerRecord<String, String> record : msgList){
						if (messageNum % 50 ==0){
							System.out.println(messageNum+"=receive: key = " + record.key() + ", value = " + record.value()+" offset==="+record.offset());
						}
						if (messageNum % 1000 == 0)
							break;
						messageNum++;
					}
				}
				else{
					Thread.sleep(1000);
				}
			}
		}
		catch (InterruptedException e){
			e.printStackTrace();
		}
		finally{
			consumer.close();
		}
	}
	
	public static void main(String[] args){
		ConsumerDemo demo = new ConsumerDemo("t_topic");
		Thread thread = new Thread(demo);
		thread.start();
	}
}
```

### 运行说明
在eclipse中使用两个控制台查看输出，由于先前的配置，可以在本地通过代码来监测云服务器集群中的运行情况。生产者生产出的消息可以被消费者消费。
两个控制台分别对应不同Java程序输出的方法点[这里](https://blog.csdn.net/dear_alice_moon/article/details/78274538)

# **各个组件的整合**

在基于Hadoop平台的很多应用场景中，我们需要对数据进行离线和实时分析，离线分析可以很容易地借助于Hive来实现统计分析，但是对于实时的 需求Hive就不合适了。实时应用场景可以使用Storm，它是一个实时处理系统，它为实时处理类应用提供了一个计算模型，可以很容易地进行编程处理。为 了统一离线和实时计算，一般情况下，我们都希望将离线和实时计算的数据源的集合统一起来作为输入，然后将数据的流向分别经由实时系统和离线分析系统，分别进行分析处理，这时我们可以考虑将数据源（如使用Flume收集日志）直接连接一个消息中间件，如Kafka，可以整合 Flume+Kafka，Flume作为消息的Producer，生产的消息数据（日志数据、业务请求数据等等）发布到Kafka中，然后通过订阅的方 式，使用Storm的Topology作为消息的Consumer，在Storm集群中分别进行如下两个需求场景的处理：

* 直接使用Storm的Topology对数据进行实时分析处理
* 整合Storm+HDFS，将消息处理后写入HDFS进行离线分析处理

## 出现的一些问题

使用本地包来建立项目的话，各种包很混杂，版本不一，所以建议使用maven建立项目，从[这个](http://mvnrepository.com/)网站上找到包后，添加相应的dependency到pom文件中。添加完成之后右击项目，使用maven->update project来更新项目。

在进行新的topo测试时，先彻底删除kafka，storm，zookeeper下所有的相关文件。（相当于整个系统是新的）

* 出现kill: sending signal to 23543 failed: No such process的报错时，参考[这个](https://stackoverflow.com/questions/48564120/storm-supervisor-displaying-message-kill-sending-signal-to-23543-failed-no-su)链接来解决。

* ![](http://pbpkien9l.bkt.clouddn.com/18-7-29/71452089.jpg)
参考[这个](https://github.com/abhinavg6/Kafka-Storm-Conscomp/issues/1)链接来解决。

* java.lang.NoClassDefFoundError: Could not initialize class org.apache.log4j.Log4jLoggerFactory 参考[这个](https://blog.csdn.net/u010003835/article/details/52288606?locationNum=15)以及[这个](https://blog.csdn.net/duyuanhai/article/details/51136022)还有[这个](https://blog.csdn.net/ouyang111222/article/details/49700733)链接来解决

* 上述的错误只是凤毛麟角，很多错误当场解决后没有及时记录便遗忘了。

* 强烈建议**使用maven构建项目**，然后将本地所有的包和集群中（注意，是**`所有`**主机）storm/lib下的**`包同步`**，集群中少的，就从maven仓库中复制进去。

* 出现任何问题都要看storm的log，目录在storm安装目录下的Logs文件夹下。注意找准端口号。

* **`不要设置过大的并发度。内存吃不消。`**

## storm+kafka

**`到这一步的时候，我还没有用maven来构建项目，事后证明尽量使用maven`**
如下是构建这个项目的时候使用到的**`jar包列表`**
1. kafka_xxx-xxx.jar
2. kafka-client-xxx.jar
3. storm-kafka-xxx.jar
4. json-simple-xxx.jar
5. guava-xxx.jar
6. curator-client-xxx.jar
7. curator-framework-xxx.jar
8. storm-kafka-client-xxx.jar（放在extlib文件夹里）
9. 有其他的话按照报错信息添加依赖包

### 样例代码

（注释还没有写）
```
package cn.colony.cloud.stormkafka;

import java.util.Arrays;
import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;
import java.util.Map.Entry;
import java.util.concurrent.atomic.AtomicInteger;

import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;

import backtype.storm.Config;
import backtype.storm.LocalCluster;
import backtype.storm.StormSubmitter;
import backtype.storm.generated.AlreadyAliveException;
import backtype.storm.generated.InvalidTopologyException;
import backtype.storm.spout.SchemeAsMultiScheme;
import backtype.storm.task.OutputCollector;
import backtype.storm.task.TopologyContext;
import backtype.storm.topology.OutputFieldsDeclarer;
import backtype.storm.topology.TopologyBuilder;
import backtype.storm.topology.base.BaseRichBolt;
import backtype.storm.tuple.Fields;
import backtype.storm.tuple.Tuple;
import backtype.storm.tuple.Values;
import storm.kafka.BrokerHosts;
import storm.kafka.KafkaSpout;
import storm.kafka.SpoutConfig;
import storm.kafka.StringScheme;
import storm.kafka.ZkHosts;

public class MyKafkaTopology {
	 
    public static class KafkaWordSplitter extends BaseRichBolt {

         private static final Log LOG = LogFactory.getLog(KafkaWordSplitter.class);
         private static final long serialVersionUID = 886149197481637894L;
         private OutputCollector collector;
         
         @Override
         public void prepare(Map stormConf, TopologyContext context,
                   OutputCollector collector) {
              this.collector = collector;              
         }

         @Override
         public void execute(Tuple input) {
              String line = input.getString(0);
              LOG.info("RECV[kafka -> splitter] " + line);
              String[] words = line.split("\\s+");
              for(String word : words) {
                   LOG.info("EMIT[splitter -> counter] " + word);
                   collector.emit(input, new Values(word, 1));
              }
              collector.ack(input);
         }

         @Override
         public void declareOutputFields(OutputFieldsDeclarer declarer) {
              declarer.declare(new Fields("word", "count"));         
         }
         
    }
    
    public static class WordCounter extends BaseRichBolt {

         private static final Log LOG = LogFactory.getLog(WordCounter.class);
         private static final long serialVersionUID = 886149197481637894L;
         private OutputCollector collector;
         private Map<String, AtomicInteger> counterMap;
         
         @Override
         public void prepare(Map stormConf, TopologyContext context,
                   OutputCollector collector) {
              this.collector = collector;    
              this.counterMap = new HashMap<String, AtomicInteger>();
         }

         @Override
         public void execute(Tuple input) {
              String word = input.getString(0);
              int count = input.getInteger(1);
              LOG.info("RECV[splitter -> counter] " + word + " : " + count);
              AtomicInteger ai = this.counterMap.get(word);
              if(ai == null) {
                   ai = new AtomicInteger();
                   this.counterMap.put(word, ai);
              }
              ai.addAndGet(count);
              collector.ack(input);
              LOG.info("CHECK statistics map: " + this.counterMap);
         }

         @Override
         public void cleanup() {
              LOG.info("The final result:");
              Iterator<Entry<String, AtomicInteger>> iter = this.counterMap.entrySet().iterator();
              while(iter.hasNext()) {
                   Entry<String, AtomicInteger> entry = iter.next();
                   LOG.info(entry.getKey() + "\t:\t" + entry.getValue().get());
              }
              
         }

         @Override
         public void declareOutputFields(OutputFieldsDeclarer declarer) {
              declarer.declare(new Fields("word", "count"));         
         }
    }
    
    public static void main(String[] args) throws AlreadyAliveException, InvalidTopologyException, InterruptedException {
         String zks = "master:2181,slave1:2181,slave2:2181";
         String topic = "my-replicated-topic5";
         String zkRoot = "/storm"; // default zookeeper root configuration for storm
         String id = "word";
         
         BrokerHosts brokerHosts = new ZkHosts(zks,"/kafka/brokers");
         SpoutConfig spoutConf = new SpoutConfig(brokerHosts, topic, zkRoot, id);
         spoutConf.scheme = new SchemeAsMultiScheme(new StringScheme());
         spoutConf.forceFromStart = false;
         spoutConf.zkServers = Arrays.asList(new String[] {"master", "slave1", "slave2"});
         spoutConf.zkPort = 2181;
         
         TopologyBuilder builder = new TopologyBuilder();
         builder.setSpout("kafka-reader", new KafkaSpout(spoutConf), 1);
         builder.setBolt("word-splitter", new KafkaWordSplitter(), 1).shuffleGrouping("kafka-reader");
         builder.setBolt("word-counter", new WordCounter()).fieldsGrouping("word-splitter", new Fields("word"));
         
         Config conf = new Config();
         
         String name = MyKafkaTopology.class.getSimpleName();
         if (args != null && args.length > 0) {
              // Nimbus host name passed from command line
              conf.put(Config.NIMBUS_HOST, args[0]);
              conf.setNumWorkers(3);
              StormSubmitter.submitTopologyWithProgressBar(name, conf, builder.createTopology());
         } else {
              conf.setMaxTaskParallelism(3);
              LocalCluster cluster = new LocalCluster();
              cluster.submitTopology(name, conf, builder.createTopology());
              Thread.sleep(60000);
              cluster.shutdown();
         }
    }
}
```
![](http://pbpkien9l.bkt.clouddn.com/18-7-29/90372632.jpg)
要特别关注kafka的spout是否运行正常。重点是底下的executors中的uptime，它表示这个spout正常的时长。

**到晚上来看进程的时候，发现进程已经死了**
最后的遗言：
```
2018-07-29T17:53:27.218+0800 k.c.SimpleConsumer [INFO] Reconnect due to socket error: java.nio.channels.ClosedByInterruptException
2018-07-29T17:53:27.224+0800 s.k.KafkaUtils [WARN] Network error when fetching messages:
java.nio.channels.ClosedChannelException: null
```
除了上述问题之外，两台slave主机貌似存在**`内存泄漏`**情况。
参考链接在[这里](http://blog.itpub.net/28624388/viewspace-2062528/)，[这里](http://roadrunners.iteye.com/blog/2229894)还有[这里](https://blog.csdn.net/songxiuliang/article/details/68060997)

##storm+hdfs

官方的集成链接在[这里](http://storm.apache.org/releases/1.1.2/storm-hdfs.html)
整合过程中的一些问题解决点[这里](https://blog.csdn.net/u014039577/article/details/49818935)
其他参考链接在[这里](https://blog.csdn.net/gpwner/article/details/74157575)，[这里](https://blog.csdn.net/yl3395017/article/details/78529853?locationNum=7&fps=1#t2)还有[这里](https://blog.csdn.net/fly_time2012/article/details/50669922)

写好代码后，记得右击项目，run as maven clean
然后到命令行，进入项目地址，mvn clean package，生成的Jar包在项目的target文件里面，将这个jar包传到服务器上，再使用正常的storm jar命令执行。

如下是构建这个项目的时候使用到的**`jar包列表`**
1. hadoop-client-xxx.jar
2. hadoop-common-xxx.jar
3. hadoop-hdfs-xxx.jar
4. hadoop-hdfs-client-xxx.jar
5. storm-hdfs-xxx.jar
8. 有其他的话按照报错信息添加依赖包

### 样例代码
（还没有写注释）
```
package stormhdfs;

import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Map;
import java.util.Random;
 
import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.apache.storm.hdfs.bolt.HdfsBolt;
import org.apache.storm.hdfs.bolt.format.DefaultFileNameFormat;
import org.apache.storm.hdfs.bolt.format.DelimitedRecordFormat;
import org.apache.storm.hdfs.bolt.format.FileNameFormat;
import org.apache.storm.hdfs.bolt.format.RecordFormat;
import org.apache.storm.hdfs.bolt.rotation.FileRotationPolicy;
import org.apache.storm.hdfs.bolt.rotation.TimedRotationPolicy;
import org.apache.storm.hdfs.bolt.rotation.TimedRotationPolicy.TimeUnit;
import org.apache.storm.hdfs.bolt.sync.CountSyncPolicy;
import org.apache.storm.hdfs.bolt.sync.SyncPolicy;
 
import backtype.storm.Config;
import backtype.storm.LocalCluster;
import backtype.storm.StormSubmitter;
import backtype.storm.generated.AlreadyAliveException;
import backtype.storm.generated.InvalidTopologyException;
import backtype.storm.spout.SpoutOutputCollector;
import backtype.storm.task.TopologyContext;
import backtype.storm.topology.OutputFieldsDeclarer;
import backtype.storm.topology.TopologyBuilder;
import backtype.storm.topology.base.BaseRichSpout;
import backtype.storm.tuple.Fields;
import backtype.storm.tuple.Values;
import backtype.storm.utils.Utils;
 
public class StormToHDFSTopology {
 
     public static class EventSpout extends BaseRichSpout {
 
          private static final Log LOG = LogFactory.getLog(EventSpout.class);
          private static final long serialVersionUID = 886149197481637894L;
          private SpoutOutputCollector collector;
          private Random rand;
          private String[] records;
          
          public void open(Map conf, TopologyContext context,
                    SpoutOutputCollector collector) {
               this.collector = collector;    
               rand = new Random();
               records = new String[] {
                         "10001     ef2da82d4c8b49c44199655dc14f39f6     4.2.1     HUAWEI G610-U00     HUAWEI     2     70:72:3c:73:8b:22     2014-10-13 12:36:35",
                         "10001     ffb52739a29348a67952e47c12da54ef     4.3     GT-I9300     samsung     2     50:CC:F8:E4:22:E2     2014-10-13 12:36:02",
                         "10001     ef2da82d4c8b49c44199655dc14f39f6     4.2.1     HUAWEI G610-U00     HUAWEI     2     70:72:3c:73:8b:22     2014-10-13 12:36:35"
               };
          }
 
          public void nextTuple() {
               Utils.sleep(1000);
               DateFormat df = new SimpleDateFormat("yyyy-MM-dd_HH-mm-ss");
               Date d = new Date(System.currentTimeMillis());
               String minute = df.format(d);
               String record = records[rand.nextInt(records.length)];
               LOG.info("EMIT[spout -> hdfs] " + minute + " : " + record);
               collector.emit(new Values(minute, record));
          }

          public void declareOutputFields(OutputFieldsDeclarer declarer) {
               declarer.declare(new Fields("minute", "record"));         
          }
 
 
     }
     
     public static void main(String[] args) throws AlreadyAliveException, InvalidTopologyException, InterruptedException {
          // use "|" instead of "," for field delimiter
          RecordFormat format = new DelimitedRecordFormat()
                  .withFieldDelimiter(" : ");
 
          // sync the filesystem after every 1k tuples
          SyncPolicy syncPolicy = new CountSyncPolicy(1000);
 
          // rotate files 
          FileRotationPolicy rotationPolicy = new TimedRotationPolicy(1.0f, TimeUnit.MINUTES);
 
          FileNameFormat fileNameFormat = new DefaultFileNameFormat()
                  .withPath("/foo/").withPrefix("app_").withExtension(".log");
 
          HdfsBolt hdfsBolt = new HdfsBolt()
                  .withFsUrl("hdfs://master:9000")
                  .withFileNameFormat(fileNameFormat)
                  .withRecordFormat(format)
                  .withRotationPolicy(rotationPolicy)
                  .withSyncPolicy(syncPolicy);
          
          TopologyBuilder builder = new TopologyBuilder();
          builder.setSpout("event-spout", new EventSpout(), 3);
          builder.setBolt("hdfs-bolt", hdfsBolt, 2).fieldsGrouping("event-spout", new Fields("minute"));
          
          Config conf = new Config();
          
          String name = StormToHDFSTopology.class.getSimpleName();
          if (args != null && args.length > 0) {
               conf.put(Config.NIMBUS_HOST, args[0]);
               conf.setNumWorkers(3);
               StormSubmitter.submitTopologyWithProgressBar(name, conf, builder.createTopology());
          } else {
               conf.setMaxTaskParallelism(3);
               LocalCluster cluster = new LocalCluster();
               cluster.submitTopology(name, conf, builder.createTopology());
               Thread.sleep(60000);
               cluster.shutdown();
          }
     }
}
```

## kafka+storm+hdfs

官方的集成指南在[这里](http://storm.apache.org/releases/1.1.2/storm-kafka.html)
### 注意点
代码的构建原理和之前的一样，不再赘述。
在提交topology之前，有以下几项注意点：

* pom.xml使用之前的pom，之前的Pom已经集成了kafka
* storm和kafka集群已经正常启动，有nimbus,core,supervisor,kafka,zookeeper以及hadoop相关进程
* kafka已经事先创建了相关的topic，这个topic在云集群中不建议多备份多分区（性能原因）（实验室里的服务器也好不到哪里去，集群对硬件的要求太高了）
* 在zookeeper里建立/kafka路径，kafkaSpout将使用这个路径
* 在maven项目里，pom.xml文件使用maven.plugins.shade来构建项目，并在pom文件里指定主类名称。

### 样例代码
（还没有写注释）
```
package kafkastormhdfs;

import java.util.Arrays;
import java.util.Map;
 
import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.apache.storm.hdfs.bolt.HdfsBolt;
import org.apache.storm.hdfs.bolt.format.DefaultFileNameFormat;
import org.apache.storm.hdfs.bolt.format.DelimitedRecordFormat;
import org.apache.storm.hdfs.bolt.format.FileNameFormat;
import org.apache.storm.hdfs.bolt.format.RecordFormat;
import org.apache.storm.hdfs.bolt.rotation.FileRotationPolicy;
import org.apache.storm.hdfs.bolt.rotation.TimedRotationPolicy;
import org.apache.storm.hdfs.bolt.rotation.TimedRotationPolicy.TimeUnit;
import org.apache.storm.hdfs.bolt.sync.CountSyncPolicy;
import org.apache.storm.hdfs.bolt.sync.SyncPolicy;
 
import storm.kafka.BrokerHosts;
import storm.kafka.KafkaSpout;
import storm.kafka.SpoutConfig;
import storm.kafka.StringScheme;
import storm.kafka.ZkHosts;
import backtype.storm.Config;
import backtype.storm.LocalCluster;
import backtype.storm.StormSubmitter;
import backtype.storm.generated.AlreadyAliveException;
import backtype.storm.generated.InvalidTopologyException;
import backtype.storm.spout.SchemeAsMultiScheme;
import backtype.storm.task.OutputCollector;
import backtype.storm.task.TopologyContext;
import backtype.storm.topology.OutputFieldsDeclarer;
import backtype.storm.topology.TopologyBuilder;
import backtype.storm.topology.base.BaseRichBolt;
import backtype.storm.tuple.Fields;
import backtype.storm.tuple.Tuple;
import backtype.storm.tuple.Values;
 
public class KafkaStormHDFS {
     
     public static class KafkaWordToUpperCase extends BaseRichBolt {
 
          private static final Log LOG = LogFactory.getLog(KafkaWordToUpperCase.class);
          private static final long serialVersionUID = -5207232012035109026L;
          private OutputCollector collector;
          
          public void prepare(Map stormConf, TopologyContext context,
                    OutputCollector collector) {
               this.collector = collector;              
          }
 
          public void execute(Tuple input) {
               String line = input.getString(0).trim();
               LOG.info("RECV[kafka -> splitter] " + line);
               if(!line.isEmpty()) {
                    String upperLine = line.toUpperCase();
                    LOG.info("EMIT[splitter -> counter] " + upperLine);
                    collector.emit(input, new Values(upperLine, upperLine.length()));
               }
               collector.ack(input);
          }
 
          public void declareOutputFields(OutputFieldsDeclarer declarer) {
               declarer.declare(new Fields("line", "len"));         
          }
          
     }
     
     public static class RealtimeBolt extends BaseRichBolt {
 
          private static final Log LOG = LogFactory.getLog(KafkaWordToUpperCase.class);
          private static final long serialVersionUID = -4115132557403913367L;
          private OutputCollector collector;
          
          public void prepare(Map stormConf, TopologyContext context,
                    OutputCollector collector) {
               this.collector = collector;              
          }
 
          public void execute(Tuple input) {
               String line = input.getString(0).trim();
               LOG.info("REALTIME: " + line);
               collector.ack(input);
          }
 
          public void declareOutputFields(OutputFieldsDeclarer declarer) {
               
          }
 
     }
 
     public static void main(String[] args) throws AlreadyAliveException, InvalidTopologyException, InterruptedException {
 
          // Configure Kafka
          String zks = "master:2181,slave1:2181,slave2:2181";
          String topic = "my-replicated-topic5";
          String zkRoot = "/storm"; // default zookeeper root configuration for storm
          String id = "word";
          BrokerHosts brokerHosts = new ZkHosts(zks,"/kafka/brokers");//pay attention!
          SpoutConfig spoutConf = new SpoutConfig(brokerHosts, topic, zkRoot, id);
          spoutConf.scheme = new SchemeAsMultiScheme(new StringScheme());
          spoutConf.forceFromStart = false;
          spoutConf.zkServers = Arrays.asList(new String[] {"master", "slave1", "slave2"});
          spoutConf.zkPort = 2181;
          
          // Configure HDFS bolt
          RecordFormat format = new DelimitedRecordFormat()
                  .withFieldDelimiter("\t"); // use "\t" instead of "," for field delimiter
          SyncPolicy syncPolicy = new CountSyncPolicy(10); // sync the filesystem after every 10 tuples
          FileRotationPolicy rotationPolicy = new TimedRotationPolicy(1.0f, TimeUnit.MINUTES); // rotate files
          FileNameFormat fileNameFormat = new DefaultFileNameFormat()
                  .withPath("/foo/").withPrefix("kafkastormhdfs_").withExtension(".log"); // set file name format
          HdfsBolt hdfsBolt = new HdfsBolt()
                  .withFsUrl("hdfs://master:9000")
                  .withFileNameFormat(fileNameFormat)
                  .withRecordFormat(format)
                  .withRotationPolicy(rotationPolicy)
                  .withSyncPolicy(syncPolicy);
          
          // configure & build topology
          TopologyBuilder builder = new TopologyBuilder();
          builder.setSpout("kafka-reader", new KafkaSpout(spoutConf), 1);
          builder.setBolt("to-upper", new KafkaWordToUpperCase(), 1).shuffleGrouping("kafka-reader");
          builder.setBolt("hdfs-bolt", hdfsBolt, 1).shuffleGrouping("to-upper");
          builder.setBolt("realtime", new RealtimeBolt(), 1).shuffleGrouping("to-upper");
          
          // submit topology
          Config conf = new Config();
          String name = KafkaStormHDFS.class.getSimpleName();
          if (args != null && args.length > 0) {
               String nimbus = args[0];
               conf.put(Config.NIMBUS_HOST, nimbus);
               conf.setNumWorkers(3);
               StormSubmitter.submitTopologyWithProgressBar(name, conf, builder.createTopology());
          } else {
               conf.setMaxTaskParallelism(3);
               LocalCluster cluster = new LocalCluster();
               cluster.submitTopology(name, conf, builder.createTopology());
               Thread.sleep(60000);
               cluster.shutdown();
          }
     }
}
```

## kafka+storm+hbase

### 注意点

* 运行代码时确保storm,kafka,hbase能够正常运行
* kafka在消费消息时，每个topology给一个不同的id
* 集群中storm/lib里的包要和本地开发时maven的包匹配，也要和集群中真实运行的软件版本匹配
* 使用正确的pom依赖定义，storm-hbase相关pom定义如下
```
<dependency>
    	<groupId>org.apache.storm</groupId>
    	<artifactId>storm-hbase</artifactId>
    	<version>1.1.1</version>
    	<scope>provided</scope>
    	<exclusions>
            <exclusion>
            	<groupId>org.apache.hbase</groupId>
            	<artifactId>hbase-client</artifactId>
            </exclusion>
            <exclusion>
            	<groupId>org.apache.hbase</groupId>
            	<artifactId>hbase-common</artifactId>
            </exclusion>
            <exclusion>
            	<groupId>org.apache.hbase</groupId>
            	<artifactId>hbase-server</artifactId>
            </exclusion>
        </exclusions>
	</dependency>
    
    <dependency>
    	<groupId>org.apache.hbase</groupId>
    	<artifactId>hbase-client</artifactId>
    	<version>1.3.1</version>
    	<exclusions>
        	<exclusion>
            	<groupId>org.slf4j</groupId>
            	<artifactId>slf4j-log4j12</artifactId>
        	</exclusion>
    	</exclusions>
	</dependency>
	
	<dependency>
    	<groupId>org.apache.hbase</groupId>
    	<artifactId>hbase-common</artifactId>
    	<version>1.3.1</version>
    	<exclusions>
        	<exclusion>
            	<groupId>org.slf4j</groupId>
            	<artifactId>slf4j-log4j12</artifactId>
        	</exclusion>
    	</exclusions>
	</dependency>
	
	<dependency>
    	<groupId>org.apache.hbase</groupId>
    	<artifactId>hbase-server</artifactId>
    	<version>1.3.1</version>
    	<exclusions>
        	<exclusion>
            	<groupId>org.slf4j</groupId>
            	<artifactId>slf4j-log4j12</artifactId>
        	</exclusion>
    	</exclusions>
	</dependency>
```

### 样例代码

#### SpliterBolt
```
package cn.colony.cloud.kafkastormhbase;

import java.util.StringTokenizer;

import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.apache.storm.topology.BasicOutputCollector;
import org.apache.storm.topology.OutputFieldsDeclarer;
import org.apache.storm.topology.base.BaseBasicBolt;
import org.apache.storm.tuple.Fields;
import org.apache.storm.tuple.Tuple;
import org.apache.storm.tuple.Values;

public class SpliterBolt extends BaseBasicBolt{

	private static final Log LOG = LogFactory.getLog(SpliterBolt.class);
	private static final long serialVersionUID = -6406436449580657911L;

	@Override
	public void execute(Tuple tuple, BasicOutputCollector collector) {
		String sentence = tuple.getString(0);
		LOG.info("SpliterBolt RECV: " + sentence);
		StringTokenizer iter = new StringTokenizer(sentence);
		while (iter.hasMoreElements()){
			String value = iter.nextToken();
			LOG.info("SpliterBolt EMIT: " + value);
			collector.emit(new Values(value));
		}
	}

	@Override
	public void declareOutputFields(OutputFieldsDeclarer declarer) {
		declarer.declare(new Fields("word"));
		
	}
}
```

#### CountBolt
```
package cn.colony.cloud.kafkastormhbase;

import java.util.HashMap;
import java.util.Map;

import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.apache.storm.topology.BasicOutputCollector;
import org.apache.storm.topology.OutputFieldsDeclarer;
import org.apache.storm.topology.base.BaseBasicBolt;
import org.apache.storm.tuple.Fields;
import org.apache.storm.tuple.Tuple;
import org.apache.storm.tuple.Values;


public class CountBolt extends BaseBasicBolt{

	private static final Log LOG = LogFactory.getLog(CountBolt.class);
	private static final long serialVersionUID = 4906714131213303536L;
	Map<String, Integer> counts = new HashMap<String, Integer>(); 
	
	@Override
	public void execute(Tuple tuple, BasicOutputCollector collector) {
		String word = tuple.getString(0);
		LOG.info("CountBolt RECV: " + word);
		Integer count = counts.get(word);
		if (count == null)
			count = 0;
		count++;
		counts.put(word, count);
		//here to add the log function
		LOG.info("CountBolt EMIT: " + word+"\t"+count);
		collector.emit(new Values(word,count.toString()));
	}

	@Override
	public void declareOutputFields(OutputFieldsDeclarer declarer) {
		declarer.declare(new Fields("word","count"));
	}
}
```

#### HbaseTopology
```
package cn.colony.cloud.kafkastormhbase;

import java.util.Arrays;
import java.util.Map;

import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.apache.storm.Config;
import org.apache.storm.StormSubmitter;
import org.apache.storm.generated.AlreadyAliveException;
import org.apache.storm.generated.AuthorizationException;
import org.apache.storm.generated.InvalidTopologyException;
import org.apache.storm.hbase.bolt.HBaseBolt;
import org.apache.storm.hbase.bolt.mapper.SimpleHBaseMapper;
import org.apache.storm.kafka.BrokerHosts;
import org.apache.storm.kafka.KafkaSpout;
import org.apache.storm.kafka.SpoutConfig;
import org.apache.storm.kafka.StringScheme;
import org.apache.storm.kafka.ZkHosts;
import org.apache.storm.shade.org.apache.curator.shaded.com.google.common.collect.Maps;
import org.apache.storm.spout.SchemeAsMultiScheme;
import org.apache.storm.topology.TopologyBuilder;
import org.apache.storm.tuple.Fields;

public class HbaseTopology {

	private static final Log LOG = LogFactory.getLog(HbaseTopology.class);
	
	public static void main(String[] args) throws AlreadyAliveException, InvalidTopologyException, AuthorizationException{
		String zks = "master:2181,slave1:2181,slave2:2181";
        String topic = "HbaseTopology";
        String zkRoot = "/storm"; // default zookeeper root configuration for storm
        String id = "wordcounthbase"; // different id for different topology
        
        BrokerHosts brokerHosts = new ZkHosts(zks,"/kafka/brokers");
        SpoutConfig spoutConf = new SpoutConfig(brokerHosts, topic, zkRoot, id);
        spoutConf.scheme = new SchemeAsMultiScheme(new StringScheme());
        spoutConf.zkServers = Arrays.asList(new String[] {"master", "slave1", "slave2"});
        spoutConf.zkPort = 2181;
        KafkaSpout kafkaSpout = new KafkaSpout(spoutConf);
        
        
        Config conf = new Config();
        Map<String, String> HBConfig = Maps.newHashMap();
        HBConfig.put("hbase.rootdir", "hdfs://master:9000/hbase");
        HBConfig.put("hbase.zookeeper.property.clientPort", "2181");
		HBConfig.put("hbase.zookeeper.quorum","master:2181,slave1:2181,slave2:2181");
		HBConfig.put("zookeeper.znode.parent", "/hbase");
		conf.put("HBCONFIG", HBConfig);
        
		SimpleHBaseMapper mapper = new SimpleHBaseMapper();
		mapper.withColumnFamily("result");//列族
		mapper.withColumnFields(new Fields("count"));//列限定
		mapper.withRowKeyField("word");//行键
        
        HBaseBolt hbaseBolt = new HBaseBolt("wordcount", mapper).withConfigKey("HBCONFIG");
        hbaseBolt.withFlushIntervalSecs(10);
        
        TopologyBuilder builder = new TopologyBuilder();
        builder.setSpout("kafka-spout", kafkaSpout,1);
        builder.setBolt("word-spliter", new SpliterBolt(),1).shuffleGrouping("kafka-spout");
        builder.setBolt("counter", new CountBolt(),1).fieldsGrouping("word-spliter", new Fields("word"));
        builder.setBolt("hbase", hbaseBolt,1).shuffleGrouping("counter");
        
        
        conf.put(Config.NIMBUS_HOST, "master");
        conf.setNumWorkers(4);
        StormSubmitter.submitTopology("hbase-topology", conf, builder.createTopology());
	}
}
```

# **平台架构设计概述**

## 系统结构图

![](http://pbpkien9l.bkt.clouddn.com/18-8-6/52234329.jpg)

## 系统技术选型

### 消息缓存和分发——kafka

kafka架构实现了消息的**`队列化和缓存化`**，为集群提供**`抵抗消息洪峰`**的能力。有别于直接使用java直接实现TCP监听并发送给后续模块的思路，kafka消息处理机制能够有效实现如下功能，抵御如下极端情况：

* **`抵御消息洪峰`**：大量消息瞬间到来，超出后续模块实时处理能力，特别是数据库和hdfs文件系统两大耗时模块的处理能力。kafka的消息队列能够将未能及时处理的消息进行缓存，平滑数据洪峰，提高稳定性。
* **`实现多端同时发送`**：多个设备或者终端同时向集群发送消息，常规java实现的TCP监听难以实现多对一的数据灌输。只要kafka的消费者（consumer）订阅了kafka的生产者（消息发送者、producer）的“话题”，kafka的消费者会并发性接收来自所有生产者的消息。
* **`实现可靠并发`**：当数据量过大，单个consumer难以承受灌输的数据时，kafka的模块可以任意并发（只要资源足够），并发性在生产者和消费者之间隔离，两者互不影响，哪一方性能不够，就增大哪一方的并发，常规使用TCP处理消息难以做到任意并发而不产生进程死锁。

### 消息实时流式并发处理——storm

storm能够**`流式处理集群中的数据流`**，假设有A->B->C这样的数据处理链条，在某一时刻，三个模块能够同时工作、按定制规则分发消息并且能够做到上下级信息的ACK。
storm中的所有模块（包括第一个模块kafka-consumer）都可以实现任意并发（只要资源足够）。
普通的线性处理程序在完成某一模块时，要么其他模块不工作，要么需要实现极其复杂的多线程通信来满足实时消息处理。

### 数据容灾备份和离线批处理支持——hadoop

* 数据容灾备份：HDFS系统是hadoop底层文件系统，独立于集群运行环境的操作系统的文件系统，HDFS是集群所有处理完的数据的存放地点，HDFS提供了分区、分块、多副本的容灾备份机制，其备份自动完成，与用户操作隔离。用户只需要通过接口把HDFS当作常规的文件系统使用即可。**`Hbase使用hdfs作为数据库存放地点`**。
* 离线批处理支持：MapReduce作为hadoop中的大数据数据运算框架，为存放在hadoop中的文件（hdfs中）提供了批量处理支持。**`Hive使用MapReduce运算框架`**。

### 非关系型数据库——hbase

HBase是**`非关系型数据库`**，其单元索引为**`行键->列族->列限定符->时间版本->数据元`**。有别于关系型数据库的索引：行键->列->数据元。HBase提供了更为灵活的数据库插入模式，只需要定义具有**`模糊概念的列族`**，而具体的列限定可以实时指定而不需要像关系型数据库那样实现定义好。
这就提供了这样一种极限情况的可能：在实时处理消息流的时候，HBase不关心某个卫星数据形式多么复杂、数据的类型多么多样，只需要能够将所有的数据指定到具有模糊概念的列族里即可。例如列族分为“基础信息”“数据信息”，而卫星的数据有名称、发射日期、消息时间戳、环绕高度、有效载荷、遥测遥控帧等等，另外，每个卫星的数据不尽相同，但是它们都可以存进**同一张**表里，因为它们都有基础信息和数据信息两大类。
这样构成的**`表每一行都可能不一样`**，但是HBase能够很好地管理，增删改查都能进行。这样的数据库可以省去很多表设计的麻烦，并且在程序控制方面不输常规关系型数据库。

### NoSQL数据库与SQL数据库桥接——hive

纵然HBase能够灵活处理同类型但是不同数据格式的数据，但是在**`表关联等功能上有先天的欠缺`**，因为Hbase的表没有范式。
Hive提供了一种**`数据管理方式`**，当它和Hbase结合时，能够通过映射的方法**`将HBase映射成关系型数据库`**，从而能够提供表关联查询等等只有SQL才能做到的数据库操作。同时，Hive本身建立在mapreduce运算框架上，所以Hive借助hadoop的yarn运算框架能够并发性处理超大数据库。

## 系统结构说明
* 使用kafka的生产者作为信息源，producer负责收集上一级的消息，并通过kafka架构发送给kafka消费者，consumer和storm集群集成，从而形成两大架构的逻辑连接。
* 用户无需关心kafka的生产者和消费者如何进行信息的流通，只需要按照约定的方法发送数据即可，做到用户和集群的解耦隔离。
* 进入集群后，所有的组件都具有可选的并发性，例如图中的解析模块、HBase模块、HDFS模块，集群的性能能够通过增加并发性来得到明显提升。
* 集群内部的信息流动和信息处理都可以定制，在alpha版本中，集群将kafka收到的消息送入解析模块进行xml文件的解析，同时将解析出的json文件并发性同时送入HBase模块和HDFS模块。
* HBase模块负责根据接收到的json文件进行建表、插入数据操作。
* HDFS模块负责将接收到的json文件直接存入hadoop的hdfs系统备份。
* 离线批处理隔离于集群之外，使用hadoop标准的访问接口访问hbase和hdfs文件，做到批处理和集群的解耦隔离。离线批处理拟选用Hive来操作数据库。

## 系统拓展性

alpha版本系统的拓展性体现在两个方面：
1. 数据流处理路线拓展：storm集群中的数据流动并不会被某些模块单独占用，任何模块都可以任意接入任何数据流，因此，只要指定某个模块的上级数据流来源和下级数据流流向，就可以让该模块在storm中存活并运行。所以模块的增删不影响现有任何模块。
2. 集群运算节点拓展：只要改动相当少的集群配置文件，就可以让一个新的运算节点接入现有集群并参与任何被指定的任务。通过这种方法可以实现集群的灵活配置，用廉价的服务器组建能力强大的集群。

## 系统可靠性

* kafka可靠性：kafka提供了消息缓存机制之外，它所依附的zookeeper可以为kafka记录上一次正确处理的信息的偏移量，只要超过半数的zookeeper节点能够正常工作，kafka的消息分发过程都会被完好记录，宕机后能够正常恢复工作。
* storm可靠性：storm集群的安全性要求**异常高**，任何没有预处理方案的异常将导致整个集群的shut down，但是一旦集群重新上线，所有的功能将立刻恢复，所以配合kafka的消息缓存机制，storm集群可以暂时离线，而整个集群的可靠性能够得到保证。
* Hbase可靠性：Hbase可靠性来源于两个方面，1. Hbase用hdfs作为数据库存放地点，hdfs本身就有容灾备份能力。2. Hbase的数据元有版本的概念，每个数据元都不仅仅存放当前数据，也会有历史版本，版本数可以指定。如果误操作破坏了最新的版本的数据，那么数据可以从历史版本里恢复。

## 系统性能评估与性能提升办法

* 性能评估：在18.08.06日，集群完成了小批量数据模拟测试，测试为整体模块测试，被测试的模块有：kafka consumer、解析、Hbase操作、hdfs存储。经过测试，在系统没有任何并发的情况下，系统处理速率约为每17ms处理一帧xml字符串。正确处理被定义为正常解析，hbase建表正常、插入数据正常、hdfs写文件正常。更完善的评估需要更接近真实的数据，目前正在准备当中。
* 性能提升办法：1. 优化集群结构和相关代码。 2. 使用更多物理服务器。

## 文件格式设计

**`（更新后的版本已经有了不小的变化，根据eclipse代码为准）`**

* hdfs存储格式设计：为了保持文件的原始性，hdfs选用xml文件解析后的json格式字符串作为存储对象。json文件格式也是国际通用的数据传输格式。
* Hbase表设计：表设计比hdfs文件存储设计复杂得多。alpha版本的数据库分为总表和分表，总表的行键由如下方式构成：当前系统时间戳的翻转加上卫星名称。列族分为两个列族：baseinfo和datainfo，前者存储卫星通用数据例如名称、发射时间、下传数据的时间等等，后者存储各个卫星独有的信息。利用Hbase非关系型的特点，两个列族就可以同时存储所有数据。分表按卫星名称存储各个卫星的数据。分表的行键由如下方式构成：当前系统时间戳的翻转。列族同样分成两个：baseinfo和datainfo。采用时间戳的翻转主要基于两个理由：1. 行键必须唯一。 2。 行键的首字母尽量随机以避免Hbase“热点”现象。
* xml文件格式设计：xml文件采用utf-8编码，使用“satainfo”作为根节点，从节点为各个数据的键，例如<name></name><data></data>等等。此外，从节点中必须有<keys></keys>键，该节点存放除了自身之外其他所有键的名字，并以英文冒号（：）分割。例如上述情况下，keys键的值为“name:data"。

## Hbase表设计

需要关心的几个问题：

* 需要多少表？
* 表应该有几个列族？
* 列族应该使用什么数据？
* 每个列族多少列？
* 列名是什么？
* 每个单元存放什么数据？
* 每个单元需要多少时间版本？
* 行键的结构是什么？每个行键自身需要包含什么信息？