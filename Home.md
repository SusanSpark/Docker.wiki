Image相关的命令
Pull Image的命令：docker pull [选项] [Docker Registry地址]<仓库名>:<标签>
具体选项可以用docker pull –help 查看
Docker Registry地址： <域名/IP>[:端口号] 。默认地址是Docker Hub。
仓库名： <用户名>/<软件名>，对于 Docker Hub，如果不给出用户名，则默认为 library ，也就是官方镜像
例子：从DockerHub上pull(默认从官方镜像上拉取) ：docker pull ubuntu:14.04
 从私有仓库拉取镜像： docker pull sdntools.cisco.com:5000/load_balance_simulator:0.5

Build Dockfile生成Image：docker build [OPTIONS] PATH | URL | -
例子：sudodocker build -t Image_Name .
-t是tag，.表示当前目录，而Dockerfile一般就在当前目录下

查看docker中的 image：dockerimages
删除image：dockerrmi[-f] imgae_name/image_id

Container相关的命令
显示运行的容器： dockerps              显示所以的容器(包括停止的)： docker ps -a
停止或者开启容器：docker start/stop/restart container_name
移除正在运行的容器：docker rm –f container_name/id
把所有停止的容器都移除：sudo docker rm $(sudo docker ps -a -q)
停止正在运行的容器: sudo docker stop $(sudo docker ps -q)
显示Docker的端口映射：sudo docker port container_name
容器和local server中相互拷贝文件：
docker cp [OPTIONS] CONTAINER:SRC_PATH DEST_PATH|-
docker cp [OPTIONS] SRC_PATH|- CONTAINER:DEST_PATH
例子：docker cp confident_babbage:/opt/webapp/requirements.txt /home/odl/cc-sdn/webapp
给容器改名字： docker rename container_name NEW_NAME
进入容器后：
查看进程：ps 查看所有进程：ps -ef | grep 8190  运行一条语句最好要在结尾加上：&，可以起一个进程   查看网络端口的一些信息：netstat-apn| grep 8190

容器内部需要用到的命令
查看当前运行的进程  ps   查看所有运行的进程 ps -lef
查看网络信息：netstat -a

配置Docker的一些内容时
此网址可以查询所有命令
https://docs.docker.com/engine/reference/commandline/build/#build-with--  

如果有权限问题都得在docker前面加一个sudo，或者按照以下办法
1. 自己加入docker用户组：sudo gpasswd -a myusername docker 
2. 重启Docker：sudo service docker restart   之后：exit，注销再登陆

设置Docker的默认设置可以在里面设置proxy，insecurity的信息：vim /etc/default/docker
查看已经配置好的Docker信息：docker info
proxy信息：env | grep proxy
docker inspect contianer_id 显示一些底层的信息

Docker的起，停，重启：sudo service docker start/stop/restart


Dockerfile的一些执行步骤
1.编译Dockerfile文件: 
Build Dockfile生成Image：dockerbuild [OPTIONS] PATH | URL | -
例子：docker build -t Image_Name .
-t是tag，.表示当前目录，而Dockerfile一般就在当前目录下

2.   运行镜像生成容器：
运行镜像生成容器：sudo docker run [OPTIONS] IMAGE[:TAG] [COMMAND] [ARG...]
OPTIONS:  -it ：这是两个参数，一个是 -i：交互式操作，一个是 -t 终端。
-d (Detached)：那么容器会在后台运行
--name: 可以指定生成容器的名字
-p：可以指定映射端口
例子：生成容器后直接进入，退出容器自动删除： docker run -it --rm image_name:tag bash
生成容器指定容器的名字,直接进入： docker run -it  --name container_name image_name:tag bash
生成容器指定容器的名字,后台运行:docker run -it  -d --name container_name image_name:tagbash
指定映射端口8090：sudo docker run -it -p 8090:8090 -d --name container_name image_namebash
host上8090号端口，映射到容器暴露的8090端口；则在window上可以通过server_IP:host的端口号
例如：http://10.79.41.36:8090/
3. 进入容器: 
docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
例子：直接进入容器：docker exec -it container_name bash
            进入容器并执行一些命令：docker exec -d ubuntu_bash touch /tmp/execWorks

4. 将生成的Image上传到仓库
先给镜像标注tag：docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
例子：
私有仓：docker tag load_balance_simulator sdntools.cisco.com:5000/load_balance_simulator :0.5
 docker pull alpine:3.4
Dockerhub上的：docker tag alpine:3.4 firewarm/alpine:3.4 

用Docker push上传到仓库：docker push [OPTIONS] NAME[:TAG]
Dockerhub上的：先登录docker，dockerlogin  然后：docker push firewarm/alpine:3.4
私有仓设置no_proxy和insecurity，然后：docker push sdntools.cisco.com:5000/ubuntu_base:0.5


Dockerfile常用命令
From指定镜像
所谓定制镜像，那一定是以一个镜像为基础，在其上进行定制。From sratch是以空白镜像为基础

RUN执行命令
RUN 就像 Shell 脚本一样可以执行命令，但是每一个RUN都会建立一层，所以尽量把一层的东西都放在一个RUN里面，用’\’分行，用’&&’承接上一行

COPY复制添加文件
COPY <源路径>... <目标路径>

ADD添加文件
ADD与COPY类似，只不过ADD可以将文件自动解压，ADD <源路径>... <目标路径>

Docker 扩展知识
最小的linux Docker alpine
boot2docker docker Toolbox
Hype-V
windows上有些image在linux删不兼容

LB Simulator的获取方法
设置insecurity：
1. add insecure-registries to your /etc/default/docker
    commandline:
    vi  /etc/default/docker
     DOCKER_OPTS="--insecure-registry sdntools.cisco.com:5000"
2. restart the docker:
    commandline:
     sudo service docker restart
3. check whether the insecure-registry added:
    commandline:  docker info
获取镜像：docker pull sdntools.cisco.com:5000/load_balance_simulator:0.5
运行镜像生成相应容器：
docker run -itd-p 8091:8091 sdntools.cisco.com:5000/load_balance_simulator:0.5
访问网址：Windows：server_IP:8091    例如:  10.79.41.36:8091
                    Linux：127.0.0.1:8091


参考网址

	* https://docs.docker.com/
	* https://yeasy.gitbooks.io/docker_practice/content/introduction/what.html
	* https://docs.docker.com/engine/reference/commandline  Docker 命令链接
	* https://hub.docker.com/   Docker Hub链接


















