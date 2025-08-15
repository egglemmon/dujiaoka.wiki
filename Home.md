# 2.x 宝塔安装教程（BT 面板）
# 前景概要

`⚠️注意：上线后务必将 .env 中 APP_DEBUG 设置为 false⚠️`  
`⚠️注意：上线后务必将 .env 中 APP_DEBUG 设置为 false⚠️`  
`⚠️注意：上线后务必将 .env 中 APP_DEBUG 设置为 false⚠️`  

## 搭配视频教程食用更佳
请自备梯子🪜科学上网
[视频教程👉🏻https://t.me/dujiaoshuka/22](https://t.me/dujiaoshuka/22)

首先： 你需要一台内存`512M`或以上为最佳的vps或云服务器  
其次 你的服务器操作系统要为 `linux` 内核，不管是`centos`还是`ubuntu`

# 宝塔安装
直接去看: [bt.cn](https://bt.cn/).

# 必装环境
接下来我们安装一下下图六个软件：
<img width="1562" height="716" alt="image" src="https://github.com/user-attachments/assets/4108a56b-9006-4844-ae86-0ac83a1711f8" />
最好是编译安装哦，性能更好。  
🙋由于在之前版本很多同学不会使用`supervisor`，所以2.0.+版本我们会采用较为简单的堡塔应用管理器来实现守护进程。

# PHP环境确认
## 一、 接下来我们按照步骤删除一下php的禁用函数

## PHP 环境调整
在宝塔面板中，删除禁用函数：`putenv`、`proc_open`、`pcntl_signal`、`pcntl_alarm`，安装 `fileinfo`、`redis`、可选 `opcache` 等扩展。

## 网站部署与守护进程配置
包括上传 build 包、设置伪静态和运行目录、配置守护进程（应用管理器或 Supervisor），详细步骤请参照原文。
