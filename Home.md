# MAAS 使用

## 使用步骤

### 准备 MAAS 服务器

#### 安装 Ubuntu server 18.04

MAAS 的最新版本一般与 Ubuntu 的最新版本绑定。

所以目前建议部署的操作系统为 Ubuntu 18.04

#### 安装 MAAS

一般没有特殊要求，我们会将 maas 的管理器和控制器安装在同一节点上。安装步骤如下：

```shell
sudo apt update
sudo apt install maas -y
```

#### 初始化 MAAS

安装结束后，需要创建初始用户才能开始使用

```shell
sudo maas init
```

输入用户名，密码，邮箱等信息。密钥部分可以直接跳过等待后面再输入。

#### 第一次登陆设置

访问 MAAS 地址为

```url
http://<your.maas.ip>:5240/MAAS/
```

> 请注意，MAAS 默认的访问端口为 5240 ，请严格按照上面的地址输入，其实尖括号位置替换为你实际 MAAS 服务器上的地址。

![login](https://github.com/kuangrenfengyu/maas_doc/blob/master/login.JPG)

在此处输入刚才在命令行中初始化的用户名和密码。

验证无误后进入第一次使用初始化界面。

![第一次登陆初始化](https://github.com/kuangrenfengyu/maas_doc/blob/master/Complete+first+user+configuration.jpg)

在此需要设置的选项主要有：

1. Region name (MAAS name)
2. Ubuntu archive, Ubuntu extra architectures 这是两个软件仓库
3. MAAS 需要下载的镜像选择。这里一般包含 Ubuntu 和 CentOS 两个系列。
4. SSH keys

> 1. 请注意，此处的 SSH key 建议使用由 MAAS 服务器本身生成的 key.
> MAAS 管理的服务器之间采用的是没有密码的登陆，采用 key 来识别用户。
> 如果需要临时登陆 MAAS 管理的服务器，可以先登陆到 MAAS 服务器，然后再分别登陆到不同的目标服务器上。
> 1. 在获取镜像过程中，如果安装 Ubuntu 18.04 ，则在第一次设置镜像的时候 Ubuntu 18.04 选项不能被去除。

#### 设置 MAAS 网络

![Subnets](https://github.com/kuangrenfengyu/maas_doc/blob/master/Subnets.JPG)

在这里设置 MAAS 服务器需要管理的网络信息。

这里的每个 Fabbic 对应一个实际的物理网卡的接口。

这里面会显示服务器中已经分配的地址。一般为一个外网地址，和一个预先分配的 MAAS 的内网地址。

#### 设置 DHCP

![打开 DHCP](https://github.com/kuangrenfengyu/maas_doc/blob/master/Turn+on+DHCP.jpg)

这里的 DHCP 有两种模式，提供服务模式和客户端模式。

同时设置需要保留的 IP 地址范围。这个范围一般是用来给 IPMI 等网络设备预留使用的。而正式部署的服务器的地址不会出现在这个地址段内。

#### 添加服务器

将服务器设置为 PXE 启动。 MAAS 服务器会自动给服务器分配地址安装必要的启动程序，接管服务器的启动。

> 添加方法请参照下一章中的 *如何使用 PXE 方式引导服务器* 内容。

在 MAAS 接管服务器后，服务会出现在下面的列表中。状态一栏显示 NEW。

![服务器列表](https://github.com/kuangrenfengyu/maas_doc/blob/master/Deploy+at+the+press+of+a+button.jpg)

可以分别点击每个机器然后进入单个机器的状态编辑页面，在这个状态下，每个服务器的硬件信息是不能被查看的。可以对于机器名称进行修改。而后面的域名称在此处不能修改。

#### 设置网络信息

机器部署结束后，访问机器的方法一般有两种，一种是直接通过 IP 地址访问，一种是通过机器名称加域名进行访问。

这里所指的网络，指的是服务器在部署后内部配置文件中所指向的 MAAS 服务器的基本信息这里面主要设计到 DNS 的问题，如果设置不当，就会出现部署后的服务器只能通过 IP 地址访问，不能通过域名的方式访问。

具体的配置位置请参照下图所示：

![Subnets-summary](https://github.com/kuangrenfengyu/maas_doc/blob/master/Subnets-summary.JPG)

在这里一定要指定 MAAS 服务器的地址为 DNS 地址。在指定其为网关的情况下，内部服务器的数据才会发往 MAAS 服务器地址所在的服务器，才能做内部转发等功能。

如果不在这里配置好，在部署服务器结束后，只能逐台手动配置。

#### 初始化服务器

在初始化服务器中，可以选择镜像仓库中不同的镜像来进行初始化。这里的初始化不是进行服务器操作系统的部署。而是进行硬件的检测和网络配置的生成等工作。

![Settings-Genaral-Commissioning](https://github.com/kuangrenfengyu/maas_doc/blob/master/Settings-Genaral-Commissioning.JPG)

> 在这里可以选用镜像仓库中不同的操作系统来完成初始化。这里会有一些差别。

| 初始化选用的操作系统 | Ubuntu 16.04 | Ubuntu 18.04 |
| - | - | - |
| 麦洛斯网卡 | 不能出现在后续的网络配置中 | 可以出现在后续的网络配置中 |

![commission](https://github.com/kuangrenfengyu/maas_doc/blob/master/commission.jpg)

在初始化结束后，服务器的状态将变为 READY，表示服务器可以安装操作系统了。

在此时，可以通过设置初始化网络以及硬盘挂载与分区。

##### 设置网络

如果需要自动为部署的服务器生成网络配置文件，则需要在此处先配置网络信息。否则在部署操作系统后就没有办法更改此处的配置了，只能在服务器上手动进行更改。

![Machines-MachineSummary-Interfaces](https://github.com/kuangrenfengyu/maas_doc/blob/master/Machines-MachineSummary-Interfaces.JPG)

在这里提供的网络配置有默认的 DHCP 自动获得地址和手动配置地址等两种方式。

##### 硬盘设置

设置前提是需要在设置中将存储布局设置为 **Flat Layout** ,同时操作系统为 Ubuntu 才可以对存储进行设置，否则都将采用系统自定义的分区方式。

![Settings-Storage](https://github.com/kuangrenfengyu/maas_doc/blob/master/Settings-Storage.JPG)

在此处进行分区的设置，如果有两块以上的硬盘需要在 deploy 中就进行挂载分区，就需要在这个地方进行设置。

![Machines-MachineSummary-Storage](https://github.com/kuangrenfengyu/maas_doc/blob/master/Machines-MachineSummary-Storage.JPG)

#### 给服务器安装操作系统

![查看服务器配置](https://github.com/kuangrenfengyu/maas_doc/blob/master/deploy.jpg)

## 问题及对策

### 遇到操作正常，但依旧错误的问题怎么处理？

升级到软件仓库中的最新版本。一般这类问题可以解决。

### 服务器选择了网络引导，但是无法 PXE 启动怎么办？

请进入主板的 BIOS 设置。检查系统的启动顺序，同时查看系统系否可以识别相关的网卡启动方式。

### 在操作系统中修改了内核参数，但是重启后不能生效是什么原因？

这个是由 MAAS 的工作机制造成的。所以在 MAAS 安装的系统中要想修改内核参数，需要在 MAAS 中进行设置，其位置在 Setting -> General -> Global Kernel Parametes.
把需要在系统中重启后生效的内核参数写在这个里面。

![GlobalKernelParameters](https://github.com/kuangrenfengyu/maas_doc/blob/master/GlobalKernelParameters.jpg)

### 为什么在登陆进入页面后只有上面的菜单栏而没有内容显示？

请使用 Chrome 内核浏览器，或者更换其他浏览器尝试。

### 如何使用 PXE 方式引导服务器？

1. 直接通过服务器终端显示器键盘，在服务器启动的时候根据屏幕提示通过键盘按键进入 PXE 启动模式。
2. 通过 IPMI 远程，一般分为两种：
   1. 通过虚拟终端，如同直接使用显示器和键盘一样，通过观察启动画面提示来启动 PXE 模式。
   2. 在 IPMI 中可以找到引导顺序选项，可以直接通过修改引导顺序来启动 PXE 模式。

### 如何知道 IPMI 以及部署的服务器的地址？

当部署好 DHCP 服务后就可以查看相关的设备的网络信息。一般是在 Subnets 标签下查看。但是在重新启动几次后，这下面的相关信息就有可能消失，此时能查看到相关网络信息的只有在 DNS 标签下。

![DNS-1](https://github.com/kuangrenfengyu/maas_doc/blob/master/DNS-1.JPG)

点击对应的域名标签后，就会显示在此域名下管理的设备的网络地址信息。不仅仅包含计算器，还有可能是路由器和交换机等网络设备的信息。

![DNS-2](https://github.com/kuangrenfengyu/maas_doc/blob/master/DNS-2.JPG)

可以看到相关网络上的设备的主机名和对应的 IP 地址。

### 如何修改域名？

默认的域名为 maas，你也可以根据需要修改。修改的地方在下图中位置。

![DNS-1](https://github.com/kuangrenfengyu/maas_doc/blob/master/DNS-1.JPG)

![DNS-33](https://github.com/kuangrenfengyu/maas_doc/blob/master/DNS-3.JPG)

点击里面的 **Edit** 按钮，就会显现编辑页面，在此处修改域名。

![modify-DNS](https://github.com/kuangrenfengyu/maas_doc/blob/master/modify-DNS.JPG)