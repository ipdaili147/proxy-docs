# 如何在各类设备中配置VPN并设置代理IP

<div class="nav-list">
  <a class="nav-item" href="#top-sec1" onclick="scrollToId('top-sec1'); return false;">
    <span class="nav-no">（一）</span>
    <span class="nav-text">
      <span class="nav-title">如何配置 VPN，在指纹浏览器上使用 Socks5 IP？</span>
    </span>
  </a>
  <a class="nav-item" href="#top-sec2" onclick="scrollToId('top-sec2'); return false;">
    <span class="nav-no">（二）</span>
    <span class="nav-text">
      <span class="nav-title">如何配置 VPN，在 Windows 操作系统上，通过 v2rayN 实现双层代理？</span>
    </span>
  </a>
  <a class="nav-item" href="#top-sec3" onclick="scrollToId('top-sec3'); return false;">
    <span class="nav-no">（三）</span>
    <span class="nav-text">
      <span class="nav-title">如何配置 VPN，在苹果 / iPad / Mac 上使用，通过小火箭，实现双层代理？</span>
    </span>
  </a>
  <a class="nav-item" href="#top-sec4" onclick="scrollToId('top-sec4'); return false;">
    <span class="nav-no">（四）</span>
    <span class="nav-text">
      <span class="nav-title">如何配置 VPN，在安卓手机，通过 NekoBox 上实现双层代理？</span>
    </span>
  </a>
</div>

<script>
function scrollToId(id) {
  const el = document.getElementById(id);
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'start' });
    history.replaceState(null, null, '#' + id);
  }
}
</script>

---

<a id="top-sec1"></a>
<a id="sec1"></a>

# （一）如何配置VPN,在指纹浏览器上使用Socks5 IP？

市面上购买的许多Socks5代理IP无法直接在中国大陆访问，因此您需要先配置代理工具。在此推荐使用xxyun，下载地址为:https://xxyun.ai。

请注意:XX云不支持节点导出功能，因此无法用于构建双层代理。它仅支持通过指纹浏览器使用Socks5IP，需要构建双层代理的情况下不建议使用XX云。

<a id="sec1-1"></a>

## 指纹浏览器配置过程

<a id="sec1-1-1"></a>

### 1.1.打开xxyun全局代理并打开连接

![图1-1](./img/1-1.png)

<a id="sec1-1-2"></a>

### 1.2.点击设置选择tun模式：

【tun模式；所有系统流量强制走代理，稳定全局状态】

注：部分用户首次使用需要下载tun服务

![图1-2](./img/1-2.png)

<a id="sec1-1-3"></a>

### 1.3.指纹浏览器操作

（以比特指纹浏览器为例）

![图1-3](./img/1-3.png)

<a id="sec1-1-4"></a>

### 1.4如何输入自己代理信息（以我自行购买的为例）

![图1-4](./img/1-4.png)

很多ip商直接给出的格式是XXX.XXX.XX.XXX:XXXX:XXXXXXXX:XXXXXXXXXXX很多小伙伴就不知道那部分信息是该填写哪里了最简单的就是按照冒拆分，第一个冒号前为主机，第二个冒号前为端口，第三个冒号前为账号，剩下的就是密码了。

<a id="sec1-1-5"></a>

### 1.5如何判断自己是否链接上ip

![图1-5](./img/1-5.png)

当您按照正确格式进行输入点击代理检测出现下方绿色信息，并且显示ip跟您购买的出口ip一致，那就是配置成功了

---

<a id="top-sec2"></a>
<a id="sec2"></a>

# （二）如何配置VPN，在Windows操作系统上，通过v2rayN实现双层代理？

部分朋友需要为电脑配置全局代理，且使用场景较为多样，这时可以使用 v2rayN。由于市面上购买的许多 Socks5 代理 IP 无法在中国大陆直接访问，您需要先准备好自己的梯子节点，再通过 v2rayN 配置双层代理，将 Socks5 代理流量经梯子节点转发出去。

