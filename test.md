# Диагностика и проверка после запуска / перезагрузки

Набор команд для проверки, что вся цепочка (DHCP → DNS-детекция →
маркировка → policy routing → VPN) реально работает, а не просто
"выглядит настроенной". Полезно прогонять после каждой перезагрузки
или изменения конфигурации.

## 1. Сеть и базовая связность

```bash
ip addr show enp2s0
```
Проверяет, что основной интерфейс поднят и имеет **статический**
адрес — признак статики: `valid_lft forever` (не `dynamic`, не
таймер с обратным отсчётом).

```bash
ip route show
```
Показывает основную таблицу маршрутов (`main`). Должна быть строка
`default via 192.168.0.1 dev enp2s0` — обычный путь через Archer для
всего трафика без метки.

```bash
curl ifconfig.me
```
Показывает внешний IP **самого мини ПК**. Должен быть обычным
(домашним), а не VPN-сервера — если весь хост уходит в VPN, значит
где-то осталось широкое catch-all правило вместо избирательного.

## 2. VPN-туннель

```bash
ip link show awg0
```
Проверяет, что интерфейс туннеля поднят (`UP`, `LOWER_UP`).

```bash
sudo systemctl status awg-quick@awg0.service
```
Статус systemd-сервиса, поднимающего туннель. Ожидаем
`active (exited)` — это нормально для этого типа юнита (сервис
поднимает интерфейс и завершается, сам интерфейс продолжает жить
отдельно от процесса).

```bash
sudo wg show awg0
```
(или `sudo awg show awg0`) — показывает статус самого протокола:
последний handshake, объём переданных данных. Если handshake был
давно (часы/дни назад) — туннель может быть "мёртвым" даже при
поднятом интерфейсе.

## 3. Policy routing (ip rule / routing tables)

```bash
ip rule show
```
Должно быть:
```
0:      from all lookup local
50:     from all fwmark 0x1 lookup 51820
32764:  from all lookup main suppress_prefixlength 0
32765:  not from all fwmark 0xca6c lookup 51820
32766:  from all lookup main
32767:  from all lookup default
```
Строка `50` — наше правило избирательной маршрутизации, должна стоять
**выше** (меньший номер = выше приоритет) правил `327xx` от awg-quick.

```bash
ip route show table 51820
```
Должна быть единственная строка `default dev awg0` — маршрут, которым
пользуется помеченный (`fwmark 0x1`) трафик.

```bash
ip route get <IP> from <IP_клиента> iif enp2s0 mark 0x1
```
Симулирует: "если бы пакет от этого клиента к этому адресу был уже
помечен — куда он пойдёт". Подставьте реальный клиентский IP и любой
IP из `foreign_domains`/`telegram_nets`. Ожидаемый результат —
`dev awg0`. Без `mark 0x1` эта же команда покажет обычный путь через
`enp2s0` — это ожидаемо, не баг (маркировка происходит в iptables, а
не в этой тестовой команде).

## 4. ipset-наборы

```bash
sudo ipset list foreign_domains
```
Динамический набор, наполняемый dnsmasq при резолвинге доменов из
списка (YouTube/Claude/Netflix/веб-Telegram). Пустой сразу после
перезагрузки — это нормально, наполняется по мере того как клиенты
делают DNS-запросы к этим доменам.

```bash
sudo ipset list telegram_nets
```
Статический набор подсетей Telegram (датацентры). Должен содержать
7 записей сразу после перезагрузки (заполняется скриптом
`setup-vpn-routing.sh`, не зависит от DNS-трафика).

```bash
sudo ipset test foreign_domains <IP>
```
Проверяет, есть ли конкретный адрес в наборе — быстрее, чем листать
весь `Members` глазами при большом наборе.

## 5. iptables — все три задействованные таблицы

```bash
sudo iptables -t mangle -L PREROUTING -n -v --line-numbers
```
Проверяет маркировку. Должны быть две строки MARK (по одной на
`foreign_domains` и на `telegram_nets`), с ненулевыми счётчиками
`pkts`/`bytes`, если недавно был трафик к этим доменам.

```bash
sudo iptables -L FORWARD -n -v --line-numbers
```
Проверяет форвардинг между интерфейсами. Три ключевые строки:
`enp2s0→enp2s0` (обычный трафик), `enp2s0→awg0` и `awg0→enp2s0`
(трафик через VPN, в обе стороны — исходящий и ответный).

