This user manual expands and updates the keyword list used by the **[official Shadowrocket group](https://t.me/ShadowrocketApp)**. It describes most of the app's features and answers some common questions. Use lawful internet access when consulting this manual or using the associated software, and follow local laws and regulations. As ordinary users, we sincerely thank the original author and everyone who contributed to the related projects.

> [!TIP]
>
> **[Ready-to-use configuration](https://lowertop.github.io/Shadowrocket/lazy_group.conf "Version with policy groups")** <br>
>
> ```ruby
> https://lowertop.github.io/Shadowrocket/lazy_group.conf
> ```
> The ready-to-use configuration was designed for Shadowrocket and was first published in the [official group](https://t.me/ShadowrocketApp). It optimizes the settings and includes common rules, rule sets, proxy groups, and policy groups. It also comes with detailed parameter descriptions that you can read in plain text and suits users at nearly any experience level.
>
> This repository is kept in sync with the version posted in the official group. [Johnshall](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever)'s version is also kept in sync with this repository. Beginners are encouraged to [visit the official group](https://t.me/ShadowrocketApp) and use the offline version.

------

# Shadowrocket User Manual

[![AppStore](https://shadowlaunch.com/static/appstore.svg)](https://apps.apple.com/us/app/shadowrocket/id932747118 "AppStore")

> [!NOTE]
>
> **Shadowrocket** (often called **Little Rocket** by users) is a network proxy utility developed by **Shadow Launch Technology Limited** specifically for iOS devices. It also supports devices such as Apple TV. The app has officially supported macOS since version **2.2.70 (2712)**.

## [Contents](#contents)

> Click a **contents entry** to jump to the corresponding section<br>
> Click a **blue section heading** to return to the contents

> * [Home](#home)
    >
* [Quick Start](#quick-start)
>     * [Add Nodes](#add-nodes)
>     * [Protocol Types](#protocol-types)
>     * [Update Subscriptions](#update-subscriptions)
>     * [Sort Nodes](#sort-nodes)
>     * [Share and Organize Nodes](#share-and-organize-nodes)
>     * [Filter Subscription Nodes](#filter-subscription-nodes)
>     * [Proxy Pass and Proxy Chain](#proxy-pass-and-proxy-chain)
>     * [Global Routing](#global-routing)
>     * [Connectivity Test](#connectivity-test)
>     * [Change Test URL](#change-test-url)
>     * [Scenes](#scenes)
>     * [Easy Mode](#easy-mode)
>     * [Enable Fallback](#enable-fallback)
> * [Config](#config)
    >
* [Configuration Files](#configuration-files)
>     * [Use Config](#use-config)
>     * [Edit Config](#edit-config)
>     * [Edit Plain Text](#edit-plain-text)
>     * [Compile Config](#compile-config)
>     * [Preview Config](#preview-config)
>     * [Update Config](#update-config)
>     * [Rename](#rename)
>     * [Export Config](#export-config)
>     * [Extend Config](#extend-config)
>     * [General Parameters](#general-parameters)
>     * [Hidden Parameters](#hidden-parameters)💡
>     * [Add Rules](#add-rules)
>     * [Rule Priority](#rule-priority)
>     * [Rule Types](#rule-types)
>     * [Rule Policies](#rule-policies)
>     * [Rule Policy Parameters](#rule-policy-parameters)
>     * [APP Routing](#app-routing)
>     * [Update Rule Sets](#update-rule-sets)
>     * [Preview Rule Sets](#preview-rule-sets)
>     * [Change DNS](#change-dns)
>     * [DNS-over-PROXY](#dns-over-proxy)
>     * [What no-resolve Does](#what-no-resolve-does)
>     * [Proxy Groups](#proxy-groups)
>     * [Proxy Group Types](#proxy-group-types)
>     * [Hide Proxy Groups](#hide-proxy-groups)
>     * [Load Balancing](#load-balancing)
>     * [Rule Set URL](#rule-set-url)
>     * [Script URL](#script-url)
>     * [Duplicate Config](#duplicate-config)
>     * [Replace Policies](#replace-policies)
>     * [Test Rules](#test-rules)
>     * [Hosts](#hosts)
>     * [URL Rewrite](#url-rewrite)
>     * [Header Rewrite](#header-rewrite)
>     * [Body Rewrite](#body-rewrite)
>     * [Map Local](#map-local)
>     * [HTTPS Decryption](#https-decryption)
>     * [Scripts](#scripts)
>     * [Modules](#modules)
>     * [Edit Argument](#edit-argument)
>     * [Certificate Modules](#certificate-modules)
>     * [Identity Certificate Password](#identity-certificate-password)
>     * [Define Local Nodes](#define-local-nodes)
> * [Data](#data)
    >
* [Proxy Logs](#proxy-logs)
>     * [DNS Logs](#dns-logs)
>     * [Automatic iCloud Sync](#automatic-icloud-sync)
>     * [Node Data Management](#node-data-management)
>     * [Traffic Statistics](#traffic-statistics)
> * [Settings](#settings)
    >
* [Test Method](#test-method)
>     * [Widgets](#widgets)
>     * [Colors](#colors)
>     * [On Demand](#on-demand)
>     * [Tunnel](#tunnel)
>     * [Compatibility Mode](#compatibility-mode)
>     * [Proxy Chain](#proxy-chain)
>     * [Proxy Share](#proxy-share)
>     * [Proxy Type](#proxy-type)
>     * [UDP Relay](#udp-relay)
>     * [Disable STUN](#disable-stun)
>     * [Permissions](#permissions)
>     * [Hide the VPN Icon](#hide-the-vpn-icon)
>     * [GEOIP Database](#geoip-database)
>     * [Auto Update](#auto-update)
>     * [Moderated Policy Mechanism](#moderated-policy-mechanism)
> * [Other](#troubleshooting)
    >
* [Automatic Node Switching](#automatic-node-switching)
>     * [Subscription Problems](#subscription-problems)
>     * [Node Flags](#node-flags)
>     * [Node Exclamation Mark](#node-exclamation-mark)
>     * [WeChat Keeps Loading](#wechat-keeps-loading)
>     * [Missing Modules](#missing-modules)
>     * [Modules Stop Working](#modules-stop-working)
>     * [VPN Disconnects Automatically](#vpn-disconnects-automatically)
>     * [Proxy Detection](#proxy-detection)
>     * [Build Requirements](#build-requirements)
>     * [URL-Schemes](#url-schemes)

------

## [Home](#contents)

### [Quick Start](#contents)

>
> * [Home](#home) > [Add Nodes](#add-nodes)
> * [Settings](#settings) > [Test Method](#test-method) > **CONNECT**
> * [Home](#home) > [Connectivity Test](#connectivity-test) > Select an available node and connect
>
> * On first launch, you are prompted to **install a VPN configuration profile**. Tap **OK** and **Allow** before using the app.

### [Add Nodes](#contents)

> Shadowrocket accepts several server subscription formats and supports many [proxy protocol types](#protocol-types), including [WireGuard nodes](#add-wireguard-nodes).
>
> * On **Home**, tap the scanner at the top left to add a server by QR code.
    >
    >   _The scanner requires camera access._
>
> * Copy a server link such as `trojan://*`, `vmess://*`, or `vless://*`. Open Shadowrocket to detect and import it.
    >
    >   _Automatic detection requires access to the clipboard._
>
> * Home > Top-right `➕` > Type `Subscribe` > Enter the server subscription link in the URL field > Save
    >
    >   _To add the same subscription more than once, append a different fragment to each copy of the URL, such as `#1`, `#2`, or `#3`._
    >
    >   _To hide all servers in a subscription by default, touch and hold the subscription and choose **Hide**. This has the same effect as setting its maximum server count to `0`._
>
> * To add a server manually, tap **+** at the top right of **Home**, select its protocol, enter the settings, and save it.
>
> * For compatibility with some other configuration file formats, Shadowrocket also supports [defining local nodes](#define-local-nodes) in a configuration file. Use [Add Nodes](#add-nodes) as the primary method.
>
> _If adding or refreshing a subscription fails, see [Subscription Problems](#subscription-problems)._
>
> > <a id="add-wireguard-nodes"></a>**Add WireGuard nodes**
> >
> > * Home > Top-right `➕` > Select `WireGuard` for Type, then fill in the configuration.
> >
> > * Copy a `WireGuard` configuration in the following format. When you open Shadowrocket, an **Add dialog** appears automatically. Tap Add.
      > >
      > >   ```ruby
> >   [Interface]
> >   PrivateKey = xxxxxx
> >   Address = 172.16.0.2/32
> >   DNS = 1.1.1.1
> >   MTU = 1420
> >   [Peer]
> >   PublicKey = xxxxxx
> >   AllowedIPs = 0.0.0.0/0
> >   AllowedIPs = ::/0
> >   Endpoint = engage.cloudflareclient.com:2408
> >   Reserved = 12,34,56
> >   ```
      > >   If the import dialog does not appear, enable clipboard detection in **Settings** or tap **Paste** below **Connectivity Test** on **Home**.

### [Protocol Types](#contents)

> The following protocol types are supported by the current release and beta versions.
>
> > **Subscribe (subscription), Shadowsocks, ShadowsocksR, Vmess, VLESS, Relay, Socks5, Socks5 Over TLS, HTTP, HTTPS, HTTP2, Trojan, Hysteria, Hysteria2, AnyTLS, TUIC, Juicity, SSH, WireGuard, Snell v1-3, Mieru, OpenConnect, TrustTunnel, Brook, Lua**
>
> To see the types your version supports, go to **Home > + > Type**.
>
> For plain-text examples by protocol, see [Define Servers in a Configuration File](#define-local-nodes).

### [Update Subscriptions](#contents)

> * Swipe right on a subscription and tap **Update**.
>
> * Tap the subscription update button 🔄 on Home.
>
> * Settings > Subscription > Update On Open. The subscription updates automatically when you quit the app from the background and reopen it.
>
> * Settings > Subscription > Auto Background Update. In system **Settings > General > Background App Refresh**, enable it for Shadowrocket. The update interval can be set to 1–24 hours.
>
> * Shadowrocket provides an **Update Subscriptions** shortcut for automation.
>
> * Touch and hold the app icon on the Home Screen, then choose the subscription update action.
>
> * For other update options, see [Auto Update](#auto-update).
>
> If adding or updating a subscription fails, see [Subscription Problems](#subscription-problems).

### [Sort Nodes](#contents)

> * Settings > Subscription > Sort by `Ping`
>
> After a connectivity test, Shadowrocket sorts the subscription servers from lowest to highest latency.

### [Share and Organize Nodes](#contents)

> **Share servers**
>
> > * Touch and hold a server and choose **Copy** to share its link with another device.
> >
> > * Swipe left on a server and choose **QR Code**. Scan the code on the other device or tap **Share** at the top right to send it.
      > >
      > >   _Server QR codes vary by app. If a server imported into another app fails to connect, compare its settings with the original because the import may have dropped some fields._
> >
> > * Tap the server's `ⓘ` button and scroll to the bottom of the edit screen for additional sharing options.
> >
> > * Expand the server list, tap `•••` below **Connectivity Test**, select the servers you want to share, and tap **Copy** at the top left to copy all selected links.
>
> **Organize servers**
>
> > * **Reorder.** Tap `•••` or touch and hold **+** on **Home** to enter edit mode. Drag the `≡` handle next to a server or subscription to move it. Local servers appear at the top by default.
> >
> > * **Group servers.** Manually added servers appear under **Local Servers** by default. To create a named group, tap `•••`, select local or subscription servers, and tap **Collapse** at the top left.
> >
> > * **Delete servers.** Tap `•••` and choose **Delete**. You can remove all servers or only servers that timed out in the connectivity test.
> >
> > * **Swipe actions.** Swipe right on a subscription to test or update all its servers. Swipe right on a server to test it individually or duplicate its settings in the current list.

### [Filter Subscription Nodes](#contents)

> Shadowrocket supports filtering subscription nodes with scripts or regular expressions for more flexible node filtering and management.
>
> * On **Home**, tap the subscription's `ⓘ` button and open **Filter**.
>
> **Filter by name**
>
> > * Keep names containing both A and B.
      > >   ```ruby
> >   /(?=.*(A))^(?=.*(B))^.*$/
> >   ```
> > * Keep names containing A or B.
      > >   ```ruby
> >   A|B
> >   ```
> > * Exclude names containing A or B.
      > >   ```ruby
> >   /^((?!(A|B)).)*$/
> >   ```
> > * Keep names containing A and exclude names containing B.
      > >   ```ruby
> >   /(?=.*(A))^((?!(B)).)*$/
> >   ```
> >
> > _Regular expressions for groups and proxy groups follow the same syntax as **Filter**, with the enclosing `/` characters omitted._
>
> **Edit servers in bulk**
>
> > Subscription filters can run scripts that modify server settings and names in bulk.
> >
> > * Replace keyword a with keyword b across the nodes.
      > >   ```ruby
> >   $server.title=$server.title.replace(/keyword a/g,'keyword b')
> >   ```
> > * Prefix server names with `abc`.
      > >   ```ruby
> >   $server.title='abc'+$server.title
> >   ```
> > * Append `abc` to server names.
      > >   ```ruby
> >   $server.title=$server.title+'abc'
> >   ```
> > * Enable fragmentation for all nodes.
      > >   ```ruby
> >   $server.reserved="1,40-60,30-50"
> >   ```
> > * Enable multiplexing for all servers in the subscription.
      > >   ```ruby
> >   $server.mux=1
> >   ```
> > * Set Proxy Pass or a proxy chain for all nodes in the subscription. Use whichever of the following methods takes effect.
      > >
      > >   ```ruby
> >   $server.chain="Subscription Name/Node Name"
> >   ```
      > >   ```ruby
> >   $server['dialer-proxy']="UUID Value"
> >   ```
      > >   _Copy the relay server or subscription UUID from its JSON representation. You can also use the UUID in place of `Subscription Name/Node Name` in the first form._
> >
> > * If a hostname contains a region identifier that the server name lacks, use a script to add a region label or flag.
      > >   ```ruby
> >   if (/node address keyword/i.test($server.host)) {
> >     $server.title = 'keyword or flag to add'+ $server.title
> >     return true;
> >   }
> >   ```
>
> **More commands**
>
> > See the [subscription filter script examples](https://github.com/LOWERTOP/Shadowrocket-First#%E7%AD%9B%E9%80%89%E8%AE%A2%E9%98%85%E8%84%9A%E6%9C%AC) for more advanced scripts.

### [Proxy Pass and Proxy Chain](#contents)

> A proxy chain reaches the selected exit server through one or more intermediate proxies. Only certain protocols support use as an exit in a chain.
>
> * To connect through server B before exiting through server A, tap A's `ⓘ` button and choose B under **Proxy Through**. The resulting path is `Client > B > A > Web server`.
> * A group or proxy group can serve as the intermediate proxy.
> * To set up chains for multiple subscription servers, see the bulk-edit examples in [Filter Subscription Servers](#filter-subscription-nodes).
> * To remove a chain, open the server's `ⓘ` screen, choose **Proxy Through**, tap **Cancel** at the top right, and save.

### [Global Routing](#contents)

> * **Config.** Routes traffic according to the active configuration. Rules determine which traffic uses a proxy.
> * **Proxy.** Routes all traffic through the selected proxy server.
> * **Direct.** Connects directly for all traffic.
> * **Scene.** Selects a routing mode, configuration, and server based on the active Wi-Fi or cellular network.

### [Connectivity Test](#contents)

> Tap **Connectivity Test** on Home. The node list displays latency in milliseconds (ms), which measures packet transit time. The **Test Method** determines how latency is calculated. To change the method for this test only, touch and hold **Connectivity Test** on Home.
>
> Settings > Test Method
>
> * **TCP** measures the round-trip time to establish a `TCP` connection.
> * **ICMP** measures the round-trip time from sending an `ICMP` Echo Request to receiving the `ICMP` Echo Reply.
> * **CONNECT** sends an `HTTP HEAD` request to the test URL and measures the time between sending the request and receiving its response headers.
>
> Prefer `CONNECT` because it reflects node connectivity more accurately. Latency has no direct relationship to download or upload speed. Use a separate speed test, such as <https://www.speedtest.net>.

### [Change Test URL](#contents)

> **For servers on Home and in groups**
>
> > * Settings > Test Method > URL Test Settings
> > * On **Home**, tap the circular icon next to **Connectivity Test** and open **URL Test Settings**.
>
> **For servers in configuration-defined proxy groups**
>
> > * Tap the configuration's `ⓘ` button, open **Proxy Group**, then add or edit an automatic test group and fill in the **URL** field at the bottom.

### [Scenes](#contents)

> A scene automatically switches to a preset routing mode and selects the corresponding configuration file and node according to the network type (Wi-Fi or cellular data).
> > * Go to **Home > Global Routing**, open the **Scene** settings, and tap **Add Scene**.
> > * Choose the routing mode (**Config**, **Direct**, or **Proxy**), the target type (**Server** or **Group**), the configuration file, and a remark for the selected network.
> > * The network types are Wi-Fi, Cellular, and Default. If you select Wi-Fi, enter the Wi-Fi network name in SSID.
> > * To apply your scenes, select **Scene** under **Home > Global Routing**.
>
> Cellular scenes can match a specific network interface.
> > * Leave the interface blank to match `pdp_ip0`.
> > * If the device has several cellular networks enabled, go to Settings > Diagnostics > Network in Shadowrocket to see their interfaces.
> > * Enter interfaces such as `pdp_ip1`, `pdp_ip2`, or `pdp_ip3`.
>
> The first scene may trigger a permission prompt. See [Permissions](#permissions). Without location access, the check mark in the scene list may stay on the previous scene after a network change. The routing change still takes effect.
>
> The **Include All Networks** options under **Settings > Tunnel** and **Settings > On Demand** can affect scene switching.

### [Easy Mode](#contents)

> Easy Mode is a simple way to test nodes automatically and select a low-latency one. Easy Mode may stop receiving maintenance. **[Proxy Groups](#proxy-groups)** cover the same functionality, so the guide recommends [Proxy Groups](#proxy-groups) instead.
>
> * Home > Global Routing > Group > Easy Mode
>
> > **Which servers are eligible?**
> > > When Easy Mode is enabled, the Group option appears below it. If you add no group, all nodes on Home are eligible. If you add a group, only its nodes are eligible.
> >
> > **How often are servers tested, and when does the app switch?**
> > > **Settings > Test Method > URL Test Settings** sets the test interval. The default is 600s, so nodes are tested every 10 minutes. Shadowrocket compares the lowest latency from two consecutive tests and uses the tolerance to decide whether to switch nodes. A higher tolerance reduces switching. The default is 0ms, so the app switches whenever the lowest latency in the latest test is lower than the lowest latency in the previous test.
> >
> > **Which rules use the selected server?**
> > > Shadowrocket has a built-in `proxy` policy. In Easy Mode, the automatically selected node is used for all rules that point to `proxy`.
> >
> > **Both Easy Mode and a url-test proxy group switch automatically to a low-latency node. How do they differ?**
> > > After creating a proxy group, you need to change the policy in your rules. Easy Mode is already linked to `proxy`, which saves that step.<br>
> > > Choosing **Proxy** under **Global Routing** disables all **proxy groups**. Easy Mode can still switch nodes automatically.
> >
> > **What does the test switch do when adding a group?**
> > > Enable testing to let the group switch servers automatically. Leave it off to select servers manually.

### [Enable Fallback](#contents)

> Go to **Home > Global Routing > Enable Fallback**.
>
> Fallback switches to another available server after repeated connection failures.
> * Fallback starts only after 3 failed connections.
> * Any reachable server is eligible, regardless of latency.
> * Shadowrocket chooses a replacement at random.
> * For the `proxy` policy, all nodes on Home are eligible. If Easy Mode is enabled and a group is selected, only nodes in that group are eligible.
> * For [groups and proxy groups](#proxy-group-types) of a type other than `select`, only servers in the group are eligible.
> * Check [Proxy Logs](#proxy-logs) to see which server was selected.

------

## [Config](#contents)

### [Configuration Files](#contents)

> [!NOTE]
>
> Shadowrocket configuration files make it easy to set up and adjust the app's core features. They are usually saved as `*.conf` files. You can sync or share configuration files to apply the same settings on other devices without configuring each one by hand. A configuration can include [general parameters](#general-parameters), [rules](#add-rules), [Hosts](#hosts), [URL Rewrite](#url-rewrite), [HTTPS Decryption](#https-decryption), and [scripts](#scripts). [Modules](#modules) use the same syntax as configuration files.<br>
> Shadowrocket also supports [defining local nodes](#define-local-nodes) in a configuration file. This is for compatibility with some other configuration file formats. Use Shadowrocket's [Add Nodes](#add-nodes) method first.<br>

> Shadowrocket includes `default.conf` with routing rules for common services in China and elsewhere. App updates can change this file. To recover a modified or deleted copy, go to **Config > Restore Default Config**.
>
> You can add a configuration in two ways.
> > * Download a configuration from a URL
      > >
* Open **Config**, tap **+**, paste the configuration URL, and tap **Download**. Tap the resulting file and choose [Use Config](#use-config) or [Compile Config](#compile-config).
> >   * Shadowrocket accepts **Clash YAML**. A standard Clash subscription that includes servers can import the configuration and servers together.
> >
> > * **Import from local storage or a cloud drive.**
      > >
* Go to **Config > Import from Cloud** and select the file in the document picker.
>
> Tap a configuration file to open its action menu. Available actions depend on the app version.
> > * [Use Config](#use-config)
> > * [Edit Config](#edit-config)
> > * [Edit Plain Text](#edit-plain-text)
> > * [Compile Config](#compile-config)
> > * [Preview Config](#preview-config)
> > * [Update Config](#update-config)
> > * [Extend Config](#extend-config)
> > * [Rename](#rename)
> > * [Export Config](#export-config)
>
> Tap the configuration file's `ⓘ` icon or choose **[Edit Config](#edit-config)** to open the editor. The available options may differ by app version.
> > * [General](#general-parameters)
> > * [Rule](#add-rules)
> > * [Hosts](#hosts)
> > * [URL Rewrite](#url-rewrite)
> > * [Header Rewrite](#header-rewrite)
> > * [Body Rewrite](#body-rewrite)
> > * [Map Local](#map-local)
> > * [HTTPS Decryption](#https-decryption)
> > * [Scripts](#scripts)
> > * [Proxy Groups](#proxy-groups)
> > * [Rule Set URL](#rule-set-url)
> > * [Script URL](#script-url)
> > * [Duplicate](#duplicate-config)
> > * [Replace Policies](#replace-policies)
> > * [Test Rules](#test-rules)

### [Use Config](#contents)

> **Use Config** compiles and activates the file. It also refreshes remote resources such as [rule sets](#rule-set-url) and [scripts](#script-url).

### [Edit Config](#contents)

> Use the UI to change the configuration settings. Some [settings or commands](#general-parameters) have no UI control. Use [Edit Plain Text](#edit-plain-text) if you need to change them.

### [Edit Plain Text](#contents)

> Use plain text to change the configuration settings. Some [settings or commands](#general-parameters) are available only in plain text and have no UI control.
>
> For examples of the configuration syntax, see the following files.
> > * [Ready-to-use configuration](https://raw.githubusercontent.com/LOWERTOP/Shadowrocket/main/lazy.conf)<br>
> > * [Ready-to-use configuration with policy groups](https://raw.githubusercontent.com/LOWERTOP/Shadowrocket/main/lazy_group.conf)

### [Compile Config](#contents)

> **Compile Config** rebuilds the internal representation of the file for the installed app version and refreshes the [rule sets](#rule-set-url), [scripts](#script-url), and other remote resources it references. This action is available in supported versions of Shadowrocket.

### [Preview Config](#contents)

> **Preview Config** shows the file as plain text. This action applies to configurations added from a remote URL.

### [Update Config](#contents)

> **Update Config** replaces the local configuration file with the version at its remote address. The option appears only for configurations added from a remote source. Use it for remotely maintained configurations or to restore a remote configuration. It updates the settings as well as the [rule sets](#rule-set-url), [scripts](#script-url), and other remote resources used by the configuration. To update only remote resources, choose [Use Config](#use-config) / [Compile Config](#compile-config). Shadowrocket also offers automatic updates. See [Auto Update](#auto-update) for details.

> [!CAUTION]
>
> **Updating a remote configuration overwrites local edits.**

### [Rename](#contents)

> **Rename** changes the filename.

### [Export Config](#contents)

> **Export Config** shares the current configuration as a file.

### [Extend Config](#contents)

> * Extend configuration a to create configuration b. By default, b includes a, so b inherits the contents of a.
>
> * Configuration b takes precedence over configuration a. Inclusion lets you use multiple configurations together.
>
> * To change or remove the inclusion, tap the file's `ⓘ` button and go to **General > Include**.

### [General Parameters](#contents)

> General parameters are Shadowrocket's main settings. They are in the `[General]` section of the [configuration file](#configuration-files) in [Edit Plain Text](#edit-plain-text). This section includes settings with UI controls and [hidden parameters](#hidden-parameters) with no UI controls.
>
> > * **Edit in the UI.** Tap the configuration file's `ⓘ` icon > General
> > * **Plain-text editor.** Tap the file, choose **Edit as Plain Text**, and locate `[General]`.
> >
> > Enter one `key = value` setting per line.
> >
> > ```ruby
> > [General]
> > key = value
> > ```
>
> **Bypass System `bypass-system`**
>
> > Disabling this option may delay system services such as push notifications.
>
> **Skip Proxy `skip-proxy`**
>
> > Skip the proxy interface and use the TUN interface. This option forces Shadowrocket's **TUN interface** to handle connections to the listed domains or IP addresses instead of the Shadowrocket proxy interface. This improves compatibility with the proxy environment for some apps. In [TUN Mode](#proxy-type), TUN already handles all connections and you can ignore this list. The option hands listed connections to TUN and does not necessarily route them directly.
>
> **TUN Excluded Routes `tun-excluded-routes`**
>
> > The Shadowrocket **TUN interface** only handles **TCP**. Use this option to exclude specific IP ranges so other protocols can pass.
>
> **DNS Override `dns-server`**
>
> > Use plain DNS or encrypted DNS (such as `doh`, `doq`, or `dot`) to override the default system DNS. DNS Override resolves only domains routed directly. The proxy server resolves domains routed through a proxy. DNS Override accepts multiple addresses. Shadowrocket queries them in parallel and uses the first answer. Some `dns over https` services support `http3`. Shadowrocket tries it and switches to `http3` if supported. Append `#no-h3` to the **doh link** to disable this behavior. To force a `doh` query over `h3`, replace `https` with `h3`, for example `h3://dns.alidns.com/dns-query`. See [Change DNS](#change-dns) and [DNS-over-PROXY](#dns-over-proxy) for more examples.
>
> **Fallback DNS `fallback-dns-server`**
>
> > If the override DNS query fails or takes over 2 seconds, Shadowrocket automatically tries fallback DNS. Separate multiple DNS addresses with commas. `system` uses system DNS. Clearing fallback DNS has the same effect as setting it to `system`.
>
> **Enable IPv6 `ipv6`**
>
> > `false` disables IPv6 support and `true` enables it. Even with this option disabled, if the local network supports IPv6 and the node's domain resolves over IPv6, Shadowrocket uses the node's IPv6 address to connect. To prevent this, disable IPv6 resolution for the node domain or set a specific IP address for the domain in the configuration file's `[Host]` section.
>
> **Prefer IPv6 `prefer-ipv6`**
>
> > Prefer querying IPv6 DNS servers for `AAAA` records and prefer using `AAAA` records. `false` disables this preference.
>
> **Private IP Answer `private-ip-answer`**
>
> > If this option is disabled and DNS returns a private IP address, Shadowrocket assumes the domain has been hijacked and forces it through the proxy.
>
> **TUN Included Routes `tun-included-routes`**
>
> > The Shadowrocket interface advertises itself as the default route. Some traffic may bypass the Shadowrocket interface because its Wi-Fi route is more specific. Use this option to add a more specific route.
>
> **Always Real IP `always-real-ip`**
>
> > This option makes Shadowrocket return a real IP address instead of a fake IP address when `TUN` handles DNS queries.
>
> **DNS Hijack `hijack-dns`**
>
> > Some devices or apps always use hard-coded DNS servers. For example, Netflix sends requests through Google DNS (`8.8.8.8` or `8.8.4.4`). Use this option to intercept those queries.
>
> **Include `include`**
>
> > Includes another configuration file. Settings in the current file take precedence over settings in the included file.

### [Hidden Parameters](#contents)

> [!CAUTION]
>
> **Hidden parameters are [general parameters](#general-parameters) that you can set only as plain text in `[General]` using [Edit Plain Text](#edit-plain-text). They have no UI controls. Use them with care.**
>
> Like other [general settings](#general-parameters), these use `key = value` syntax.

> **`dns-direct-system`**
>
> > Set `true` to use system DNS for domains matched by direct-routing rules. Set `false` to disable it.
>
> **`icmp-auto-reply`**
>
> > Set `true` to reply automatically to ICMP ping packets. Set `false` to disable it.
>
> **`always-reject-url-rewrite`**
>
> > By default, URL rewrite rules using `REJECT` apply only in **Config** mode. Set `true` to apply them in all global routing modes or `false` to keep the default behavior.
>
> **`dns-direct-fallback-proxy`**
>
> > Set `true` to resolve a direct domain via the proxy when its local DNS lookup fails. Set `false` to disable it.
>
> **`udp-policy-not-supported-behaviour`**
>
> > Select a fallback when UDP traffic matches a rule whose node policy lacks UDP relay. The choices are `DIRECT` and `REJECT`. `DIRECT` forwards the UDP traffic directly. `REJECT` refuses to forward the UDP traffic.
>
> **`stun-response-ip`**
>
> > This option has two commands: `stun-response-ip` and `stun-response-ipv6`. You can use them to return a fake IP address, for example `stun-response-ip=1.1.1.1` or `stun-response-ipv6=::1`. This helps keep the real IP address from leaking and improves WebRTC privacy and security. These commands override the app's [Disable STUN](#disable-stun) setting.
>
> **`compatibility-mode`**
>
> > Controls how Shadowrocket sets up its proxy and TUN interfaces.
> >
> > `compatibility-mode = 0` > Automatic/Disabled<br>
> > `compatibility-mode = 1` > Proxy with Loopback Address<br>
> > `compatibility-mode = 2` > Proxy Only<br>
> > `compatibility-mode = 3` > TUN Only<br>
> > `compatibility-mode = 4` > Proxy without Loopback Address<br>
> > `compatibility-mode = 5` > No Default Route
> >
> > This setting takes precedence over related app options. A value of `3` enables [Tun Mode](#proxy-type), the same as [Settings](#settings) > Proxy > [Proxy Type](#proxy-type) > None. A value of `5` enables [Compatibility Mode](#compatibility-mode), the same as [Settings](#settings) > Proxy > [Compatibility Mode](#compatibility-mode).
>
> **`always-ip-address`**
>
> > Force local DNS resolution for all domains. `true` enables the option and `false` disables it.
>
> **`proxy-dns-server`**
>
> > This parameter uses a specific DNS server to resolve the domains of all nodes. If it is unset, node domains use [dns-server](#change-dns) by default. [DNS-over-PROXY](#dns-over-proxy) uses system DNS in this case.
>
> **`close-if-proxy-chain-missing`**
>
> > Close the connection if the proxy chain is missing. When set to `true`, use `Reject` for the proxy connection if an intermediate node in the [proxy chain](#proxy-pass-and-proxy-chain) is missing. When set to `false` or omitted, skip the missing intermediate node in the [proxy chain](#proxy-pass-and-proxy-chain) and connect to the exit node directly.
>
> **`ipv6-only-if-no-ipv4-dns`**
>
> > When set to `true`, Shadowrocket treats a network as `IPv6 Only` if the device receives IPv6 DNS and receives no IPv4 DNS. `false` disables this option.
>
> **`block-quic`**
>
> > QUIC blocking policy. Use `all-proxy`, `all`, or `always-allow` to control QUIC at the transport layer. `all-proxy` blocks QUIC on **proxied connections** and leaves direct (DIRECT) connections alone. `all` blocks QUIC on all connections, whether direct or proxied, by blocking all UDP/443 traffic on the system. `always-allow` always permits QUIC and is equivalent to **disabling QUIC blocking**.
>
> **`use-local-host-item-for-proxy`**
>
> > Apply local HOST mappings to proxied connections. DNS resolution for proxied traffic is performed at the remote server by default. When set to `true`, Shadowrocket uses the local DNS mapping instead of the original hostname when opening the proxy connection. `false` disables this option.
>
> **`allow-dns-svcb`**
>
> > Allow DNS SVCB queries. The system may use a DNS query for SVCB records instead of standard A records, which can prevent a virtual IP address from being returned. By default, SVCB record queries are blocked to force an A record query. `true` enables the option and `false` disables it.
>
> _Shadowrocket may support other hidden parameters that are missing from this list. Contact [buginapp@gmail.com](mailto:buginapp@gmail.com) if needed._

### [Add Rules](#contents)

> A rule assigns matching network traffic to a [policy](#rule-policies). Shadowrocket identifies remote rule sets from their contents, regardless of the filename extension.
>
> * Tap the configuration's `ⓘ` button, go to **Rules**, and tap **+** at the top right. Choose a [rule type](#rule-types) and [policy](#rule-policies), then enter the match value.
>
> * You can also create a rule from recent traffic. Enable logging under **Data > Proxy**, generate traffic, and reopen the log. Tap an entry, tap `•••` at the top right, and select a rule type.
>
> * See [Rule Priority](#rule-priority) before deciding where to place a rule.
>
> **Manage rules**
> > * Go to **Config**, tap the file, and choose **Edit Config > Rules > ···** in the upper right of the rules area.
      > >
      > >   Select multiple rules to delete them together.

### [Rule Priority](#contents)

> Shadowrocket checks rules from top to bottom and stops at the first match. Place more specific or higher-priority rules ahead of broader ones.
>
>   * Module rules take precedence over configuration-file rules.
>   * Rules listed earlier take precedence over rules listed later.
>   * Domain rules take precedence over IP rules.
>
> > Automatic compilation also follows the order **explicit rules first, inferred rules second, fallback last**. Explicit rules that can match directly and precisely, such as `DOMAIN`, `DOMAIN-SUFFIX`, and `URL-REGEX`, have the highest priority. Rules inferred from location or a database lookup, such as `GeoIP`, come after explicit rules. The `FINAL` fallback rule always goes at the end of the rule set.

### [Rule Types](#contents)

> **DOMAIN-SUFFIX** matches a domain suffix.
>
> > `DOMAIN-SUFFIX,example.com,DIRECT` matches `a.example.com` and `a.b.example.com`.
>
> **DOMAIN-KEYWORD** matches a substring in a domain name.
>
> > `DOMAIN-KEYWORD,exa,DIRECT` matches `a.example.com` and `a.b.example.com`.
>
> **DOMAIN-WILDCARD** matches a domain using the wildcards `*` and `?`.
>
> > `DOMAIN-WILDCARD,a*c.example*.com,DIRECT` matches `abc.example123.com` and `aqwec.example456.com`.
>
> **DOMAIN** matches a complete domain name. If the same value appears under multiple domain rule types such as `DOMAIN`, `DOMAIN-SUFFIX`, and `DOMAIN-KEYWORD`, only one takes effect.
>
> > `DOMAIN,www.example.com,DIRECT` matches `www.example.com` exactly.
>
> **USER-AGENT** matches the user agent string and supports the `*` wildcard.
>
> > `USER-AGENT,MicroMessenger*,DIRECT` matches `MicroMessenger Client`.
>
> **URL-REGEX** matches a URL against a regular expression.
>
> > `URL-REGEX,^https?://.+/item.+,REJECT` matches `https://www.example.com/item/abc/123`.
>
> **IP-CIDR** matches an IPv4 or IPv6 range.
>
> > `IP-CIDR,192.168.1.0/24,DIRECT` matches the IP range `192.168.1.1–192.168.1.254`. When a domain request encounters an IP rule, Shadowrocket queries the local DNS server to check whether the host IP matches. Add `no-resolve` to the IP rule, as in `IP-CIDR,172.16.0.0/12,DIRECT,no-resolve`, so domain requests skip this rule without a local DNS lookup.
>
> **IP-ASN** matches the ASN number of an IP address.
>
> > `IP-ASN,56040,DIRECT` matches IP addresses on the China Mobile Communications Corporation network with that ASN.
>
> **RULE-SET** matches rules from a rule set whose entries declare their rule types.
>
> **DOMAIN-SET** matches entries from a domain list whose entries omit rule types.
>
> **SCRIPT** names a script that evaluates the rule.
>
> **DST-PORT** matches the destination port.
>
> > `DST-PORT,443,DIRECT` matches connections to port 443.
>
> **GEOIP** matches against the IP database.
>
> > `GEOIP,CN,DIRECT` matches IP addresses classified under the country code `CN`.
>
> **FINAL** defines the fallback policy.
>
> > `FINAL,PROXY` applies the `FINAL` rule's policy only when no other rule matches.
>
> **AND** matches when every nested condition matches.
>
> > `AND,((DOMAIN,www.example.com),(DST-PORT,123)),DIRECT` matches `www.example.com:123`.
>
> **NOT** inverts the nested condition.
>
> > `NOT,((DST-PORT,123)),DIRECT` matches requests to ports other than `123`.
>
> **OR** matches when any nested condition matches.
>
> > `OR,((DST-PORT,123),(DST-PORT,456)),DIRECT` matches requests to port `123` or `456`.
>
> **PROTOCOL** matches a transport protocol.
>
> > Use `PROTOCOL` as a subrule within a logical rule, for example `AND,((PROTOCOL,UDP),(DST-PORT,443)),REJECT-NO-DROP`.

### [Rule Policies](#contents)

> **PROXY** forwards traffic through a proxy server.
>
> **DIRECT** connects directly.
>
> **REJECT** returns an empty HTTP 404 response.
>
> **REJECT-DICT** returns HTTP 200 with an empty JSON object.
>
> **REJECT-ARRAY** returns HTTP 200 with an empty JSON array.
>
> **REJECT-200** returns an empty HTTP 200 response.
>
> **REJECT-IMG** rejects with HTTP status 200 and a 1-pixel GIF.
>
> **REJECT-TINYGIF** rejects with HTTP status 200 and a 1-pixel GIF.
>
> **REJECT-DROP** drops IP packets.
>
> **REJECT-NO-DROP** returns ICMP Port Unreachable.
>
> A policy can also name a group, proxy group, subscription, or individual server.
>

### [Rule Policy Parameters](#contents)

>
> **Extended Matching** attempts to match both `SNI` and the `HTTP` Host header. It applies to domain rules such as `DOMAIN`, `DOMAIN-SUFFIX`, and `DOMAIN-KEYWORD`. Shadowrocket supports `extended-matching` and enables `SNI` matching by default.
>
> **Pre Matching** rejects requests quickly with low overhead. For a rule using a REJECT policy, add the pre-matching flag to enable pre-matching. Enabled rules take effect before normal rule evaluation and have the highest priority.
>
> The following example shows how these parameters appear in a configuration file.
> ```ruby
> [Rule]
> DOMAIN,ad.com,REJECT,extended-matching,pre-matching
> ```

### [APP Routing](#contents)

> Set routing rules for a particular App or service so its requests follow the selected proxy policy.
>
> This example routes the YouTube App through a proxy.
>
> * Copy the YouTube rule set URL.
    >   ```ruby
>   https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/YouTube/YouTube.list
>   ```
> * Tap the configuration file's `ⓘ` icon > Rule > Top-right `➕`. Choose `RULE-SET` as the [rule type](#rule-types) and `PROXY` as the [rule policy](#rule-policies). Paste the **rule set link** into the input field and save. You can choose a different rule policy or node if needed.
>
> iOS has no ordinary per-app proxy control. To achieve app-specific routing, use **domain / ip / ua** rules. You can capture your own traffic or subscribe to [blackmatrix7](https://github.com/blackmatrix7)'s [rule sets](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Shadowrocket). If a link points to a domain set, choose `DOMAIN-SET` as the [rule type](#rule-types).

### [Update Rule Sets](#contents)

> * **Manually.** Tap the [configuration file](#configuration-files), then choose [Use Config](#use-config) or [Compile Config](#compile-config).
> * **Automatically.** See [Auto Update](#auto-update).

### [Preview Rule Sets](#contents)

> Tap the configuration file > Edit Config > Rule > Swipe left on the rule set > Preview.

### [Change DNS](#contents)

> **DNS Override**
>
> > Tap the configuration's `ⓘ` button and go to **General > DNS Override**.
> >
> >   DNS Override resolves direct-routing domains. The proxy server resolves proxied domains. DNS Override sends queries concurrently. If you enter multiple DNS services, it uses the first result. Enter `system` for system DNS. You can use plain DNS, encrypted DNS such as DoH, DoQ, and DoT, or [send DNS queries through a proxy](#dns-over-proxy).
> >
> >   **Plain DNS example**<br>
> >   ```ruby
> >   dns-server = 223.5.5.5,119.29.29.29
> >   ```
> >
> >   **Encrypted DNS examples**<br>
> >   * DNS-over-HTTPS (DoH)
> >   ```ruby
> >   dns-server = https://dns.alidns.com/dns-query
> >   ```
> >   * DNS-over-HTTP/3 (DoH3)
> >   ```ruby
> >   dns-server = h3://dns.alidns.com/dns-query
> >   ```
> >   * DNS-over-QUIC (DoQ)
> >   ```ruby
> >   dns-server = quic://223.5.5.5
> >   ```
> >   * DNS-over-TLS (DoT)
> >   ```ruby
> >   dns-server = tls://223.5.5.5
> >   ```
> >   * [DNS-over-PROXY](#dns-over-proxy)
>
> **Fallback DNS**
>
> > If an override DNS query fails or takes over 2 seconds, the app queries fallback DNS. If you specify several DNS services, separate them with commas. Use `system` or leave the field blank to fall back to system DNS.

### [DNS-over-PROXY](#contents)

> Send DNS lookups through a proxy.
>
> **proxy**
>
> > Either of the following forms sends DNS queries through the **default node**.
> >
> > ```ruby
> > dns-server=https://dns.google/dns-query#proxy
> > ```
> > ```ruby
> > dns-server=https://dns.google/dns-query#proxy=proxy
> > ```
>
> **proxy=name**
>
> > To send DNS queries through a **specific node**, enter its name in URL-encoded form. The example uses the encoded name for a Hong Kong node numbered 01.
> > ```ruby
> > dns-server=https://dns.google/dns-query#proxy=%E9%A6%99%E6%B8%AF%2001
> > ```
> > If the named server cannot be selected, Shadowrocket uses the default server.
>
> **ecs=subnet range**
>
> > The ecs parameter configures EDNS Client Subnet (ECS) and tells the DNS server the client's subnet. ECS lets the DNS server choose the best result based on that subnet rather than the client's actual IP address.
> >
> > The following example specifies IPv4 and IPv6 subnets.
> > ```ruby
> > dns-server=https://dns.google/dns-query#ecs=120.76.0.0/14|2620:149:af0::10/56&ecs-override=true
> > ```
>
> **ecs-override=true**
>
> > Forces the ecs parameter to override the client's actual IP address. Even if that address points to a different location, queries use the subnet specified by ecs.
> >
> > The following example combines ECS override with a named proxy.
> > ```ruby
> > dns-server=https://dns.google/dns-query#proxy=name&ecs=1.1.0.0/14|2620:149:af0::10/56&ecs-override=true
> > ```

### [What no-resolve Does](#contents)

> * When a domain request encounters an IP rule, Shadowrocket sends a query to local DNS to check if the host IP matches.
>
> * With `no-resolve`, a request that only has a domain name skips that IP rule without triggering a local DNS lookup.
    >   ```ruby
>   IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
>   ```

### [Proxy Groups](#contents)

> A proxy group, also called a policy group, lets a rule select among servers, built-in policies, or other proxy groups. The [group type](#proxy-group-types) determines whether you select the server manually or let the app select one automatically.
>
> * Tap the configuration's `ⓘ` button and go to **Proxy Group > +**. Enter a name, choose a [group type](#proxy-group-types), and add policies using a regular expression or the `•••` picker next to the policy field. Save the group.
>
> * To use the group for rule-based routing, assign it as the policy in a rule.
    >
* Open the rule, tap its policy field, choose the group, and save.
>   * Groups can contain other proxy groups. Consider the [type](#proxy-group-types) at each level when nesting them.
>
> * Tap **Test** at the top right of a group to run a latency test on its individual servers. This test skips nested groups and other policy entries.
    >
* The group editor has a **Test and Select Fastest Server** option.
>   * When enabled, tapping **Test** also selects the server with the lowest measured latency.
>   * This switch applies to all proxy groups.
>   * It is available as of version **2.2.65 (2604)**.
>
> * To populate a proxy group from subscriptions, enable **Subscribe** and pick the subscriptions under **Servers**.
    >
* All servers from the selected subscriptions appear under **Policy**.
>   * A [regular expression](#filter-subscription-nodes) can filter those servers. The filter only considers the selected subscriptions.
>
> * Two shortcuts open the list of proxy groups.
    >
* Pull down on **Home**.
>   * In version **2.2.65 (2614)** or later, tap the signpost icon above the local servers on **Home**.
>
> * Additional proxy group settings
    >
* `interval` sets the time between tests.
>   * `timeout` sets the time a test is allowed to run.
>   * tolerance sets the threshold. The app switches nodes only if the new winner's score exceeds the old winner's score plus the tolerance.
>   * url specifies the test URL.
>   * `hidden` controls whether the [proxy group is shown](#hide-proxy-groups).

### [Proxy Group Types](#contents)

> * **select** lets you manually select a server or another proxy group. The plain-text selection index starts at `0` for the first policy, `1` for the second, and `2` for the third.
>
> * **url-test** tests servers at the configured interval and selects the lowest-latency server according to the test results.
>
> * **fallback** switches to another reachable server if the selected server becomes unavailable. Candidates are limited to those that passed the last automated test.
>
> * **load-balance** distributes connections among the group's servers and keeps requests for the same domain on the same server. See [Load Balancing](#load-balancing).
>
> * **random** chooses a server at random per connection. Requests for the same domain may use different servers. See [Load Balancing](#load-balancing).
>
> > All proxy group types except **select** use automatic testing. When a connection matches one of these groups, Shadowrocket uses the node chosen by the last test and runs the next test on the group's schedule.
> >
> > If the selected server becomes unavailable between tests, the group can continue choosing it until the next test. See [Enable Fallback](#enable-fallback) to decide whether connection-level fallback is appropriate.
> >
> > You can temporarily select a node in the UI of an automatic proxy group. The group's own settings still determine how it connects. The test results shown in the UI have no effect on background tests, and the group continues to switch nodes based on automatic test results. **Avoid nesting proxy groups in automatic groups other than select**, where the additional nesting can make node selection more complex or lead to unexpected switches.

### [Hide Proxy Groups](#contents)

> Starting with `Shadowrocket Version 2.2.66 (2649)`, use `hidden=1` to hide a proxy group in the UI. A `hidden` value of `1` hides the current group. A value of `0` keeps it visible and is equivalent to leaving the parameter unset. You can set this option only in plain text.
>
> In this example, the Hong Kong group provides a policy while staying hidden in the interface.
> ```ruby
> Hong Kong Nodes = url-test,HK 01,HK 02,HK 03,policy-select-name=HK 01,interval=600,tolerance=100,timeout=5,url=http://www.gstatic.com/generate_204,hidden=1
> ```

### [Load Balancing](#contents)

> The [proxy group types](#proxy-group-types) `load-balance` and `random` spread traffic across available policies or servers. `load-balance` keeps connections for the same domain together. `random` makes a separate choice for each connection.
>
> Set the type when you create or edit the group.
>
> Tap the configuration file's `ⓘ` icon > Proxy Group > Top-right `➕`. Choose `load-balance` or `random` for Type.

### [Rule Set URL](#contents)

> Go to **Config**, tap the configuration file, and choose **Edit Config > Rule Set URL**.
>
> This page lists the remote rule sets used by the configuration and counts successful downloads. A check mark indicates success. A cross indicates failure. Tap a URL to fetch it again and see its status. To refresh all resources and compile the result, choose [Use Config](#use-config) or [Compile Config](#compile-config).

### [Script URL](#contents)

> Go to **Config**, tap the configuration file, and choose **Edit Config > Script URL**.
>
> This page lists the remote scripts and counts successful downloads. A check mark indicates success. A cross indicates failure. Tap a URL to fetch it again and see its status. Use [Use Config](#use-config) or [Compile Config](#compile-config) to refresh all resources and compile the result.

### [Duplicate Config](#contents)

> Go to **Config**, tap the configuration, and choose **Edit Config > Duplicate**.
>
> This creates a backup of the current configuration named `*-copy.conf`.

### [Replace Policies](#contents)

> Go to **Config**, tap the file, and choose **Edit Config > Replace Policy**.
>
> * Enter the existing policy in **Find** or pick it using the adjacent `ⓘ` button.
> * Enter the new policy in **Replace** or use its `ⓘ` button to select one.
> * Tap **Done** to apply the replacements.

### [Test Rules](#contents)

> Go to **Config > Test Rules** to test the active configuration.
>
> To test a specific file, tap it and choose **Edit Config > Test Rules**.
>
> * Check which policy the configuration selects for a test request.

### [Hosts](#contents)

> Shadowrocket supports custom local DNS mappings, using either a **Local Value** or a **DNS Server**. In [Edit Plain Text](#edit-plain-text), these are under `[Host]` in the [configuration file](#configuration-files). By default, DNS resolution for proxied traffic always takes place on the remote server. To change this, use a [hidden parameter](#hidden-parameters) such as `use-local-host-item-for-proxy`.
>
> > * **Edit in the UI.** Tap the configuration file's `ⓘ` icon > Hosts
> > * **Plain-text editor.** Tap the configuration file, choose **Edit as Plain Text**, and locate `[Host]`.
>
> Examples<br>
> > * Map a specific domain to an assigned IP address to bypass DNS resolution and control the domain-to-IP mapping directly.<br>
      > > `example.com = 1.2.3.4`
> > * Assign a DNS resolver to a particular domain.<br>
      > > `example.com = server:1.2.3.4`

### [URL Rewrite](#contents)

> Intercept and change HTTP(S) requests or responses, including their URL or contents. In [Edit Plain Text](#edit-plain-text), this is under `[URL Rewrite]` in the [configuration file](#configuration-files). Rewrite types include `HEADER`, `302`, `307`, and other supported proxy policies. You can also use [hidden parameters](#hidden-parameters) such as `always-reject-url-rewrite`.
>
> > * **Edit in the UI.** Tap the configuration file's `ⓘ` icon > URL Rewrite
> > * **Plain-text editor.** Choose **Edit as Plain Text** and locate `[URL Rewrite]`.

### [Header Rewrite](#contents)

> Rewrite **request or response headers** using `del`, `add`, `replace`, or `replace-regex`. In [Edit Plain Text](#edit-plain-text), this is under `[Header Rewrite]` in the [configuration file](#configuration-files).
>
> > * **Edit in the UI.** Tap the configuration file's `ⓘ` icon > Header Rewrite
> > * **Plain-text editor.** Choose **Edit as Plain Text** and locate `[Header Rewrite]`.
>
> **Targets**
> > `http-request` applies to request headers.<br>
> > `http-response` applies to response headers.
>
> **Actions**
> > `header-del` removes the specified header.<br>
> > `header-add` adds a header and its value.<br>
> > `header-replace` replaces a header's value.<br>
> > `header-replace-regex` replaces parts of a header value using a regular expression.
>
> **Expression**
> > Use a regular expression to match the URL of the target website.
>
> **Common headers**
> > `Content-Type`, `User-Agent`, `Accept-Language`, `Authorization`, `Host`, `Referer`, `Cookie`, `X-Forwarded-For`, and `Location`.

### [Body Rewrite](#contents)

> Rewrite **request or response bodies** using `jq` syntax. In [Edit Plain Text](#edit-plain-text), this is under `[Body Rewrite]` in the [configuration file](#configuration-files).
>
> > * **Edit in the UI.** Tap the configuration file's `ⓘ` icon > Body Rewrite
> > * **Plain-text editor.** Choose **Edit as Plain Text** and locate `[Body Rewrite]`.
>
> **Targets**
> > `http-request` rewrites a request body.<br>
> > `http-response` rewrites a response body.<br>
> > `http-request-jq` processes a request body with `jq`.<br>
> > `http-response-jq` processes a response body with `jq`.
>
> **Expression**
> > Use a regular expression to match the URL of the target website.

### [Map Local](#contents)

> The app supports **Map Local**. In [Edit Plain Text](#edit-plain-text), this is under `[Map Local]` in the [configuration file](#configuration-files).
>
> > * **Edit in the UI.** Tap the configuration file's `ⓘ` icon > Map Local
> > * **Plain-text editor.** Choose **Edit as Plain Text** and locate `[Map Local]`.
>
> **Response types**
> > `text` returns text.<br>
> > `file` returns a local file or a file from a remote URL.<br>
> > `tiny-gif` returns a 1x1-pixel GIF image.<br>
> > `base64` returns a response containing base64-encoded data.
>
> **Expression**
> > Use a regular expression to match the URL of the target website.
>
> **Data**
> > Specify the payload for the chosen response type.
>
> **Additional request headers**
> > Optionally return additional request headers.

### [HTTPS Decryption](#contents)

> Enable HTTPS decryption in the active configuration for modules that contain MITM to work fully. Modules without MITM are exempt.<br>
>
> To enable HTTPS decryption on your device, generate and trust a local CA certificate.
>
> * Tap the configuration's `ⓘ` button and open **HTTPS Decryption > Certificate**. Generate a new CA certificate and choose **Install Certificate**.
> * In iOS **Settings**, tap **Profile Downloaded**, then tap **Install**.
> * In iOS **Settings**, go to **General > About > Certificate Trust Settings** and enable full trust for the Shadowrocket certificate.
>
> > As of version `2.2.81 (3096-3099)`, the app supports decrypting HTTPS traffic through interception over HTTP/2.
> >
> > * Tap the configuration file's `ⓘ` icon > HTTPS Decryption > MitM over HTTP/2
> > * In a plain-text configuration or module, set `h2 = true` in `[MITM]` to enable it.
> >
> > The module's setting takes precedence over the same setting in the configuration file.
>
> **HTTPS decryption applies only to configuration files where it is enabled. If you switch or replace a configuration file, [enable decryption](#https-decryption) in the new file. Use a [certificate module](#certificate-modules) to avoid installing the certificate again.**
>
> **If you sync a configuration through iCloud, use the certificate's `ⓘ` menu to copy the same certificate to each device. Install and trust it on each device.**

### [Scripts](#contents)

> Use JavaScript to extend Shadowrocket. In [Edit Plain Text](#edit-plain-text), scripts are under `[Script]` in the [configuration file](#configuration-files).
>
> > * **Edit in the UI.** Tap the configuration file's `ⓘ` icon > Script
> > * **Plain-text editor.** Choose **Edit as Plain Text** and locate `[Script]`.
>
> **Types**
> > `http-request` modifies HTTP requests.<br>
> > `http-response` modifies HTTP responses.<br>
> > `event` runs a script when a specified event occurs.<br>
> > `rule` evaluates a script as a rule.<br>
> > `dns` uses a script as a DNS resolver.<br>
> > `cron` runs a script on a schedule.
>
> **Engines**
> > `auto` lets Shadowrocket choose the engine.<br>
> > `jsc` suits small scripts that run frequently, such as rules and DNS resolvers.<br>
> > `webview` is suitable for complex scripts that need more memory, such as parsing JSON files several MB in size.
> >
> > For `http-request` or `http-response` scripts, `engine=auto` uses the `WebView` engine instead of `JSC`. To keep the behavior consistent, specify the engine type explicitly.
>
> **Other options**
> > See the descriptions in Shadowrocket for additional parameters.
>
> The following example illustrates the plain-text syntax.
> >
> > ```ruby
> > [Script]
> > script = type=rule,script-path=rule.js
> > ```

### [Modules](#contents)

> Modules are plugins or extensions that add features to Shadowrocket, usually to improve or customize how it works. They use the same syntax as a [configuration file](#configuration-files), and their [rules take precedence](#rule-priority) over rules in the configuration file. Modules typically include only the sections they need, so they can perform a specific function without affecting the rest of the configuration. You can set [general parameters](#general-parameters) and add [rules](#add-rules), [Hosts](#hosts), [URL Rewrite](#url-rewrite), [certificate data](#certificate-modules), hostnames to decrypt, and [scripts](#scripts).
>
> **Download a remote module**
> > * Go to **Config > Modules**, tap **+**, enter the URL, and tap **Download**.
>
> **Create a local module**
> > * Go to **Config > Modules > New Module**, edit the contents, and save.
      > >
      > >   In `[MITM]`, use `%APPEND%` to add hostnames to the existing list. Omitting it replaces the list and may affect other modules.
      > >
      > >   ```ruby
> >   [MITM]
> >   hostname = %APPEND% hostname
> >   ```
>
> **Manage modules**
> > * Go to **Config > Modules** and tap `···` at the top right of the module list.
      > >
      > >   Reorder modules or select several to delete, enable, or disable together.
>
> **Module behavior**
> > * For a module with MITM to work fully, [enable HTTPS decryption](#https-decryption) in the active configuration or use a [certificate module](#certificate-modules). Modules without MITM are exempt.
> > * Because modules may contain different rules, most take effect only when [Global Routing](#global-routing) is set to Config. Modules without rules are exempt.
> > * After iOS 15, the NE memory limit increased from 15 MB to 50 MB. On older versions, insufficient memory may cause [modules to stop working](#modules-stop-working) or the [VPN to disconnect automatically](#vpn-disconnects-automatically).
> > * For troubleshooting, see [Missing Modules](#missing-modules) and [Modules Stop Working](#modules-stop-working).

### [Edit Argument](#contents)

> Config > Modules > Tap a module > Edit Argument > Enter or change values as needed
>
> Shadowrocket's **Edit Argument / Pass Arguments** feature lets you dynamically change parameters in requests or responses. Use it with `URL Rewrite`, `Script`, or `MITM` code in a module to control and customize network requests. Shadowrocket keeps the values you enter or modify when the module updates. If you enable iCloud, custom arguments are saved in a `*.meta` file with the same name as the module in `iCloud - Shadowrocket - Modules`.
>
> The following module exposes certificate settings as editable arguments.
>
> ```ruby
> #!name=Certificate Module
> #!desc=Enable and fill in the values using Edit Argument
> #!arguments=Certificate Module:false, Certificate Contents:Paste valid certificate contents here, Certificate Password:Paste a valid certificate password here
> #!arguments-desc=Certificate Module: Enable and enter the certificate contents to apply\n\nCertificate Contents: Paste from a valid certificate\n\nCertificate Password: Leave this field unchanged if the default password is Shadowrocket
> 
> [MITM]
> enable={{{Certificate Module}}}
> ca-passphrase={{{Certificate Password}}}
> ca-p12={{{Certificate Contents}}}
> ```

### [Certificate Modules](#contents)

> If you switch or replace a [configuration file](#configuration-files) after enabling [HTTPS decryption](#https-decryption), you must install and trust a certificate for the new configuration to continue decrypting traffic. Instead of repeatedly installing a CA certificate, you can reuse the active decryption certificate in a certificate module. Module settings take precedence over the configuration file, so the decryption setting stays in effect when you switch configurations. See [Modules](#modules).
>
> * Create a module to hold the certificate.
    >
    >   In **Config > Modules > New Module**, paste the following contents and save.
    >
    >   ```ruby
>   #!name=Certificate (rename as needed)
>   [MITM]
>   enable=true
>   
>   # Paste the certificate passphrase after ca-passphrase=.
>   ca-passphrase=
>   
>   # Paste the certificate data after ca-p12=.
>   ca-p12=
>   ```
>
> * Tap the existing configuration's `ⓘ` button, open **HTTPS Decryption**, tap the certificate's `ⓘ` button, and choose **Copy**.
>
> * Paste the copied certificate data after `ca-p12=` in the new module and save it.
>
> > You can omit `ca-passphrase` from a certificate module. However, the referenced configuration might already contain a certificate passphrase other than `Shadowrocket`. To prevent errors, use `ca-passphrase` to override the passphrase in that configuration.

### [Identity Certificate Password](#contents)

> If Shadowrocket asks for the **identity certificate** password when installing a CA certificate, try `Shadowrocket`.

### [Define Local Nodes](#contents)

> Shadowrocket supports defining local nodes in a [configuration file](#configuration-files) for compatibility with some other configuration file formats. Use Shadowrocket's [Add Nodes](#add-nodes) method first.
>
> **Shadowsocks**
> >
> > node_name=ss,address,port,password=password,other_parameters(e.g. method=aes-256-cfb,obfs=websocket,plugin=none)
>
> **Vmess type**
> >
> > node_name=vmess,address,port,password=password,other_parameters(e.g. alterId=0,method=auto,obfs=websocket,tfo=1)
>
> **VLESS**
> >
> > node_name=vless,address,port,password=password,tls=true,other_parameters(e.g. obfs=websocket,peer=example.com)
>
> **HTTP/HTTPS/Socks5/Socks5 Over TLS and related types**
> >
> > node_name=http,address,port,user,password
> > node_name=https,address,port,user,password
> > node_name=socks5,address,port,user,password
> > node_name=socks5-tls,address,port,user,password,skip-common-name-verify=true
>
> **Trojan**
> >
> > node_name=trojan,address,port,password=password,other_parameters(e.g. allowInsecure=1,peer=example.com)
>
> **Hysteria**
> >
> > node_name=hysteria,address,port,auth=password,obfsParam=obfuscation,protocol=protocol,udp=1,other_parameters(e.g. peer=example.com,alpn=h2,upmbps=100,downmbps=100)
>
> **Hysteria2**
> >
> > node_name=hysteria2,address,port,auth=password,obfsParam=obfuscation,udp=1,other_parameters(e.g. peer=example.com,alpn=h3)
>
> **TUIC**
> >
> > node_name=tuic,address,port,password=password,udp=1,other_parameters(e.g. user=uuid_value,peer=example.com,alpn=h2)
>
> **Juicity**
> >
> > node_name=juicity,address,port,password=password,udp=1,other_parameters(e.g. user=uuid_value,peer=example.com,alpn=h2)
>
> **WireGuard**
> >
> > node_name=wireguard,address,port,privateKey=private_key,publicKey=public_key,ip=subnet_IP,udp=1,other_parameters(e.g. dns=1.1.1.1,mtu=1350,keepalive=40,reserved=1/2/3)
>
> **Snell v2**
> >
> > node_name=snell,address,port,password=password,udp=1,other_parameters(e.g. obfs=http,obfs-host=example.com,obfs-uri=/abc)

------

## [Data](#contents)

### [Proxy Logs](#contents)

> **Proxy Logs** record details of the requests Shadowrocket handles during network activity.
> * Data > Proxy > Enable Logging
>
> * After generating traffic, return to **Data > Proxy** and open the log file.
>
> * A log entry contains the following fields.
    >
* Request URL
>     * Matched rule policy
>     * Transport protocol
>     * Request timestamp
>
> * A `MITM` entry indicates HTTPS decryption was enabled for that domain.
>
> * Tap a log entry to view its details. Tap `•••` at the top right to select a rule type and create a rule from the entry.
>
> * Under **Data > Proxy**, tap `•••` to delete logs. In an open log file, use the same menu to export it.
    >
    >   With **Data > Auto Delete** enabled, the app automatically deletes log files older than 7 days. Manual deletion keeps the newest log file while Shadowrocket is connected. If it is disconnected, manual deletion removes all logs.

### [DNS Logs](#contents)

> **DNS Logs** record how DNS servers handle domain lookups during network activity.
> * Data > Proxy > DNS > Enable Logging
>
> * After generating traffic, return to **Data > DNS** to view the log files.
>
> * A DNS log entry contains the following fields.
    >
* Queried domain
>     * Lookup result
>     * DNS response time
>     * DNS server that handled the request
>
> * Shadowrocket displays flags based on the geographic classification of the returned IP addresses.
>
> * If **DNS Override** is unavailable or returns no valid response, the app uses **Fallback DNS** to look up the domain.
    >
    >   **A response time of more than 2 seconds in the log means the system is triggering fallback.**

### [Automatic iCloud Sync](#contents)

> Shadowrocket can automatically sync server nodes, configuration files, modules, scripts, and other data to iCloud.
> * Go to **Data > iCloud** and turn on **Auto Sync**.
>
> * Go to **Settings > Account > iCloud** on the device. In the APP list for iCloud, enable Shadowrocket and **iCloud Drive** to avoid an **iCloud Auto Sync Failed** message.
>
> * After syncing, tap **iCloud Files** to see the configurations stored in iCloud.
>
> * **Files app > iCloud Drive > Shadowrocket** shows all data stored in the cloud. The **shadowrocket.v2.model** file contains the server node settings.
>
> * iCloud service disruptions, network problems, and other issues can interfere with iCloud sync. If that happens, try manually deleting the iCloud backup and syncing again.
    >
    >   **If a server reappears after you delete it on Home, go to Data > iCloud, remove the iCloud server backup, and sync the servers again.**
>
> * Added **scenes** and **groups** are outside iCloud automatic sync. To share them between devices, back them up and download them manually.

> [!TIP]
>
> Given the limitations of iCloud sync, use the following approach when using iCloud to sync across multiple devices.
>
> * **Primary device.** Turn on automatic sync.
> * **Other devices.** Leave automatic sync off and sync manually when you need updated data.
>
> This reduces the risk of conflicts or overwritten data when several devices sync at the same time.

### [Node Data Management](#contents)

> **Export Servers** saves all servers from **Home** as one JSON file. Save it locally, in cloud storage, or share it using the system share sheet.
>
> **Import Servers** reads servers from a local or cloud JSON file and adds them to **Home**.
>
> **Delete Local Servers** removes all server data shown on **Home**.

### [Traffic Statistics](#contents)

> The **Statistics** page records traffic handled by Shadowrocket while its VPN is connected.
> > * Go to **Data > Statistics**.
> > * The page shows the following information.
      > >
* Start time
> >     * Connection duration
> >     * Upload and download traffic over Wi-Fi and cellular data
> >     * A bar chart of traffic by routing policy
> > * Statistics accumulate by default. Turn on **Enable Archive** to record connections individually. After disconnecting, open **Archive** to see the saved sessions.
> > * Tap `•••` at the top right to reset the statistics.
>
> A subscription can display its own traffic statistics beneath its name on **Home**.
> > * Return the HTTP response header `subscription-userinfo: upload=xxx; download=xxx; total=xxx; expire=xxx` with the subscription.
> > * Method 2. Add `STATUS=xxx` or `REMARKS=xxx` before the base64 encoding of the plain text at the subscription link. This displays custom text below the subscription name. If these fields are missing or the User-Agent string is hidden, the provider may return no usage statistics and only the time may appear.

------

## [Settings](#contents)

### [Test Method](#contents)

> See [Connectivity Test](#connectivity-test) for the available methods and what each measures.

### [Widgets](#contents)

> Go to **Settings > Widget**.
> >
> > * **Servers.** Add 6 frequently used nodes as needed. Tap `>` at the top right of the **Today widget** to expand the list and switch nodes manually.
> >
> > * **Show Ping Value.** When enabled, touch and hold the center of the **Today widget** to test connectivity for the **servers** and display their latency.
> >
> > * **Sort by Ping.** When enabled, touch and hold the center of the **Today widget** to test connectivity for the **servers** and sort them by latency.
>
> The available widgets depend on the iOS version.
>
> **Today widget**
>
> > * Today View > Edit > Customize > Tap the **Add** button `➕` next to Shadowrocket. This requires an iOS version earlier than iOS 18.
>
> **Home Screen widget**
>
> > * Touch and hold the screen > Top-left `➕` > Shadowrocket. Choose and add a widget. This requires iOS 17 or newer.
>
> After updating Shadowrocket, restart your phone if you cannot find the button to add a widget. If the widget shows **Unable to Load**, try the following.
>
> > * Go to **Settings > General > Language & Region** and add or remove a secondary language.

### [Colors](#contents)

> Go to **Settings > Color**.
>
> Shadowrocket lets you customize the colors in different parts of the app and restore the defaults at any time. You can also share and install existing color schemes. See [these color scheme examples](https://github.com/LOWERTOP/Shadowrocket-First#shadowrocket-%E9%85%8D%E8%89%B2%E6%96%87%E4%BB%B6).
>
> To import a scheme, copy its URL, tap **+** on **Config**, and paste the link.
>
> > * **Appearance.** Follow system appearance or choose light or dark mode.
> > * **Classic Style.** Use the app's classic appearance.
> > * **Colors.** Customize colors by entering a **Hex Color Code**.
> > * **Reset Colors.** Restore the default palette.
> > * **Copy URL.** Copy the current scheme's URL to save or share it.
>
> The following list shows the names of the app's color settings and what they mean. Some settings cannot be customized due to system restrictions.
>
> > ```ruby
> > NavigationBarColor / Navigation bar background
> > NavigationBar2Color / Navigation bar background color 2
> > NavigationBarTextColor / Navigation bar text
> > NavigationBar2TextColor / Navigation bar text color 2
> > TabBarColor / Tab bar background
> > TabBarBorderColor / Tab bar border
> > TabBarSelectedColor / Selected tab
> > TabBarUnselectedColor / Unselected tab
> > TableBackgroundColor / Table background
> > TableCellBackgroundColor / Table cell background
> > TableCellSelectedBackgroundColor / Selected cell background
> > TableSeparatorColor / Table separators
> > TextFieldTextColor / Text field text
> > PlaceholderColor / Placeholder text
> > TextLabelTextColor / Label text
> > DetailLabelTextColor / Detail label text
> > TextLabelDeleteColor / Delete label text
> > HeaderFooterTextColor / Header and footer text
> > SearchFieldBackgroundColor / Search field background
> > IndicatorColor / Indicator
> > ButtonIconColor / Button icon
> > ButtonNormalColor / Normal button
> > ButtonNormal2Color / Normal button color 2
> > ButtonNormal3Color / Normal button color 3
> > ButtonHighlightedColor / Highlighted button
> > ButtonHighlighted2Color / Highlighted button color 2
> > ButtonHighlighted3Color / Highlighted button color 3
> > ButtonDisabledColor / Disabled button
> > ButtonDisabled2Color / Disabled button color 2
> > PingSuccessTextColor / Successful Ping test text color
> > PingTimeoutTextColor / Timed-out Ping test text color
> > DefaultDotColor / Default status dot
> > HUDBackgroundColor / HUD pop-up background color
> > ```

### [On Demand](#contents)

> **Always On**
> > * Keeps the VPN connected and reconnects after an [unexpected disconnect](#vpn-disconnects-automatically) or device restart.
> >
> > * Use this option if scripts, modules, or HTTPS decryption need a persistent connection.
>
> **Connect On Demand**
> > * Changes the VPN state automatically according to on-demand rules. The default rule connects on every network type, with the same effect as **Always On**.
> >
> > * Rules support the following conditions and actions.
      > >
* When an app accesses a listed **domain**, the system sends a request to Shadowrocket. The VPN connects automatically if the request succeeds.
> >     * If the network's `DNS`, usually the DNS server address supplied by the carrier or Wi-Fi router, matches a list entry, the VPN automatically connects or disconnects.
> >     * Enter Wi-Fi network names under `SSIDS`.
> >     * A **network type / domain / DNS** condition can trigger a VPN connection.
> >     * A **network type / DNS** condition can trigger a VPN disconnection. A **domain** condition cannot.
> >     * Rules are evaluated from top to bottom.
> > * After adding rules, enable **Connect On Demand** to apply them.
> >
> > * If both options are enabled, **Always On** takes precedence.
> >
> > * The system manages On Demand connections. Domains can trigger the VPN through system DNS. A domain that was already resolved or is cached may fail to trigger a connection. Shadowrocket only configures the On Demand rules. The system determines whether they take effect.
>
> **Disconnect on Sleep**
> > * Disconnects the VPN when the device goes to sleep.
> >
> > * Shadowrocket disconnects in response to an iOS sleep signal. Turning off the display alone may leave the device awake.
>
> **Show Disconnect Message**
> > * Displays a notification when the VPN disconnects.

### [Tunnel](#contents)

> **Enforce Routes**
>
> > Makes the tunnel's routes take precedence over custom local routes. This is disabled by default.
>
> **Include All Networks**
>
> > Routes traffic through the tunnel, apart from system traffic that iOS needs to keep the device functioning.
> >
> > * **Include Local Networks.** When enabled, the tunnel includes all local network traffic, such as connections for AirPlay, AirDrop, and CarPlay.
> > * **Include APNs.** When enabled, the tunnel includes network traffic for Apple's Apple Push Notification service (APN).
> > * **Include Cellular Services** includes routable cellular-service traffic such as VoLTE, Wi-Fi Calling, IMS, MMS, and Visual Voicemail.

### [Compatibility Mode](#contents)

> Go to **Settings > Proxy > Compatibility Mode**.
>
> When HomeKit connects to a camera, it sends the device's IP address to the camera so the camera can connect back. In some cases, iOS may send the VPN's private address while the VPN is active, preventing RTSP replies from reaching the iOS device. If the device and home hub are on the same local network and live HomeKit video fails in the **Home** app while the proxy is on, try enabling this option. It is one form of the hidden general parameter `compatibility-mode`. Enabling it is equivalent to setting `compatibility-mode=5` in the [configuration file](#general-parameters).

### [Proxy Chain](#contents)

> Go to **Settings > Proxy > Forward Proxy**.
>
> Proxy Chain sends all traffic through the HTTP/SOCKS5 proxy first, then sends requests to a node server according to the configuration rules.

### [Proxy Share](#contents)

> Proxy Share lets other devices use your current proxy settings. Share a proxy server you have configured, such as Shadowsocks or Vmess, over a local network or hotspot so the other devices can access the internet through the same settings.
>
> **On a local network**
> > * On device A, go to **Settings > Proxy > Proxy Share** and enable sharing.
> > * Device B: system Settings > WiFi > `ⓘ` next to the WiFi name > HTTP proxy > Manually enter the IP address and port shown by Shadowrocket's Proxy Share.
>
> **On a personal hotspot**
> > * Device A: Turn on the hotspot.
> > * Connect device B to the hotspot.
> > * Then follow the local network instructions above.<br>
      > > **Connect to the hotspot first to establish a local network, then follow the local network steps.**
> >
> **Requirements and troubleshooting**
> > * If the iOS device hosting the proxy stops sharing in the background, try keeping its screen on or connecting it to power.
> > * If the active configuration decrypts HTTPS, install and trust the same certificate on clients that need decryption. You can turn off **HTTPS Decryption** in **Proxy Share** for clients that do not need it.
> > * When using Proxy Share, turn on **Local Network** for the relevant APP in system settings.
> > * Telegram may ignore the system proxy. You can set a SOCKS5 proxy in Telegram's own settings.

### [Proxy Type](#contents)

> Shadowrocket offers two proxy interface modes.
>
> * Go to **Settings > Proxy > Proxy Type**.
>
> * **HTTP** uses the system proxy. TUN handles connections for apps that do not support it.
>
> * **None** uses TUN Mode. All network requests are handled by the TUN interface. This is equivalent to setting `compatibility-mode=3` in the [configuration file](#general-parameters).

### [UDP Relay](#contents)

> * To enable UDP relay globally, go to **Settings > UDP > Enable Relay**.
>
> * For a subscription, tap its `ⓘ` button on **Home** and turn on **UDP Relay**.
>
> * For an individual server, tap its `ⓘ` button on **Home** and turn on **UDP Relay**.

### [Disable STUN](#contents)

> Go to **Settings > UDP > Disable STUN**.
>
> Disabling STUN (Session Traversal Utilities for NAT) stops WebRTC from using STUN servers to obtain a public IP address. This is intended to prevent WebRTC IP leaks.
>
> The `stun-response-ip` options in [Advanced Parameters](#hidden-parameters) override this toggle.

### [Permissions](#permissions)

> * **Location**
    >
    >   iOS requires location permission to read the Wi-Fi network name (SSID). Shadowrocket uses it for [scenes](#scenes) that match specific Wi-Fi networks.
>
> * **Notifications**
    >
    >   Allow notifications to receive script results, subscription update alerts, and VPN disconnect notices.
>
> * **Clipboard**
    >
    >   With clipboard permission enabled, Shadowrocket checks for a proxy server URL when it opens and prompts you to import the URL if detected. Without this permission, Shadowrocket shows a separate Paste button above Local Servers on Home so you can paste and import the clipboard contents yourself.

### [Hide the VPN Icon](#contents)

> Settings > Exclude Routes 0.0.0.0/31 > On
>
> **Note.** This option relies on a system flaw. Enabling it may cause network problems, so the guide advises leaving it off.

### [GEOIP Database](#contents)

> Go to **Settings > GeoLite2 Database**.
>
> > Shadowrocket includes a default GeoIP database. Use one of the following options if you need a different source.
>
> **MaxMind account**
> * Enter your MaxMind account ID and license key, then tap **Update**. [MaxMind](https://www.maxmind.com)
>
> **Custom database URL**
> * Find an IP database project on GitHub, copy the download link for the mmdb file, and paste it into the Country or ASN URL field as appropriate. Tap **Update**. Tap **Reset** to restore the bundled database.
    >
    >   IP database from [Loyalsoldier](https://github.com/Loyalsoldier/geoip)
    >   ```ruby
>   https://raw.githubusercontent.com/Loyalsoldier/geoip/release/Country.mmdb
>   ```
    >   IP database from [Hackl0us](https://github.com/Hackl0us/GeoIP2-CN)
    >   ```ruby
>   https://github.com/Hackl0us/GeoIP2-CN/raw/release/Country.mmdb
>   ```
    >   IP database from [Masaiki](https://github.com/Masaiki/GeoIP2-CN)
    >   ```ruby
>   https://github.com/Masaiki/GeoIP2-CN/raw/release/Country.mmdb
>   ```
    >   ASN database from [P3TERX](https://github.com/P3TERX/GeoLite.mmdb)
    >   ```ruby
>   https://github.com/P3TERX/GeoLite.mmdb/raw/download/GeoLite2-ASN.mmdb
>   ```

### [Auto Update](#contents)

> The app currently supports automatic updates for configuration files, modules, server subscriptions, and the GeoLite2 database. Enable Background App Refresh for Shadowrocket under **system Settings > General > Background App Refresh**. Background tasks cannot start automatically after you restart the device, force-quit the app, or otherwise end the app process or its background activity.
>
> * **Config.** Automatically [updates the configuration](#update-config) and refreshes its remote [rule sets](#rule-set-url), [scripts](#script-url), and other resources.
    >
    >
* Enable background updates to apply the schedule.
>     * Enable update alerts to receive a notification after an update. iOS notification permission is required.
>     * Set the update interval to 1–7 days.
>     * If the current configuration is a local file with no update address, automatic updates only refresh remote resources such as rule sets and scripts. See [Use Config](#use-config) / [Compile Config](#compile-config), [Rule Set URL](#rule-set-url), and [Script URL](#script-url).
>     * To refresh resources manually, tap the [configuration file](#configuration-files) and choose [Use Config](#use-config) or [Compile Config](#compile-config).
>     * Updating the remote configuration overwrites local edits. See [Update Config](#update-config).
>
> * **Modules.** Refreshes remote modules on a schedule.
    >
    >
* Enable background updates to apply the schedule.
>     * Enable update alerts to receive a notification after an update. iOS notification permission is required.
>     * Set the update interval to 1–7 days.
>
> * **Subscribe.** Refreshes server subscriptions on a schedule. See [Update Subscriptions](#update-subscriptions).
    >
    >
* Enable background updates to apply the schedule.
>     * Enable update alerts to receive a notification after an update. iOS notification permission is required.
>     * Set the update interval to 1–24 hours.
>     * DNS. Use the specified HTTPS DNS to resolve the domain in the subscription link. Tap `ⓘ` on the right to choose a built-in DNS server.
>     * Sort by PING. Sort server nodes from the lowest to highest connectivity test result.
>     * Send HWID. When enabled, Shadowrocket sends the X-HWID header when updating a subscription.
>     * **Show Delete Confirmation** prompts you to remove timed-out servers after a connectivity test.
>
> * **GeoLite2 Database.** Configure background updates, update alerts, and an interval in days. See [GeoIP Database](#geoip-database) for database sources.

> [!TIP]
>
> To refresh remote resources while keeping local customizations, use one of the following approaches.
> * Remove or comment out `update-url = *` in [Edit as Plain Text](#edit-plain-text), then enable automatic updates.
> * Put your changes in an [extended configuration](#extend-config), then enable automatic updates for the remote file.

### [Moderated Policy Mechanism](#contents)

> With Moderated Policy Mechanism enabled, switching policies leaves existing TCP connections open and uses the new policy only for later network requests.<br>
> With it disabled, changing the policy closes existing TCP connections that used that policy. Continuing traffic reconnects using the new selection.
>
> For example, switching policies can interrupt downloads that are already in progress.

------

## [Troubleshooting](#contents)

### [Automatic Node Switching](#contents)

> To select a low-latency server automatically, use either option below.
>
> **Method 1**
> > * Home > Global Routing > Group > [Easy Mode](#easy-mode) > On
>
> **Method 2**
> > * Tap the configuration file's `ⓘ` icon > Proxy Group > Top-right `➕` > [Type](#proxy-group-types) `url-test`.
>
> **Unstable servers**
> > * If servers often fail between tests, see [Enable Fallback](#enable-fallback).

### [Subscription Problems](#contents)

> Common errors when adding or updating a subscription
> * **forbidden** means the subscription was reset or the token is incorrect.
> * **not found** means the subscription path or link information is incorrect.
> * **service unavailable** means the domain information is incorrect or the network operator has blocked the domain.
> * **SSL error** means the app could not establish a secure connection to the server.
>
> To troubleshoot a failed subscription import or update, try the following.
>
> * Set **Global Routing** to **Proxy**, select a different server, and retry the subscription request.
> * Switch to another network and retry.
> * Check that the URL is correct and has not expired.

### [Node Flags](#contents)

> The app first matches flags based on the node's remark. If it finds no match, it resolves the node address to an IP address, looks up the country or region of that IP address in the database, and shows its flag.
>
> > * To change a flag manually, tap the server's `ⓘ` button and then the icon in the **Address** field.
> > * To change flags in bulk, tap the subscription's `ⓘ` button and add a script in **Filter**. See [Filter Subscription Servers](#filter-subscription-nodes).
>
> Put a flag Emoji at the start of the node's remark. When you save it, the app displays the flag and hides the leading Emoji in the remark.

### [Node Exclamation Mark](#contents)

> A server can display a warning icon `⚠` for the following configuration.
>
> * The server uses TLS and is configured with an IP address but has no SNI value.
>
> For this incorrect server configuration, Shadowrocket turns on **Allow Insecure** to let the connection work. **Allow Insecure** skips TLS certificate validation, which can introduce security risks. If you use a self-signed certificate, import it into the system and trust it. Otherwise, renew the certificate on the server before it expires. Certain versions, such as `2.2.23`, may leave this option off by default.

### [WeChat Keeps Loading](#contents)

> If WeChat stays on **Connecting** or **Receiving** while Shadowrocket is active, try the following.
>
> * Route WeChat traffic through the **DIRECT** policy.
>
> * Tap the configuration's `ⓘ` button, go to **General**, and turn off **Enable IPv6**.
>
> Unstable IPv6 support on some networks or incorrect router settings can cause this behavior.

### [Missing Modules](#contents)

> If modules disappear with **Save to iCloud** enabled, check the following.
>
> * System Settings > Apple ID > iCloud. In the APP list for iCloud, verify that sync is enabled for Shadowrocket/iCloud Drive.
>
> * Files app > iCloud Drive > Shadowrocket. Check that the `Modules` and `Script` subfolders are present.
>
> * Files app > iCloud Drive > Shadowrocket > Modules. If the local iCloud cache was cleared, the module files will be marked as not downloaded. Wait for them to download automatically or download them manually.

### [Modules Stop Working](#contents)

> * After switching configurations, [enable HTTPS decryption](#https-decryption) in the new configuration or use a [certificate module](#certificate-modules).
> * A network or memory issue can interrupt compilation while the app loads remote [module](#modules) resources. Choose [Use Config](#use-config) or [Compile Config](#compile-config) to fetch and compile the resources again.

### [VPN Disconnects Automatically](#contents)

> An iOS version earlier than `iOS 15`, complex requests, encryption or decryption, scripts, or a combination of these can raise NE memory use and cause the VPN to disconnect. Use the following setting.
>
> Go to **Settings > On Demand > Always On**.

### [Proxy Detection](#contents)

> If an APP asks you to turn off the proxy while you are using Shadowrocket, choose **Shadowrocket > Settings > Proxy Type > None**.
>
> This uses [TUN Mode](#proxy-type) to take over proxy connections. It usually helps, though an APP may still detect the VPN status directly or use other detection methods.

### [Build Requirements](#contents)

> Shadowrocket versions before **2.2.29** were built using Xcode 13.2.1.
>
> After April 2023, Apple began requiring Xcode 14 or newer for App Store submissions, so versions earlier than iOS12 are unsupported.
>
> After version `2.2.30`, Shadowrocket set iOS12 as the minimum installation requirement and discontinued `2.2.29`. Users of earlier iOS versions can install `2.2.28`.

### [URL-Schemes](#contents)

Replace each placeholder, including its braces, with the corresponding value.

> Shadowrocket supports `X-callback-urls`, which lets other apps trigger certain actions in Shadowrocket.
>
> To close Shadowrocket after an action runs, add the query parameter `autoclose=true`.

> **Start the VPN tunnel**
> ```ruby
> shadowrocket://connect
> ```
> ```ruby
> shadowrocket://open
> ```
>  **Stop the VPN tunnel**
> ```ruby
> shadowrocket://disconnect
> ```
> ```ruby
> shadowrocket://close
> ```
>  **Toggle the VPN**
> ```ruby
> shadowrocket://toggle
> ```
>  **Run a connectivity test**
> ```ruby
> shadowrocket://connectivity-test
> ```
>  **Select a server**
> ```ruby
> shadowrocket://select?s={node-name}
> ```
>  **Add a subscription or server**
> ```ruby
> shadowrocket://add/{url}
> ```
>  **Update subscriptions**
> ```ruby
> shadowrocket://update-subs
> ```
>  **Install or use a configuration**
> ```ruby
> shadowrocket://config/add/{url}
> ```
>  **Install a module**
> ```ruby
> shadowrocket://install?module={url}
> ```
>  **Select Proxy, Config, Direct, or Scene routing**
> ```ruby
> shadowrocket://route/proxy
> ```
> ```ruby
> shadowrocket://route/config
> ```
> ```ruby
> shadowrocket://route/direct
> ```
> ```ruby
> shadowrocket://route/scene
> ```
> **Install or apply a color scheme**
> ```ruby
> shadowrocket://color?{color-settings}
> ```

------