这边为小伙伴们推荐一下v2的下载链接以及梯子节点

v2下载地址：https://github.com/2dust/v2rayN/releases

云梯：https://my.ytjscloud.com/auth/login

<a id="sec2-1"></a>

## 2.打开v2rayN，并导入自己的梯子节点

<a id="sec2-1-1"></a>

### 2.1.找到梯子网站购买完成后使用他们的链接进行复制

![图2-1](./img/2-1.png)

<a id="sec2-1-2"></a>

### 2.2.点击配置项选择从剪切板导入分享链接导入完如下

![图2-2](./img/2-2.png)

这时候咱们的订阅链接已经导入成功了但是这个分组里面还是空的，是不是没导入成功啊，实际上是已经导入好了，不过还没有更新这些数据

<a id="sec2-1-3"></a>

### 2.3.更新分组里的订阅数据

按照自己实际需求选择，不使用代理更新也可以哦

![图2-3](./img/2-3.png)

![图2-4](./img/2-4.png)

<a id="sec2-1-4"></a>

### 2.4导入自己购买的ip

<a id="sec2-1-4-1"></a>

#### 2.4.1点击配置项，按照自己购买的IP支持的协议进行添加

很多ip商直接给出的格式是XXX.XXX.XX.XXX:XXXX:XXXXXXXX:XXXXXXXXXXX很多小伙伴就不知道那部分信息是该填写哪里了最简单的就是按照冒拆分，第一个冒号前为主机，第二个冒号前为端口第三个冒号前为主机，剩下的就是密码了。备注可以按照自己习惯的方式命名就可以。最后在点击确认添加

![图2-4-1](./img/2-4-1.png)

![图2-4-2](./img/2-4-2.png)

<a id="sec2-1-4-2"></a>

#### 2.4.2下拉栏拉到最下面就可以看到自己添加的信息了

![图2-4-3](./img/2-4-3.png)

<a id="sec2-1-5"></a>

### 2.5添加链式分组

<a id="sec2-1-5-1"></a>

#### 2.5.1点击订阅分组选择里面的订阅分组设置

![图2-5-1](./img/2-5-1.png)

<a id="sec2-1-5-2"></a>

#### 2.5.2添加新的订阅分组选择链式代理的前置和落地节点（别名也可以自己取哦）确认即可

![图2-5-2](./img/2-5-2.png)

这时候分组就创建好了可以看到分组里面多了一个

![图2-5-3](./img/2-5-3.png)

<a id="sec2-1-6"></a>

### 2.6把自己的落地节点复制粘贴到链式分组中并启用

<a id="sec2-1-6-1"></a>

#### 2.6.1选中落地节点并ctrl+c复制，显示复制成功即完成

![图2-6-1](./img/2-6-1.png)

<a id="sec2-1-6-2"></a>

#### 2.6.2选择自己创建的订阅分组ctrl+v粘贴到分组内

![图2-6-2](./img/2-6-2.png)

<a id="sec2-1-6-3"></a>

#### 2.6.3选中自己的落地节点按enter键启用

![图2-6-3](./img/2-6-3.png)

<a id="sec2-1-7"></a>

### 2.7.验证自己的ip是否是购买的ip

![图2-6-4](./img/2-6-4.png)

至此v2rayN的教程就结束了

---

<a id="top-sec3"></a>
<a id="sec3"></a>

# （三）如何配置VPN，在苹果/iPad/Mac上使用，通过小火箭，实现双层代理？

部分苹果/iPad/Mac设备的伙伴要为设备配置全局代理，且使用场景较为多样，这时可以使用小火箭。由于市面上购买的许多 Socks5 代理 IP 无法在中国大陆直接访问，您需要先准备好自己的梯子节点，再通过小火箭配置双层代理，将 Socks5 代理流量经梯子节点转发出去。