```bash
sudo iptables -t nat -L POSTROUTING -n -v --line-numbers
```
Проверяет подмену адресов. Две MASQUERADE-строки — для `enp2s0`
(обычный NAT в сторону Archer) и для `awg0` (NAT в сторону VPN-сервера).

```bash
sudo iptables-save | grep -E "MARK|MASQUERADE|awg0"
```
Быстрый общий обзор всех правил, касающихся VPN-маршрутизации, без
захода в каждую цепочку по отдельности.

## 6. dnsmasq (DHCP + DNS)

```bash
docker ps | grep dnsmasq
```
Проверяет, что контейнер жив и давно не перезапускался аварийно
(смотрите колонку `STATUS` — `Up X hours`, а не постоянные рестарты).

```bash
docker logs --tail 50 dnsmasq
```
Живые логи — резолвинг доменов, DHCP-запросы, любые ошибки конфига.

```bash
docker exec dnsmasq cat /etc/dnsmasq.conf | grep ipset
```
Проверяет, что контейнер реально запущен с актуальным конфигом
(сверить со своим `config/dnsmasq.conf` — расхождение означает, что
контейнер не перезапускали после последнего изменения файла).

```bash
nslookup youtube.com 192.168.0.196
```
Прямая проверка, что DNS-сервер отвечает и резолвит домен из списка.
Сразу после — `sudo ipset list foreign_domains`, чтобы убедиться, что
полученный IP реально записался в набор.

```bash
docker ps | grep dnscrypt-proxy
docker logs --tail 20 dnscrypt-proxy
```
Проверяет, что DoH-прокси жив (колонка `STATUS` — `Up X`, не
`Restarting`). Если `dnsmasq` не резолвит вообще ничего (а не только
домены из списка) — скорее всего, дело здесь: `dnscrypt-proxy` не
поднялся или недоступен на `127.0.0.1:5053`.

```bash
dig @127.0.0.1 -p 5053 youtube.com
```
Прямая проверка самого DoH-прокси в обход `dnsmasq` (с хоста, не из
контейнера) — если это не отвечает, проблема в `dnscrypt-proxy`/сети до
`1.1.1.1:443`, а не в `dnsmasq`.

```bash
docker logs dnscrypt-proxy | grep "live servers"
```
Должно быть `live servers: 2` (`cloudflare` + `google`, см. README —
единственный резолвер оказался точкой отказа: кратковременный сбой
связи с ним вешал весь DNS на полный `timeout=5000ms` сразу по всем
доменам). Если `live servers: 1` — второй резолвер не поднялся, стоит
глянуть `docker logs dnscrypt-proxy` целиком на ошибки сертификатов/
загрузки списка резолверов.

## 7. Автозагрузка целиком

```bash
sudo systemctl status vpn-routing.service
```
Главный индикатор того, что весь механизм восстановления (ipset →
iptables → ip rule) отработал при последней загрузке без ошибок.
Ожидаем `active (exited)` и `status=0/SUCCESS` у процесса.

```bash
journalctl -u vpn-routing.service --no-pager | tail -30
```
Если предыдущая команда показала ошибку — здесь будет видно, на какой
именно строке скрипта `setup-vpn-routing.sh` всё сломалось.

```bash
sudo systemctl is-enabled awg-quick@awg0.service vpn-routing.service docker
```
Быстрая проверка, что все три ключевых сервиса включены в автозапуск
(должно быть `enabled` у каждого) — если что-то `disabled`, оно не
поднимется при следующей перезагрузке, даже если сейчас всё работает.

## Быстрый комплексный прогон (всё сразу)

```bash
echo "=== awg0 ===" && ip link show awg0
echo "=== ip rule ===" && ip rule show
echo "=== ipset foreign_domains ===" && sudo ipset list foreign_domains | head -5
echo "=== ipset telegram_nets ===" && sudo ipset list telegram_nets | tail -10
echo "=== FORWARD ===" && sudo iptables -L FORWARD -n -v
echo "=== POSTROUTING ===" && sudo iptables -t nat -L POSTROUTING -n -v
echo "=== mangle ===" && sudo iptables -t mangle -L PREROUTING -n -v
echo "=== vpn-routing.service ===" && sudo systemctl status vpn-routing.service --no-pager
echo "=== dnsmasq container ===" && docker ps | grep dnsmasq
echo "=== внешний IP хоста (должен быть обычным) ===" && curl -s ifconfig.me
```
