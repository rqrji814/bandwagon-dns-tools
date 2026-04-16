# 搬瓦工 DNS：彻底解决解析慢、污染、重启失效三大痛点

买了搬瓦工 VPS，配好了一切，结果发现访问 Google、YouTube 莫名卡顿——ping 延迟明明没问题，流量消耗也正常，但就是慢。很多人折腾半天找不到原因，最后才发现：罪魁祸首是 DNS。

这篇文章就专门聊搬瓦工 VPS 的 DNS 问题：从常见症状到根本原因，再到具体的解决方案，一篇搞定。

---

## 一、你可能正在被这几个 DNS 问题折磨

**症状一：访问海外网站莫名变慢**

搬瓦工所有服务器默认预装了 `172.31` 开头的内网 DNS 服务器，这本来是官方为了解锁 ChatGPT、Netflix 等流媒体专门配置的。但随着搬瓦工已经在机房层面原生解锁了这些服务，内网 DNS 的历史使命基本完成，却还在继续工作——而且还在拖累你的解析速度，平均多出 40~60 毫秒的额外延迟。

**症状二：改了 `/etc/resolv.conf`，重启就恢复**

很多人发现直接修改 `/etc/resolv.conf` 可以生效，但一重启机器，配置就自动还原成了 `172.31.x.x`。原因是 Linux 系统的 `systemd-resolved` 或 `NetworkManager` 服务会在重启时重新写入这个文件，覆盖你的手动修改。

**症状三：域名解析结果不正确（DNS 污染）**

更严重的情况是，系统 DNS 被劫持或缓存了错误结果，导致某些域名的 IP 解析错误，即使代理配置是正确的，访问仍然会失败。用 `nslookup google.com` 一看，返回的 IP 根本不是 Google 的真实地址。

---

## 二、搬瓦工 DNS 问题的根本原因

问题核心有三层。

第一层是**内网 DNS 残留**。搬瓦工官方在所有 KVM VPS 上预装了 `172.31.255.2` 这样的内网地址作为首选 DNS，最初目的是 DNS 级别的流媒体解锁。现在这个功能已经不需要了，但 DNS 配置还在。

第二层是**resolv.conf 被系统托管**。在现代 Linux 发行版（Debian 11/12、Ubuntu 22.04+）上，`/etc/resolv.conf` 往往是 `/run/systemd/resolve/stub-resolv.conf` 的软链接，由 `systemd-resolved` 服务动态管理。你直接编辑它，下次重启就白改了。

第三层是**DNS 缓存污染**。`systemd-resolved` 有时会缓存错误的解析结果，导致长期无法访问某些域名，即使切换到代理模式也无济于事。

---

## 三、四种解决方案，从简单到彻底

### 方案一：一键脚本替换（最简单）

这是社区里流传最广的方法，一行命令搞定：

bash
chattr -i /etc/resolv.conf 2>/dev/null
echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "nameserver 1.1.1.1" >> /etc/resolv.conf
chattr +i /etc/resolv.conf


执行完之后，`/etc/resolv.conf` 被强制锁定为不可修改（`chattr +i` 的效果），即使 `systemd-resolved` 或 `NetworkManager` 想覆盖它，也没法动。

验证是否生效：

bash
cat /etc/resolv.conf


输出应该只剩下两行 nameserver，再也没有 `172.31` 开头的内容。

### 方案二：通过 NetworkManager 配置（适合 CentOS/Rocky Linux）

如果你的搬瓦工装的是 CentOS 或 Rocky Linux 系统，推荐用 `nmcli` 命令操作：

bash
# 第一步：设置新 DNS
sudo nmcli con mod "System eth0" ipv4.dns "8.8.8.8 1.1.1.1"

# 第二步：忽略 DHCP 自动分配的 DNS
sudo nmcli con mod "System eth0" ipv4.ignore-auto-dns yes

# 第三步：重启网络接口
sudo nmcli con up "System eth0"


这种方式是把 DNS 配置写进网络接口的持久化配置文件，真正的永久生效，不依赖 resolv.conf 的锁定技巧。

### 方案三：禁用 systemd-resolved（Debian/Ubuntu 彻底方案）

对于 Debian 11/12 和 Ubuntu 22.04 用户，最彻底的做法是直接关掉 `systemd-resolved`：

bash
# 停止并禁用 systemd-resolved
sudo systemctl disable --now systemd-resolved

# 删除原来的软链接（如果 resolv.conf 是链接的话）
sudo rm /etc/resolv.conf

# 手写新配置
sudo bash -c 'cat > /etc/resolv.conf << EOF
nameserver 8.8.8.8
nameserver 1.1.1.1
EOF'

# 锁定文件防止被覆盖
sudo chattr +i /etc/resolv.conf


操作完之后重启服务器，验证 DNS 是否正常：

bash
nslookup google.com


如果返回了 `142.250.x.x` 这样的真实 Google IP，就说明成功了。

### 方案四：域名解析到搬瓦工 VPS（建站场景）

上面三种方案都是针对 VPS 系统本身的 DNS 配置。如果你是想把自己的域名解析到搬瓦工 VPS 上建站，操作思路完全不同。

建站场景的 DNS 流程是这样的：

1. 在域名注册商（阿里云、Cloudflare、Dynadot 等）处，把域名的 Name Server 修改为你选择的 DNS 解析服务商。
2. 在 DNS 解析服务商（推荐 Cloudflare 免费版或 DNSPod）处，添加一条 A 记录，把你的域名指向搬瓦工 VPS 的 IP 地址。
3. 等待 DNS 生效（通常 5~30 分钟，最长 48 小时）。
4. 用 `ping 你的域名` 验证是否返回了 VPS 的 IP。

