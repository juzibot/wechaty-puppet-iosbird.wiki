<!-- TOC -->

- [越狱指南](#越狱指南)
  - [安装爱思助手](#安装爱思助手)
  - [安装APP admin 给微信降级](#安装app-admin-给微信降级)
  - [微信降级](#微信降级)
  - [安装wechaty包](#安装wechaty包)
  - [修改host](#修改host)
  - [查看是否成功并获取微信ID](#查看是否成功并获取微信id)

<!-- /TOC -->

# 越狱指南

## 安装爱思助手

使用爱思助手`一键越狱`完成越狱

![image](https://user-images.githubusercontent.com/17776713/49984743-54f71b00-ffa4-11e8-8837-d3d76d62dd97.png)

## 安装APP admin 给微信降级

- 在Cydia中添加雷锋源：http://apt.abcydia.com

- 搜索`app admin`， 并安装

![image](https://user-images.githubusercontent.com/17776713/49985003-4826f700-ffa5-11e8-83c0-abd5a8dc0db1.png)

## 微信降级

- 打开APP Store,搜索`微信`，长按右上角的打开，选择`降级`,选择`6.6.6或以下`版本安装

![image](https://user-images.githubusercontent.com/17776713/49985115-c5526c00-ffa5-11e8-863c-fe032465178f.png)

## 安装wechaty包

- 在Cydia中添加第三方源： http://45.78.41.28/cydia-repo

- 搜索`wechaty`包，并安装

## 修改host

- 使用Cydia安装Openssh

- 通过爱思助手工具箱中的`打开SSH通道`开启ssh

![image](https://user-images.githubusercontent.com/17776713/49985360-9d173d00-ffa6-11e8-9ade-890a01e572cc.png)

- 使用xsehll或其他远程连接工具连接ssh

- 在/etc/hosts中添加

```
54.222.159.240	blackbirdsocket.51talk.com
```

## 查看是否成功并获取微信ID

打开微信，点击右下角的`我`,在顶层出现`Terminal`和`微信ID`.

![image](https://user-images.githubusercontent.com/17776713/49985491-11ea7700-ffa7-11e8-9a82-4f7dbdd498e5.png)
