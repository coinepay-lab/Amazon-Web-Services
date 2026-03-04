# Amazon-Web-Services
很多开发者在学习云计算、搭建网站或部署项目时，都会选择使用 AWS（Amazon Web Services）亚马逊云服务。AWS 提供了丰富的云计算产品，其中 EC2 与 Lightsail 是最常用的服务器服务。  对于新用户来说，AWS 还提供 最长12个月免费云服务器试用。本文将详细介绍 AWS免费申请流程、EC2与Lightsail配置方法，以及云服务器的基本使用步骤。
准备外币信用卡

在注册 AWS 账号时，需要绑定一张可以进行 国际支付的信用卡 用于身份验证。

如果没有外币信用卡，也可以使用 虚拟信用卡平台 Coinepay 生成虚拟卡进行注册。

Coinepay 虚拟信用卡

Coinepay 是一个提供虚拟信用卡服务的平台，用户可以在线创建虚拟卡用于海外服务支付，例如：

AWS 云服务器注册

ChatGPT 等 AI 工具订阅

海外 SaaS 服务支付

虚拟信用卡通常包含：

卡号（Card Number）

有效期（Expiration Date）

CVV 安全码

通过这些信息即可完成在线支付。

亚马逊云服务介绍

AWS 提供了多种云产品，其中最常用的免费服务包括 EC2 与 Lightsail。

AWS免费试用套餐

AWS 官方网站：

AWS Free Tier（免费套餐）

推荐新用户使用以下两种服务：

EC2 云服务器

EC2 是 AWS 的核心云服务器产品。

免费套餐包含：

12个月免费使用

每月750小时服务器运行时间

30GB EBS存储

适合用途：

搭建网站

部署应用

学习 Linux 服务器

Lightsail 服务器

Lightsail 是 AWS 推出的 简化版云服务器。

特点：

操作更简单

部署速度快

适合新手

免费试用期：

3个月

注册 AWS 账号

访问 AWS 官网：

AWS Free Tier

点击 “创建免费账号” 并按照步骤完成注册。

注册步骤

填写邮箱地址并创建账号

设置账号密码

填写个人信息

绑定外币信用卡（可使用 Coinepay 虚拟卡）

验证手机号码

选择默认支持计划

完成以上步骤即可创建 AWS 账号。

使用 AWS 控制台

注册完成后，登录 AWS 控制台。

进入控制台后需要先设置 服务器区域（Region）。

建议选择距离较近的区域，例如：

日本东京

新加坡

韩国首尔

选择区域可以降低服务器延迟。

EC2云服务器配置
创建EC2实例

在 AWS 控制台搜索 EC2 服务。

创建实例时需要配置以下内容：

实例名称

输入服务器名称，例如：

MyServer
选择操作系统

推荐新手使用：

Amazon Linux

Ubuntu

选择实例类型

免费套餐推荐：

t2.micro
创建密钥对

系统会生成 SSH密钥。

下载并保存该密钥文件，用于登录服务器。

设置存储空间

默认配置：

10GB

免费套餐最高支持：

30GB
启动实例

创建完成后点击 启动实例。

实例启动后可以通过：

SSH连接

浏览器终端

登录服务器。

默认用户名：

ec2-user
开启Root用户登录

登录服务器后可以开启 Root 用户权限。

切换 Root
sudo -i
修改 SSH 配置

编辑 SSH 配置文件：

vi /etc/ssh/sshd_config

修改以下内容：

PermitRootLogin yes
PasswordAuthentication yes
设置 Root 密码
passwd
重启 SSH 服务
systemctl restart ssh
Lightsail服务器配置

如果不想使用复杂的 EC2，也可以使用 Lightsail。

创建实例

进入 Lightsail 页面并点击 Create Instance。

配置以下内容：

服务器区域

操作系统

实例计划

推荐操作系统：

CentOS 7
启动服务器

创建完成后即可启动实例。

Lightsail 提供 浏览器终端登录功能，无需 SSH。

云服务器网络性能测试

可以使用以下脚本测试服务器性能：

wget -qO- bench.sh | bash

测试结果示例：

I/O Speed(average): 141.0 MB/s
Upload Speed: 4038.81 Mbps
Download Speed: 4691.55 Mbps

通过这些数据可以评估服务器性能。

使用AWS免费套餐注意事项

AWS 免费套餐有时间限制，需要注意以下事项：

免费期限

EC2：

12个月

Lightsail：

3个月

免费时间从 账号注册日期开始计算。

避免产生费用

为了避免额外费用，请注意：

不要使用超出免费套餐的实例类型

定期检查 AWS 账单

删除不使用的服务器

总结

AWS 是全球最强大的云计算平台之一，新用户可以通过 免费套餐体验云服务器服务。

通过本文介绍，你可以完成以下操作：

注册 AWS 账号

使用 Coinepay 虚拟信用卡完成验证

创建 EC2 云服务器

配置 Lightsail 实例

登录并管理服务器

对于学习云计算、搭建网站或测试项目来说，AWS 免费服务器是一个非常不错的选择。
