# Xray Panel

Этот репозиторий содержит **только собранные артефакты** релизов. Исходный код сюда не публикуется.

- Актуальный релиз: https://github.com/sadus174/xray-panel/releases/latest
- Скачивание файла: `https://github.com/sadus174/xray-panel/releases/latest/download/<artifact>`
- Полный мануал: https://github.com/sadus174/xray-panel/releases/latest/download/README.md

Токен для установки и обновления не нужен.

## Поддерживаемые архитектуры

Установщики сами определяют архитектуру по `uname -m` (на MIPS ещё и endianness) и скачивают нужные бинарники.

| Архитектура | `uname -m` | Типичные устройства | Бандл `latest` | Панель | Xray |
|---|---|---|---|---|---|
| `amd64` | `x86_64`, `amd64` | ПК, серверы, мини-ПК | `xray-panel-amd64.tar.gz` | `xray-panel-linux-amd64` | `xray-linux-amd64` |
| `arm64` | `aarch64`, `arm64` | Raspberry Pi 3/4/5 (64-bit), Banana Pi BPI-R4, Keenetic Giga / Ultra | `xray-panel-arm64.tar.gz` | `xray-panel-linux-arm64` | `xray-linux-arm64` |
| `armv7` | `armv7l`, `armv7`, `armhf` | Raspberry Pi 2 / Zero 2 W в 32-bit, часть роутеров | `xray-panel-armv7.tar.gz` | `xray-panel-linux-armv7` | `xray-linux-armv7` |
| `mips` | `mips` (big-endian) | редкие big-endian MIPS-роутеры | `xray-panel-mips.tar.gz` | `xray-panel-linux-mips` | `xray-linux-mips` |
| `mipsle` | `mipsel`, `mipsle`, часто просто `mips` | Keenetic Hopper KN-3810 и другие little-endian MIPS | `xray-panel-mipsle.tar.gz` | `xray-panel-linux-mipsle` | `xray-linux-mipsle` |

На Linux MIPS `uname -m` часто возвращает `mips` и для little-endian, и для big-endian. Установщик выбирает `mips` или `mipsle` сам. Если ставите вручную, проверьте endianness:

```sh
uname -m
dd if=/bin/busybox bs=1 skip=5 count=1 2>/dev/null | od -An -tx1
# 01 = mipsle (little-endian), 02 = mips (big-endian)
```

macOS и Windows нативно не поддерживаются.

## Какой установщик запускать

| Платформа | Установщик | Команда |
|---|---|---|
| Debian / Ubuntu / Fedora / RHEL / Alpine | `install.sh` | см. ниже |
| KeeneticOS + Entware, другие устройства с Entware | `install_entware.sh` | см. ниже |
| Native OpenWrt (`apk` / `opkg`) | `install_openwrt.sh` | см. ниже |

Не используйте `install_entware.sh` на native OpenWrt, если `/opt` не является корнем Entware.

### Linux (amd64, arm64, armv7)

```bash
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install.sh -o install.sh
sudo bash install.sh
```

Обновление:

```bash
sudo xray-panel update
```

### Keenetic / Entware (обычно arm64 или mipsle)

В веб-интерфейсе Keenetic включите OPKG/Entware и компонент **«Модули ядра подсистемы Netfilter»**, затем перезагрузите роутер.

```sh
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_entware.sh -o install_entware.sh
sh install_entware.sh
```

Обновление:

```sh
/opt/bin/xray-panel update
```

### OpenWrt (обычно arm64, armv7, mips, mipsle)

```sh
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_openwrt.sh -o install_openwrt.sh
sh install_openwrt.sh
```

Обновление:

```sh
/usr/bin/xray-panel update
```

## Команды по архитектурам

Ниже — ручное скачивание бандла и бинарников. Для обычной установки достаточно установщика из раздела выше: он сам выберет архитектуру.

Базовый URL:

```text
https://github.com/sadus174/xray-panel/releases/latest/download
```

### amd64

```bash
uname -m   # ожидается x86_64 или amd64

curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-panel-amd64.tar.gz
curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-panel-linux-amd64
curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-linux-amd64

# Linux-сервер / ПК
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install.sh -o install.sh
sudo bash install.sh
```

### arm64

```bash
uname -m   # ожидается aarch64 или arm64

curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-panel-arm64.tar.gz
curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-panel-linux-arm64
curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-linux-arm64

# Linux
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install.sh -o install.sh
sudo bash install.sh

# Keenetic / Entware
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_entware.sh -o install_entware.sh
sh install_entware.sh

# OpenWrt
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_openwrt.sh -o install_openwrt.sh
sh install_openwrt.sh
```

### armv7

```bash
uname -m   # ожидается armv7l, armv7 или armhf

curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-panel-armv7.tar.gz
curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-panel-linux-armv7
curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-linux-armv7

# Linux
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install.sh -o install.sh
sudo bash install.sh

# Entware
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_entware.sh -o install_entware.sh
sh install_entware.sh

# OpenWrt
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_openwrt.sh -o install_openwrt.sh
sh install_openwrt.sh
```

### mips (big-endian)

```sh
uname -m   # часто просто mips
dd if=/bin/busybox bs=1 skip=5 count=1 2>/dev/null | od -An -tx1
# для этой архитектуры ожидается 02

curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-panel-mips.tar.gz
curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-panel-linux-mips
curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-linux-mips

# Entware
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_entware.sh -o install_entware.sh
sh install_entware.sh

# OpenWrt
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_openwrt.sh -o install_openwrt.sh
sh install_openwrt.sh
```

### mipsle (little-endian)

```sh
uname -m   # mipsel / mipsle, на Keenetic Hopper часто просто mips
dd if=/bin/busybox bs=1 skip=5 count=1 2>/dev/null | od -An -tx1
# для этой архитектуры ожидается 01

curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-panel-mipsle.tar.gz
curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-panel-linux-mipsle
curl -fsSL -O https://github.com/sadus174/xray-panel/releases/latest/download/xray-linux-mipsle

# Entware (Keenetic Hopper KN-3810 и аналоги)
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_entware.sh -o install_entware.sh
sh install_entware.sh

# OpenWrt
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_openwrt.sh -o install_openwrt.sh
sh install_openwrt.sh
```

Если после старой установки на little-endian MIPS в логе `ELF: not found` или `syntax error: unexpected "("`, был скачан big-endian `mips`. Переустановите актуальным установщиком — он выберет `mipsle`.

## Проверка версии

```bash
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/version.json
```
