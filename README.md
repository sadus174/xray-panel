<div align="center">

# Xray Panel

**Веб-панель для Xray-core на Linux-сервере, OpenWrt и роутерах с Entware**

[![Релиз](https://img.shields.io/github/v/release/sadus174/xray-panel?label=%D1%80%D0%B5%D0%BB%D0%B8%D0%B7)](https://github.com/sadus174/xray-panel/releases/latest)
[![Загрузки](https://img.shields.io/github/downloads/sadus174/xray-panel/total?label=%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B8)](https://github.com/sadus174/xray-panel/releases)

[Установка](#установка) · [Первые шаги](#первые-шаги) · [Обновление](#обновление) · [Удаление](#удаление) · [Если что-то не работает](#если-что-то-не-работает) · [Полный мануал](https://github.com/sadus174/xray-panel/releases/latest/download/README.md)

</div>

---

Один бинарник со встроенным веб-интерфейсом: добавляете подписку, выбираете сервер и правила — панель настраивает и запускает Xray сама.

| | |
|---|---|
| **Подписки** | VLESS и VMess, готовые JSON-конфиги Xray, балансиры |
| **Выбор сервера** | вручную, самый быстрый или резерв по списку |
| **Маршрутизация** | профили правил и отдельные политики для устройств |
| **DNS** | встроенный DNS-over-HTTPS |
| **Шлюз для сети** | прозрачный перехват трафика устройств в LAN (IPv4) |
| **Интерфейс** | русский и английский, светлая и тёмная тема, удобен с телефона |

## Установка

Выберите свою систему и выполните одну команду. Архитектуру установщик определит сам, токен не нужен.

### Linux-сервер или ПК

Debian, Ubuntu, Fedora, RHEL, Alpine:

```bash
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install.sh -o install.sh && sudo bash install.sh
```

Служба с автозапуском создаётся при наличии systemd. Без него (например, в Alpine, где сначала нужен `bash`) установщик только ставит бинарники и подсказывает команду запуска.

### Keenetic и другие устройства с Entware

Сначала в веб-интерфейсе Keenetic включите **поддержку OPKG** и компонент **«Модули ядра подсистемы Netfilter»**, затем перезагрузите роутер. После этого в консоли Entware под `root`:

```sh
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_entware.sh -o install_entware.sh && sh install_entware.sh
```

### OpenWrt

```sh
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_openwrt.sh -o install_openwrt.sh && sh install_openwrt.sh
```

Нужно около 50 МБ свободного места. Вместе с панелью ставится приложение LuCI: **Services → Xray Panel**.

> [!IMPORTANT]
> На штатном OpenWrt используйте `install_openwrt.sh`, а не `install_entware.sh`.

<details>
<summary><b>Какие устройства поддерживаются</b></summary>

| Архитектура | `uname -m` | Типичные устройства |
|---|---|---|
| `amd64` | `x86_64` | ПК, серверы, мини-ПК |
| `arm64` | `aarch64` | Raspberry Pi 3/4/5 (64-bit), Banana Pi BPI-R4, Keenetic Giga / Ultra |
| `armv7` | `armv7l`, `armhf` | Raspberry Pi 2 / Zero 2 W в 32-bit, часть роутеров |
| `mips` | `mips` | редкие big-endian MIPS-роутеры |
| `mipsle` | `mipsel`, часто просто `mips` | Keenetic Hopper KN-3810 и другие little-endian MIPS |

macOS и Windows не поддерживаются — используйте виртуальную машину с Linux.

Прозрачный шлюз работает только при поддержке TPROXY в ядре. Без неё панель всё равно работает как прокси и DNS-over-HTTPS.

</details>

## Первые шаги

Откройте в браузере `http://<IP-устройства>:8080`.

1. Задайте пароль (или нажмите «Продолжить без пароля»).
2. Добавьте подписку или ссылку на сервер.
3. **Сеть → DNS** — проверьте DNS-сервер и порт.
4. **Правила** — выберите профиль и нажмите «Применить маршрутизацию».
5. **Серверы** — подключитесь.

**Чтобы через VPN ходила вся домашняя сеть:**

6. **Сеть → Шлюз** — включите шлюз и выберите LAN-интерфейсы; в **Сеть → DNS** включите перехват DNS.
7. Нажмите «Применить», проверьте связь и нажмите «Оставить». Если не подтвердить за 60 секунд, вернутся прежние настройки.
8. **Серверы → Выбор и резерв** — включите восстановление подключения, чтобы VPN поднимался после перезагрузки.

> [!WARNING]
> Не открывайте порты панели, прокси и DNS в интернет.

## Обновление

Проще всего — кнопкой в интерфейсе (**Система → Обслуживание**): она обновляет панель. Из консоли обновляются и панель, и Xray:

| Система | Команда |
|---|---|
| Linux | `sudo xray-panel update` |
| Keenetic / Entware | `/opt/bin/xray-panel update` |
| OpenWrt | `/usr/bin/xray-panel update` |

После обновления переподключите VPN в интерфейсе. Повторный запуск установщика обновляет всё целиком, включая службы и LuCI.

## Удаление

Удаляются панель, Xray, настройки и правила; общие системные пакеты остаются.

**Keenetic / Entware:**

```sh
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_entware.sh -o install_entware.sh && sh install_entware.sh uninstall
```

**OpenWrt:**

```sh
curl -fsSL https://github.com/sadus174/xray-panel/releases/latest/download/install_openwrt.sh -o install_openwrt.sh && sh install_openwrt.sh uninstall
```

<details>
<summary><b>Linux: удаление вручную</b></summary>

У `install.sh` нет команды удаления. Сначала выключите в интерфейсе full tunnel и шлюз, затем:

```bash
sudo systemctl disable --now xray-panel
sudo rm -f /etc/systemd/system/xray-panel.service /usr/local/bin/xray-panel /usr/local/bin/xray
sudo rm -f /etc/systemd/networkd.conf.d/50-xray-panel-tproxy.conf
sudo rm -rf /etc/xray-panel /var/lib/xray-panel
sudo systemctl daemon-reload
```

Если `/usr/local/bin/xray` нужен вам для чего-то ещё, не удаляйте его.

</details>

## Если что-то не работает

<details>
<summary><b>Забыт пароль от панели</b></summary>

```bash
sudo xray-panel auth reset
```

На Keenetic / Entware:

```sh
CONFIG_DIR=/opt/etc/xray-panel /opt/bin/xray-panel auth reset
```

На OpenWrt — `xray-panel auth reset` без `sudo`.

</details>

<details>
<summary><b>Не поднимается DNS на порту 5353</b></summary>

Порт часто занят mDNS/Avahi. Укажите `5354` в **Сеть → DNS**.

</details>

<details>
<summary><b>Шлюз не включается, ошибка про TPROXY</b></summary>

Не загружен модуль ядра. На Keenetic установите компонент Netfilter и перезагрузите роутер, на OpenWrt проверьте пакет `kmod-nft-tproxy`.

</details>

<details>
<summary><b><code>ELF: not found</code> на MIPS-роутере</b></summary>

Установлен бинарник не с тем порядком байтов (big-endian вместо little-endian). Запустите установщик заново — он выберет нужный.

</details>

<details>
<summary><b>Где смотреть журнал</b></summary>

В интерфейсе — **Система → Журнал**. Из консоли:

| Система | Команда |
|---|---|
| Linux | `journalctl -u xray-panel` |
| Keenetic / Entware | `tail -n 100 /opt/var/lib/xray-panel/panel.log` |
| OpenWrt | `logread \| grep xray-panel` |

</details>

## О репозитории

Здесь только собранные релизы, исходный код не публикуется. Все файлы — на странице [последнего релиза](https://github.com/sadus174/xray-panel/releases/latest); прямая ссылка на любой из них:

```text
https://github.com/sadus174/xray-panel/releases/latest/download/<файл>
```

Номер последней версии — в [`version.json`](https://github.com/sadus174/xray-panel/releases/latest/download/version.json), подробности настройки — в [полном мануале](https://github.com/sadus174/xray-panel/releases/latest/download/README.md).
