# esp8266-nonos-sdk

乐鑫 ESP8266 Non-OS SDK 的本地子集包：只保留固件构建需要的头文件、预编译库、链接脚本与烧录数据，供 `esp8266` 芯片包通过 `esp.json` 的包 spec 引用。

| 目录 | 内容 |
| --- | --- |
| `include/` | SDK 公共头文件（Wi-Fi、lwIP、BearSSL、JSON 等） |
| `lwip2/` | lwIP2 头文件与选项 |
| `lib/` | 官方预编译库（`libnet80211.a`、`libphy.a`、`libpp.a`、`liblwip2-536-feat.a` 等；不含 `libespcompat.a`） |
| `ld/` | 链接脚本模板与各 Flash 布局脚本（不含修补过的 `eagle.rom.addr.v6.ld`） |
| `bin/` | `esp_init_data_default.bin`、`blank.bin` |

后续接入官方下载时，`esp8266/esp.json` 会把来源换成官方归档 URL + SHA-256，并用 `extract` 只解出这些路径。
