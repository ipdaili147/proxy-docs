<div class="hero">
  <h1 class="hero-title">如何在各类设备中配置 VPN 并设置代理 IP</h1>
  <p class="hero-sub">指纹浏览器 / Windows / 苹果设备 / 安卓，四种场景的双层代理配置全流程</p>
</div>

## 快速导航

<div class="card-grid">
<a class="card" href="#/README?id=sec1">
  <span class="card-no">01</span>
  <span class="card-title">指纹浏览器 + Socks5</span>
  <span class="card-desc">xxyun 全局代理 + TUN 模式，指纹浏览器直连 Socks5 IP</span>
</a>
<a class="card" href="#/README?id=sec2">
  <span class="card-no">02</span>
  <span class="card-title">Windows · v2rayN</span>
  <span class="card-desc">导入梯子订阅 + 链式分组，实现电脑端双层代理</span>
</a>
<a class="card" href="#/README?id=sec3">
  <span class="card-no">03</span>
  <span class="card-title">苹果 / iPad / Mac · 小火箭</span>
  <span class="card-desc">Shadowrocket 订阅导入 + 代理通过，实现链式代理</span>
</a>
<a class="card" href="#/README?id=sec4">
  <span class="card-no">04</span>
  <span class="card-title">安卓 · NekoBox</span>
  <span class="card-desc">剪切板导入订阅 + 链式代理，注意节点上下顺序</span>
</a>
</div>

> **图片说明**：文中每处 `![图x-x](./img/x-x.png)` 就是图片占位。把你自己的截图按同名上传到 `docs/img/` 目录（如 `1-1.png`、`2-4-1.png`），刷新页面就会自动显示，不用改任何文字。

---

<a id="sec1"></a>

# 一、如何配置 VPN，在指纹浏览器上使用 Socks5 IP？

<div class="lead">市面上购买的许多 Socks5 代理 IP 无法直接在中国大陆访问，因此您需要先配置代理工具。在此推荐使用 <strong>xxyun</strong>，下载地址：<a href="https://xxyun.ai" target="_blank" rel="noopener">https://xxyun.ai</a></div>

<div class="warn">
<strong>请注意</strong>：XX 云不支持节点导出功能，因此无法用于构建双层代理。它仅支持通过指纹浏览器使用 Socks5 IP，需要构建双层代理的情况下不建议使用 XX 云。
</div>

## 1.1 打开 xxyun 全局代理并建立连接

1. 打开 xxyun 客户端，将连接模式切换为【全局】
2. 点击圆形电源按钮，建立连接

![图1-1：xxyun 全局模式连接界面](./img/1-1.png)

## 1.2 点击设置，选择 TUN 模式

1. 左侧菜单进入【设置】，打开【TUN 模式】开关
2. 部分用户首次使用需要先下载 / 安装 TUN 服务

> **TUN 模式**：所有系统流量强制走代理，保持稳定的全局状态。

![图1-2：TUN 模式开关位置](./img/1-2.png)

## 1.3 指纹浏览器操作

以**比特指纹浏览器**为例：

1. 左侧菜单进入【浏览器窗口】
2. 点击【创建窗口】，弹出新建窗口弹窗

![图1-3：新建浏览器窗口](./img/1-3.png)

## 1.4 输入自己购买的代理信息

以自行购买的代理为例，在窗口的代理设置中填入信息：

| 填写项 | 说明 |
| --- | --- |
| 代理方式 | 选择「代理自定义」 |
| 代理类型 | 选择 `Socks5` |
| 主机 / 端口 / 账号 / 密码 | 按下方拆分规则填写 |

![图1-4：代理信息填写界面](./img/1-4.png)

> **IP 格式怎么拆？**很多 IP 商直接给出的格式是 `XXX.XXX.XX.XXX:XXXX:XXXXXXXX:XXXXXXXXXXX`，很多小伙伴不知道哪部分信息该填哪里。最简单的方法就是**按冒号拆分**：
>
> - 第一个冒号前 → **主机**
> - 第二个冒号前 → **端口**
> - 第三个冒号前 → **账号**
> - 剩下的部分 → **密码**

## 1.5 如何判断自己是否连上了 IP

按照正确格式输入后，点击【代理检测】。页面出现下方的绿色提示，并且显示的 IP 与您购买的出口 IP 一致，就说明配置成功了。

![图1-5：代理检测成功提示](./img/1-5.png)

---

<a id="sec2"></a>

# 二、如何配置 VPN，在 Windows 操作系统上，通过 v2rayN 实现双层代理？

