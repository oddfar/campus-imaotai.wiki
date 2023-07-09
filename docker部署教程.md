1、安装docker

docker安装教程： https://oddfar.github.io/notes/pages/fc0548/

docker-compost安装教程：https://oddfar.github.io/notes/pages/a38e01/#%E5%AE%89%E8%A3%85

2、解压文件

文件：campus-imt-V1.0.0.tar.gz

解压压缩包：tar -zxvf 压缩文件名.tar.gz

3、启动docker

进入目录：cd 压缩文件名

构建docker服务：docker-compose build

启动docker容器：docker-compose up -d

打开浏览器，输入：[http://localhost:80](http://localhost/)，若能正确展示页面，则表明环境搭建成功。

启动服务的容器：docker-compose up campus-mysql campus-server campus-nginx campus-redis

停止服务的容器：docker-compose stop campus-mysql campus-server campus-nginx campus-redis