注意：小火箭软件需要海外id，付费购买哈，软件图标详情见下图

![图3-0](./img/3-0.png)

<a id="sec3-1"></a>

## 3.打开小火箭导入咱们的中转节点

节点参考云梯：https://my.ytjscloud.com/auth/login

![图3-1](./img/3-1.png)

把链接复制粘贴到手机备忘录微信都可以

<a id="sec3-1-1"></a>

### 3.1点击右上角加号，类型选择Subscribe，把复制好的内容粘贴到url里并保存,或直接扫描二维码绑定

![图3-2](./img/3-2.png)

这时候就能看到云梯的节点了

![图3-3](./img/3-3.png)

<a id="sec3-1-2"></a>

### 3.2.导入自己购买的ip，按自己购买ip类型，所支持转发的类型进行导入

![图3-4](./img/3-4.png)

![图3-5](./img/3-5.png)

注意：信息一定要填写完整否则可能会导致无法连接

<a id="sec3-1-3"></a>

### 3.3.进行链式代理操作【选择代理通过】

![图3-6](./img/3-6.png)

<a id="sec3-1-4"></a>

### 3.4.选择自己的ip，然后打开网站进行查询，确认是否为您购买的ip

![图3-7](./img/3-7.png)

![图3-8](./img/3-8.png)

注：小火箭连通性测试显示超时，是因为小火箭连通性检测是以ping来判断延迟的，市面上售卖的代理ip部分是禁ping的，所以可以打开 “ https://www.todetect.cn/ip/ ” 检测代理ip的连通性、IP位置是否发生变化

---

<a id="top-sec4"></a>
<a id="sec4"></a>

# （四）如何配置VPN，在安卓手机，通过NekoBox上实现双层代理？

部分安卓设备的伙伴要为设备配置全局代理，且使用场景较为多样，这时可以使用NekoBox。由于市面上购买的许多 Socks5 代理 IP 无法在中国大陆直接访问，您需要先准备好自己的梯子节点，再通过NekoBox配置双层代理，将 Socks5 代理流量经梯子节点转发出去。

安卓手机链接ip工具：NekoBox

NekoBox下载地址：https://github.com/Matsuridayo/NekoBoxForAndroid/releases

<a id="sec4-1"></a>

## 4.如何配置NekoBox

<a id="sec4-1-1"></a>

### 4.1.打开NekoBox导入咱们的中转节点

节点参考云梯：https://my.ytjscloud.com/auth/login

![图4-1](./img/4-1.png)

<a id="sec4-1-2"></a>

### 4.2导入中转节点

先去页面保存这个链接，点击右上角加号，选择从剪切板导入，会出现一个弹窗，点击是即可成功导入NekoBox

![图4-2](./img/4-2.png)

![图4-3](./img/4-3.png)

<a id="sec4-1-3"></a>

### 4.3点击左上角回到配置页面添加自己购买的ip，点击右上角加号，手动输入选择ip支持的协议如socks5，名称也可以自定义

很多ip商直接给出的格式是XXX.XXX.XX.XXX:XXXX:XXXXXXXX:XXXXXXXXXXX很多小伙伴就不知道那部分信息是该填写哪里了最简单的就是按照冒拆分，第一个冒号前为服务器，第二个冒号前为端口第三个冒号前为用户名，剩下的就是密码了

![图4-4](./img/4-4.png)

<a id="sec4-1-4"></a>

### 4.4进行链式代理操作

右上角加号添加---手动输入---滑动到最下方找到链式代理，添加服务器配置【顺序固定梯子-购买ip】

![图4-5](./img/4-5.png)

![图4-6](./img/4-6.png)

<a id="sec4-1-5"></a>

### 4.5选中链式代理并启动，判断是否为使用的ip

![图4-7](./img/4-7.png)

![图4-8](./img/4-8.png)

注意：安卓链式代理顺序必须为出海节点在上方，落地节点在下方，顺序错误将导致无法连接