如果你使用 Cloudflare 作为 DNS，额外还能获得免费的 CDN 加速和基础 DDoS 防护，是建站用户的优选。

> 特别提醒：更换搬瓦工机房之后，VPS 的 IP 地址会变化，记得同步更新 DNS 的 A 记录，否则网站会无法访问。

---

## 四、推荐 DNS 服务器对比

修改 DNS 的关键是选对 DNS 服务器，不同的选择在速度、隐私、稳定性上各有侧重：

| DNS 服务商 | 地址 | 特点 | 适合场景 |
|-----------|------|------|---------|
| Google DNS | `8.8.8.8 / 8.8.4.4` | 速度快、全球节点多、最广泛 | 搬瓦工美西/日本机房首选 |
| Cloudflare | `1.1.1.1 / 1.0.0.1` | 注重隐私、速度极快 | 追求隐私安全的用户 |
| Quad9 | `9.9.9.9` | 自动过滤恶意域名 | 对安全有要求的用户 |
| AliDNS | `223.5.5.5 / 223.6.6.6` | 国内解析快 | 搬瓦工香港节点 + 中文网站 |

对于大多数搬瓦工用户，`8.8.8.8 + 1.1.1.1` 的组合就是最省心的选择：一主一备，速度快，稳定性也有保障。

---

## 五、搬瓦工套餐全览

要做好这些 DNS 配置，前提当然是先有一台靠谱的搬瓦工 VPS。下面是目前官网在售的主要套餐汇总，覆盖从入门到高端的各种需求。

| 套餐系列 | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买链接 |
|---------|------|------|--------|------|------|---------|
| KVM 套餐 A | 1024 MB | 20 GB SSD | 1 TB | 1 Gbps | $49.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=80238&pid=57) |
| KVM 套餐 B | 2 GB | 40 GB SSD | 2 TB | 1 Gbps | $52.99/半年（$99.99/年） |  [立即购买](https://bwh81.net/aff.php?aff=80238&pid=58) |
| CN2 GIA-E 套餐 A | 1 GB | 20 GB SSD | 1 TB | 2.5 Gbps | $49.99/季（$169.99/年） |  [立即购买](https://bwh81.net/aff.php?aff=80238&pid=87) |
| CN2 GIA-E 套餐 B | 2 GB | 40 GB SSD | 2 TB | 2.5 Gbps | $89.99/季（$299.99/年） |  [立即购买](https://bwh81.net/aff.php?aff=80238&pid=88) |
| CN2 GIA-E 套餐 C | 4 GB | 80 GB SSD | 3 TB | 2.5 Gbps | $17.99/月（$559.99/年） |  [立即购买](https://bwh81.net/aff.php?aff=80238&pid=89) |
| 香港 CN2 GIA A | 2 GB | 40 GB SSD | 500 GB | 1 Gbps | $89.99/月（$899.99/年） |  [立即购买](https://bwh81.net/aff.php?aff=80238&pid=95) |
| 香港 CN2 GIA B | 4 GB | 80 GB SSD | 1 TB | 1 Gbps | $155.99/月（$1559.99/年） |  [立即购买](https://bwh81.net/aff.php?aff=80238&pid=96) |

**套餐选购建议：**

- 刚入门、预算有限 → **KVM 套餐**，$49.99/年，最便宜，能用
- 速度和性价比并重 → **CN2 GIA-E 套餐 A**，$49.99/季，三网高端线路（电信 CN2 GIA + 移动 CMIN2 + 联通 CUP），12 个以上机房随意切换，是大多数人的首选
- 极低延迟要求 → **香港 CN2 GIA 套餐**，价格不便宜，但延迟、稳定性都是天花板水平

目前搬瓦工支持使用优惠码 **BWHCGLUKKB** 享受约 6.77% 的循环折扣，购买时记得用上，一年下来也能省出不少。

👉 [点击前往搬瓦工官网查看所有套餐](https://bwh81.net/aff.php?aff=80238)

---

## 六、常见问题汇总

**Q：改完 DNS 之后，VPS 速度真的有提升吗？**

实测有效果。对于搬瓦工美西机房（本来延迟就在 150ms+），把内网 DNS 换掉之后，解析阶段的额外延迟基本消失，实际使用体验尤其是打开网页的响应速度会有明显改善。

**Q：锁定 resolv.conf 之后，以后想改怎么办？**

先解锁再修改即可：

bash
chattr -i /etc/resolv.conf  # 解锁
vi /etc/resolv.conf          # 修改
chattr +i /etc/resolv.conf  # 重新锁定


**Q：搬瓦工换机房之后，DNS 设置需要重新做吗？**

VPS 系统内部的 DNS 配置（resolv.conf 里的 nameserver）不会因为换机房而重置，一次配置长期有效。但如果你换机房后 IP 变了，需要去 DNS 解析服务商那里更新 A 记录，指向新的 IP。

**Q：KiwiVM 面板里有没有直接改 DNS 的选项？**

没有。搬瓦工的 KiwiVM 控制面板只提供基础的 VPS 管理功能（开关机、重装系统、迁移机房等），DNS 配置需要 SSH 登录进去手动操作。

---

## 总结

搬瓦工 DNS 的问题其实很有规律性：默认的内网 DNS 早就该退场，而系统文件的动态管理又让手动修改容易失效。掌握 `chattr +i` 锁文件技巧，或者用 `nmcli` 写进网络配置，就能一次性解决"改了又恢复"的烦恼。

配完 DNS，再配上合适的搬瓦工套餐，整个 VPS 的网络体验才算真正到位。

👉 [前往搬瓦工选购 VPS 套餐（支持支付宝付款）](https://bwh81.net/aff.php?aff=80238)