<div class="lead">部分朋友需要为电脑配置全局代理，且使用场景较为多样，这时可以使用 <strong>v2rayN</strong>。由于市面上购买的许多 Socks5 代理 IP 无法在中国大陆直接访问，您需要先准备好自己的梯子节点，再通过 v2rayN 配置双层代理，将 Socks5 代理流量经梯子节点转发出去。</div>

- v2rayN 下载地址：<a href="https://github.com/2dust/v2rayN/releases" target="_blank" rel="noopener">https://github.com/2dust/v2rayN/releases</a>
- 梯子节点（云梯）：<a href="https://my.ytjscloud.com/auth/login" target="_blank" rel="noopener">https://my.ytjscloud.com/auth/login</a>

## 2.1 复制梯子节点的订阅链接

找到梯子网站，购买完成后复制他们提供的订阅链接。

![图2-1：复制订阅链接](./img/2-1.png)

## 2.2 点击配置项，从剪切板导入分享链接

在 v2rayN 顶部菜单点击【配置项】→ 选择「从剪切板导入分享链接」，导入完成后界面如下。

![图2-2：从剪切板导入分享链接](./img/2-2.png)

> 这时订阅链接已经导入成功了，但分组里面还是空的——是不是没导入成功？其实已经导入好了，只是**还没有更新订阅数据**，往下走第 2.3 步即可。

## 2.3 更新分组里的订阅数据

1. 顶部切换到【订阅分组】
2. 点击更新订阅数据，按自己实际需求选择更新方式（不使用代理更新也可以）

![图2-3：更新订阅数据](./img/2-3.png)

![图2-4：更新完成状态](./img/2-4.png)

## 2.4 导入自己购买的 IP

### 2.4.1 添加节点

1. 点击【配置项】，按照自己购买的 IP 所支持的协议进行添加
2. 备注可以按自己习惯的方式命名，最后点击确认添加

> **IP 格式拆分**：很多 IP 商直接给出的格式是 `XXX.XXX.XX.XXX:XXXX:XXXXXXXX:XXXXXXXXXXX`，按冒号拆分即可——第一个冒号前为**主机**，第二个冒号前为**端口**，第三个冒号前为**账号**，剩下的为**密码**。

![图2-4-1：添加自定义节点](./img/2-4-1.png)

![图2-4-2：填写节点信息](./img/2-4-2.png)

### 2.4.2 查看已添加的节点

把下拉栏拉到最下面，就可以看到自己刚添加的节点信息。

![图2-4-3：列表中查看新增节点](./img/2-4-3.png)

## 2.5 添加链式分组

### 2.5.1 打开订阅分组设置

点击顶部【订阅分组】→ 进入「订阅分组设置」。

![图2-5-1：订阅分组设置入口](./img/2-5-1.png)

### 2.5.2 新建链式代理分组

新增一个订阅分组，分组类型选择**链式代理**，分别选择前置节点和落地节点（别名也可以自己取），确认即可。

![图2-5-2：新建链式分组](./img/2-5-2.png)

这时候分组就创建好了，可以看到分组列表里多了一个链式分组。

![图2-5-3：分组创建完成](./img/2-5-3.png)

## 2.6 把落地节点复制粘贴到链式分组中并启用

### 2.6.1 复制落地节点

选中你的落地节点，按 `Ctrl + C` 复制，显示复制成功即完成。

![图2-6-1：复制落地节点](./img/2-6-1.png)

### 2.6.2 粘贴到链式分组

选择自己创建的订阅分组，按 `Ctrl + V` 把节点粘贴到分组内。

![图2-6-2：粘贴进链式分组](./img/2-6-2.png)

### 2.6.3 启用节点

在链式分组里选中自己的落地节点，按 `Enter` 键启用。

![图2-6-3：选中并启用节点](./img/2-6-3.png)

## 2.7 验证自己的 IP 是否是购买的 IP

打开网站 <a href="https://www.todetect.cn" target="_blank" rel="noopener">todetect.cn</a>，确认显示的是您购买的落地 IP。

![图2-6-4：IP 检测结果](./img/2-6-4.png)

> 至此，v2rayN 的教程就结束了。

---

<a id="sec3"></a>

# 三、如何配置 VPN，在苹果 / iPad / Mac 上使用，通过小火箭，实现双层代理？

<div class="lead">部分苹果 / iPad / Mac 设备的伙伴要为设备配置全局代理，且使用场景较为多样，这时可以使用<strong>小火箭（Shadowrocket）</strong>。由于市面上购买的许多 Socks5 代理 IP 无法在中国大陆直接访问，您需要先准备好自己的梯子节点，再通过小火箭配置双层代理，将 Socks5 代理流量经梯子节点转发出去。</div>

