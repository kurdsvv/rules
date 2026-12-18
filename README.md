# 简介

本项目生成适用于 [**Clash Premium 内核**](https://github.com/Dreamacro/clash/releases/tag/premium)的规则集（RULE-SET），同时适用于所有使用 Clash Premium 内核的 Clash 图形用户界面（GUI）客户端。使用 GitHub Actions 北京时间每天早上 6:30 自动构建，保证规则最新。




### 使用方式

要想使用本项目的规则集，只需要在 Clash 配置文件中添加如下 `rule-providers` 和 `rules`。

#### Rule Providers 配置方式

```yaml
rule-providers:
  Myrejetct:
    type: http
    behavior: domain
    url: https://anti-ad.net/clash.yaml
    path: ./ruleset/Myrejetct.yaml
    interval: 259200
  cncidr:
    type: http
    behavior: ipcidr
    url: https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/cncidr.txt
    path: ./ruleset/cncidr.yaml
    interval: 259200

  proxy:
    type: http
    behavior: domain
    url:  https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/proxy.txt
    path: ./ruleset/proxy.yaml
    interval: 259200
  direct:
    type: http
    behavior: domain
    url: https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/direct.txt
    path: ./ruleset/direct.yaml
    interval: 259200
  cfdomain:
    type: http
    behavior: domain
    url: https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/cf-domain.txt
    path: ./ruleset/cfdomain.yaml
    interval: 259200
    
  openai:
    type: http
    behavior: domain
    url: https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/openai.txt
    path: ./ruleset/openai.yaml
    interval: 259200    

  lancidr:
    type: http
    behavior: ipcidr
    url: https://raw.githubusercontent.com/kurdsvv/rules/master/Clash-Rule/lancidr.txt
    path: ./ruleset/lancidr.yaml
    interval: 259200
  telegramcidr:
    type: http
    behavior: ipcidr
    url: https://raw.githubusercontent.com/kurdsvv/rules/master/Clash-Rule/telegramcidr.txt
    path: ./ruleset/telegramcidr.yaml
    interval: 259200

  DropIP:
    type: http
    behavior: ipcidr
    url: https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/DropIP.txt
    path: ./ruleset/DropIP.yaml
    interval: 259200

  private:
    type: http
    behavior: domain
    url: https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/private.txt
    path: ./ruleset/private.yaml
    interval: 259200
  reject:
    type: http
    behavior: domain
    url: https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/Reject.txt
    path: ./ruleset/reject.yaml
    interval: 259200
  Cloudflare:
    type: http
    behavior: ipcidr
    url: https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/Cloudflare.txt
    path: ./ruleset/Cloudflare.yaml
    interval: 259200
  Google:
    type: http
    behavior: ipcidr
    url: https://raw.githubusercontent.com/kurdsvv/rules/master/Clash-Rule/Google.txt
    path: ./ruleset/Google.yaml
    interval: 259200
  applications:
    type: http
    behavior: classical
    url: https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/applications.txt
    path: ./ruleset/applications.yaml
    interval: 259200

  icloud:
    type: http
    behavior: domain
    url: "https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/icloud.txt"
    path: ./ruleset/icloud.yaml
    interval: 259200
  
  apple:
    type: http
    behavior: domain
    url: "https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/apple.txt"
    path: ./ruleset/apple.yaml
    interval: 259200

  tld-cn:
    type: http
    behavior: domain
    url: "https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/tld-cn.txt"
    path: ./ruleset/tld-cn.yaml
    interval: 259200

  tld-not-cn:
    type: http
    behavior: domain
    url: "https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/tld-not-cn.txt"
    path: ./ruleset/tld-not-cn.yaml
    interval: 259200
```

#### 白名单模式 Rules 配置方式（推荐）

- 白名单模式，意为「**没有命中规则的网络流量，统统使用代理**」，适用于服务器线路网络质量稳定、快速，不缺服务器流量的用户。
- 以下配置中，除了 `DIRECT` 和 `REJECT` 是默认存在于 Clash 中的 policy（路由策略/流量处理策略），其余均为自定义 policy，对应配置文件中 `proxies` 或 `proxy-groups` 中的 `name`。如你直接使用下面的 `rules` 规则，则需要在 `proxies` 或 `proxy-groups` 中手动配置一个 `name` 为 `PROXY` 的 policy。
- 如你希望 Apple、iCloud 和 Google 列表中的域名使用代理，则把 policy 由 `DIRECT` 改为 `PROXY`，以此类推，举一反三。
- 如你不希望进行 DNS 解析，可在 `GEOIP` 规则的最后加上 `,no-resolve`，如 `GEOIP,CN,DIRECT,no-resolve`。

```yaml
rules:
  - AND,((NETWORK,UDP),(DST-PORT,443)),REJECT
  - PROCESS-NAME,Telegram.exe,Telegram
  - RULE-SET,reject,REJECT
  - RULE-SET,applications,REJECT
  - RULE-SET,Cloudflare,DIRECT,no-resolve
  - RULE-SET,cncidr,DIRECT,no-resolve
  - RULE-SET,private,cf-conn
  - RULE-SET,proxy,节点选择
  - RULE-SET,openai,cf-conn
  - RULE-SET,telegramcidr,Telegram
  - RULE-SET,direct,DIRECT
  - RULE-SET,apple,DIRECT
  - RULE-SET,cfdomain,cf-conn
  - RULE-SET,Cloudflare,cf-conn
  - RULE-SET,lancidr,DIRECT
  - MATCH,MATCH
```

### WARP 使用方式

要想使用本项目的规则集，只需要在 Clash 配置文件中添加如下 `rule-providers` 和 `rules`。

#### Rule Providers 配置方式

```yaml
rule-providers:
  # 内网 / RFC1918 网段（CIDR 列表，避免局域网流量被 MATCH 丢进代理）
  lan-ip:
    type: http
    behavior: ipcidr
    format: yaml
    interval: 86400
    proxy: DIRECT
    path: ./ruleset/lancidr.yaml
    url: "https://raw.githubusercontent.com/kurdsvv/rules/master/Clash-Rule/lancidr.txt"
  private:
    type: http
    behavior: domain
    format: yaml
    interval: 86400
    proxy: DIRECT
    path: ./ruleset/private.yaml
    url: "https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/private.txt"
  ads:
    type: http
    behavior: domain
    format: yaml
    interval: 86400
    proxy: DIRECT
    path: ./ruleset/Reject.yaml
    url: "https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/Reject.txt"
  cn-domain:
    type: http
    behavior: domain
    format: yaml
    interval: 86400
    proxy: DIRECT
    path: ./ruleset/direct.yaml
    url: "https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/direct.txt"
  cn-ip:
    type: http
    behavior: ipcidr
    format: yaml
    interval: 86400
    proxy: DIRECT
    path: ./ruleset/cncidr.yaml
    url: "https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/cncidr.txt"
  proxy-domain:
    type: http
    behavior: domain
    format: yaml
    interval: 86400
    proxy: DIRECT
    path: ./ruleset/proxy.yaml
    url: "https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/proxy.txt"
  cfdomain:
    type: http
    behavior: domain
    url: https://raw.githubusercontent.com/kurdsvv/rules/refs/heads/master/Clash-Rule/cf-domain.txt
    path: ./ruleset/cfdomain.yaml
    interval: 259200
```

#### 白名单模式 Rules 配置方式（推荐）

- 白名单模式，意为「**没有命中规则的网络流量，统统使用代理**」，适用于服务器线路网络质量稳定、快速，不缺服务器流量的用户。
- 以下配置中，除了 `DIRECT` 和 `REJECT` 是默认存在于 Clash 中的 policy（路由策略/流量处理策略），其余均为自定义 policy，对应配置文件中 `proxies` 或 `proxy-groups` 中的 `name`。如你直接使用下面的 `rules` 规则，则需要在 `proxies` 或 `proxy-groups` 中手动配置一个 `name` 为 `PROXY` 的 policy。
- 如你希望 Apple、iCloud 和 Google 列表中的域名使用代理，则把 policy 由 `DIRECT` 改为 `PROXY`，以此类推，举一反三。
- 如你不希望进行 DNS 解析，可在 `GEOIP` 规则的最后加上 `,no-resolve`，如 `GEOIP,CN,DIRECT,no-resolve`。

```yaml
rules:
  # 内网 / RFC1918 网段直连，必须在最前
  - RULE-SET,lan-ip,DIRECT,no-resolve
  # 局域网 / 私有域名直连
  - RULE-SET,private,🏠 落地选择
  # 广告拦截
  - RULE-SET,ads,REJECT
  # 国内域名直连
  - RULE-SET,cn-domain,DIRECT
  # 国内 IP 直连（no-resolve：不触发额外 DNS 解析）
  - RULE-SET,cn-ip,DIRECT,no-resolve
  # 境外域名走代理（先经「🏠 落地选择」：默认首项 🚀 节点选择 = 不套落地）
  - RULE-SET,cfdomain,🏠 落地选择
  - RULE-SET,proxy-domain,🏠 落地选择
  # geodata 兜底：国内 IP 仍直连
  - GEOIP,CN,DIRECT
  # 其余全部走代理（经「🏠 落地选择」出网）
  - MATCH,🏠 落地选择
```

