## MagiskFakehttp

Run fakehttp on boot with Magisk

> 由于 `FakeHTTP` 目前正处于初步开发阶段，故使用方法在未来可能会发生变化！

### 使用方法

进入 [Releases](https://github.com/Droid-MAX/magisk-fakehttp/releases/latest) 页面，下载 `MagiskFakehttp-[VERSION].zip` 压缩包。在 `Magisk` 、 `KernelSU` 或 `APatch` 管理器当中安装该模块后重启。

模块默认配置文件位于 `/sdcard/.fakehttp.conf` ，默认日志文件位于 `/sdcard/.fakehttp.log` ，默认启用安静模式 `silent mode` ，默认监听 `wlan0` 接口，默认使用的混淆参数为 `www.speedtest.cn` ，使用 `iptables` 命令来创建防火墙规则，同时处理出站及入站的 `IPv4/IPv6` 流量。

若需要禁止输出日志文件，注释掉或者删除配置文件中的 `logfile` 变量所在行代码，重启后即可生效。

当在配置文件中指定了 `payload` 参数后， `hostname` 参数将会被忽略。

### 适用平台

详见：[各系统支持情况](https://github.com/MikeWang000000/FakeHTTP/wiki/%E5%90%84%E7%B3%BB%E7%BB%9F%E6%94%AF%E6%8C%81%E6%83%85%E5%86%B5)

内核： Linux >= 3.8

依赖： nft >= 0.9.6 或者 iptables >= 1.4.20

### 开源许可证

GNU General Public License v3.0