<div class="warn">小火箭软件需要<strong>海外 Apple ID 付费购买</strong>。梯子节点参考云梯：<a href="https://my.ytjscloud.com/auth/login" target="_blank" rel="noopener">https://my.ytjscloud.com/auth/login</a></div>

## 3.1 导入中转节点

把订阅链接复制粘贴到手机备忘录或微信里都可以。

1. 点击右上角 `+` 号
2. 类型选择 `Subscribe`
3. 把复制好的内容粘贴到 URL 里并保存（或直接扫描二维码绑定）

![图3-1：添加订阅](./img/3-1.png)

这时候就能看到云梯的节点列表了。

![图3-2：订阅节点列表](./img/3-2.png)

## 3.2 导入自己购买的 IP

按自己购买 IP 的支持类型，选择对应的协议进行导入。

![图3-3：新增节点](./img/3-3.png)

![图3-4：填写节点信息](./img/3-4.png)

<div class="warn">注意：信息一定要填写完整，否则可能导致无法连接。</div>

## 3.3 进行链式代理操作【选择代理通过】

编辑刚添加的节点，找到【代理通过】选项，选择你的中转节点。

![图3-5：代理通过设置](./img/3-5.png)

## 3.4 选择自己的 IP 并验证

选中该 IP，打开总开关，然后打开 IP 查询网站，确认是否为您购买的 IP。

![图3-6：启动代理](./img/3-6.png)

![图3-7：IP 查询结果](./img/3-7.png)

> **注**：小火箭连通性测试显示超时，是因为它的连通性检测是以 **ping** 来判断延迟的，而市面上售卖的代理 IP 部分是禁 ping 的。可以直接打开 <a href="https://www.todetect.cn" target="_blank" rel="noopener">todetect.cn</a> 检测代理 IP 的连通性、IP 位置是否发生变化。

---

<a id="sec4"></a>

# 四、如何配置 VPN，在安卓手机上，通过 NekoBox 实现双层代理？

<div class="lead">部分安卓设备的伙伴要为设备配置全局代理，且使用场景较为多样，这时可以使用 <strong>NekoBox</strong>。由于市面上购买的许多 Socks5 代理 IP 无法在中国大陆直接访问，您需要先准备好自己的梯子节点，再通过 NekoBox 配置双层代理，将 Socks5 代理流量经梯子节点转发出去。</div>

- NekoBox 下载地址：<a href="https://github.com/Matsuridayo/NekoBoxForAndroid/releases" target="_blank" rel="noopener">https://github.com/Matsuridayo/NekoBoxForAndroid/releases</a>
- 梯子节点（云梯）：<a href="https://my.ytjscloud.com/auth/login" target="_blank" rel="noopener">https://my.ytjscloud.com/auth/login</a>

## 4.1 打开 NekoBox，准备导入中转节点

先在节点网站页面保存好订阅链接。

## 4.2 从剪切板导入中转节点

1. 点击右上角 `+` 号
2. 选择「从剪切板导入」
3. 弹窗出现后点击「是」，即可成功导入 NekoBox

![图4-1：添加菜单](./img/4-1.png)

![图4-2：导入成功提示](./img/4-2.png)

## 4.3 添加自己购买的 IP

1. 点击左上角回到配置页面
2. 点击右上角 `+` 号 → 选择「手动输入」
3. 协议选择 IP 支持的协议（如 `socks5`），名称可以自定义

![图4-3：手动添加节点](./img/4-3.png)

> **IP 格式拆分**：格式 `XXX.XXX.XX.XXX:XXXX:XXXXXXXX:XXXXXXXXXXX` 按冒号拆分即可——第一个冒号前为**服务器**，第二个冒号前为**端口**，第三个冒号前为**用户名**，剩下的为**密码**。

## 4.4 进行链式代理操作

右上角 `+` 号 →「手动输入」→ 滑到最下方找到【链式代理】，然后依次添加两条服务器配置，**顺序固定为：先梯子节点，后购买的 IP**。

![图4-4：链式代理入口](./img/4-4.png)

![图4-5：添加两条代理配置](./img/4-5.png)

## 4.5 选中链式代理并启动，判断是否为使用的 IP

选中该链式代理配置，点击底部飞机图标启动，然后访问 IP 查询网站，确认出口 IP。

![图4-6：启动链式代理](./img/4-6.png)

![图4-7：IP 查询结果](./img/4-7.png)

<div class="warn">注意：安卓链式代理顺序必须为<strong>出海节点在上方、落地节点在下方</strong>，顺序错误将导致无法连接。</div>
