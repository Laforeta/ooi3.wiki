欢迎来到OOI3的Wiki！

之前基于Tornado的OOI2系统已经能够很好地完成任务，为什么又要另起炉灶重做一个OOI3呢？理由有以下几条：

1. Python 3.5开始有了async/await关键字，异步IO得到了语法层面的加强，同时基于标准asyncio库的aiohttp框架也逐渐成熟可用并且具有比Tornado更高的性能 (参考[这篇评测的结果](http://klen.github.io/py-frameworks-bench/)，我们主要关注第二个测试项目)；

2. OOI2和Nginx系统关联紧密，很难部署到其他Web服务器上，在没有nginx的平台上开发比较麻烦；

3. OOI2的配置很繁琐，需要额外做很多工作才能正常运行起来；

4. 装逼！

以下内容可能对您安装、配置OOI3系统有所帮助：

安装OOI3的运行环境 (Ubuntu 14.04)

安装OOI3 (Ubuntu 14.04)

配置Nginx服务 (Ubuntu 14.04)
