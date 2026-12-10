## 5.0 (Последняя версия)
* **Документация**:
  - **GPU** перемещён из **Broken** в **Experimental**
* **Установка**:
  - В **`TARGETS=`** добавлены `dandelion`, `angelica`, `angelicain`, `cattail`,
  - Добавлен скрипт `install.bat` для Windows,
  - Теперь необходимо положить **стоковый** `boot.img` как `boot-stock.img`
* **Ядро**:
  - Исправлен **UAF** в `l2cap_sock_cleanup_listen()` против `l2cap_conn_del()` ([8db5bd1](https://github.com/99-blossom/kernel_xiaomi_blossom_gnulinux/commit/8db5bd1aefe627cc50b95135dec2be0d029e82fd)),
  - Исправлен **UAF** в `packet_release()` через гонку `NETDEV_UP` ([ea503a2](https://github.com/99-blossom/kernel_xiaomi_blossom_gnulinux/commit/ea503a222a3d7da656983d912796844301706e67)),
  - Исправлена уязвимость **GhostLock** ([CVE-2026-43499](https://nvd.nist.gov/vuln/detail/cve-2026-43499)) ([e596b1b](https://github.com/99-blossom/kernel_xiaomi_blossom_linux/commit/e596b1b0c09b425a45bd403088a5e0039b2e05ef)),
  - Исправлен высокий load average (~10),
  - Отключены неиспользуемые `LOGO_LINUX_MONO` и `LOGO_LINUX_VGA16` в `defconfig` (при этом `LOGO_LINUX_CLUT224` всё ещё включён),
  - Изменён cmdline (`loglevel=0` **→** `loglevel=2`),
  - Изменён localversion (`-gnulinux-unified` **→** `-linux-unified`),
  - Добавлена и включена поддержка зарядного устройства **SGM41513**,
  - Добавлен (но не включён) `CONFIG_LOGO_LIBRE_CLUT224`.
* **rootfs**:
  - Обновление до **Alpine 3.24.3**,
  - `curl`, `e2fsprogs` и `e2fsprogs-extra` теперь предустановлены по умолчанию,
  - Добавлен `/etc/alpican-release`, чтобы было проще определить версию, работающую на устройстве,
  - Добавлен скрипт `alpican-check-updates` для проверки последней и установленной версий,
  - Удалён `/agetty.ttyGS0`
  - Теперь `loopback` запускается при загрузке ([#5](https://github.com/99-blossom/alpican/issues/5)).
* **initramfs**:
  - Исправлена работа серийной консоли.
## 4.1
* **initramfs**:
  - Исправлена опечатка в перенаправлении потоков (`2>&0` заменено на `2>&1`) для корректного вывода ошибок в аварийной оболочке по ACM,
  - Динамический парсинг устройства из `androidboot.hwname=`, вместо захардкоженного **Redmi 9C NFC**,
* **install.sh**: 
  - Добавлена возможность отказа от прошивки `logo.bin`,
* **rootfs**: 
  - Исправлено отображение статуса `sshd` поверх `agetty`,
* **Прочее**:
  - Переход с Google Drive на [GitHub Releases](https://github.com/99-blossom/alpican/releases) для размещения релизных файлов,
## 4.0
* **Ядро**:
  - Добавлена поддержка `systemd` (включены `FHANDLE`, `AUTOFS`, `AUDIT`, `CRYPTO_USER_API_HASH`, `CRYPTO_HMAC`),
  - Вырезаны неиспользуемые декомпрессоры initramfs (`LZ4`, `LZO`, `bzip2`, `LZMA`, `XZ`, `zstd`),
  - Отключен `CONFIG_DEBUG_INFO`.
  - Удалён суффикс `-st8` из версии,
  - Удалён параметр `logo.nologo` из cmdline,
  - Удалён параметр `buildvariant=userdebug` из cmdline,
  -  Удалён дублирующийся вызов `info->fbops->fb_imageblit(info, image);` в `bitblit.c`
  - Отладочные функции `dbg_fb_*` заменены на `cfb_fillrect` и `cfb_imageblit`
* **rootfs**: 
  - Исправлен race condition при старте WiFi (`mtk-wifi` и `wmt-pyloader` объединены),
  - Добавлена команда **`vibro`** в `twc`,
* **USB Gadget**: Серийный номер устройства теперь записывается в конфигурацию,
* **initramfs**:
  - Добавлен вывод статуса инициализации консоли ACM при загрузке,
  - Добавлено динамическое определение корневого раздела из параметров `cmdline` (выбирается последний переданный параметр `root=`, при этом игнорируются параметры вида `root=/dev/ram*` с выводом предупреждения) вместо захардкоженного `/dev/mmcblk0p41`,
  - Увеличено время ожидания корневого устройства (`root_timeout`) с 15 до 25 секунд.
* **install.sh**: 
  - Переработан интерфейс взаимодействия с пользователем (улучшение UX),
  - Добавлен флаг `--skip-device-verification`,
  - Теперь перед `oem cdms` выполняется `fastboot reboot bootloader`, без которого `oem cdms` не сработала бы.

## 3.0
* **install.sh**: 
  - Добавлен выбор образа LK (`lk_blossom_R.img` / `oem-cdms-logo-lk.img`),
  - Переработан интерфейс взаимодействия с пользователем (улучшение UX),
* **initramfs**:
  - Улучшена обработка ошибок,
  - Исправлен race condition при монтировании раздела с корневой фс,
  - BusyBox обновлен до версии 1.36.1 (статическая сборка aarch64),
* **USB Gadget**: Настроен USB `ConfigFS` с функцией последовательной консоли ACM в initramfs и rootfs для экстренной отладки и т. д. (115200),
* **Батарея**: Исправлено отображение статуса зарядки и процента уровня заряда батареи (переключено на аппаратный кулонометр со стороны ядра и исправлено масштабирование напряжения),
* **fbcon**: Исправлена видимость курсора (`cur 2`),
* **Динамическая сборка AIK**: Размер `boot.img` теперь зависит в зависимости от размера ядра и initramfs, что обеспечивает ускорение записи `boot` через `fastboot flash` до 4 раз,
* **Переименование утилиты**: (`tc` **→** `twc`) для предотвращения конфликта с системной утилитой Linux Traffic Control,
* **vbmeta**: Заменен оригинальный `vbmeta.img` от MIUI 12.5 на пустой `vbmeta.img`,

## 2.0
* Обновление ядра (`4.19.275-angentoo-kyae` **→** `4.19.325-st8-gnulinux-unified`),
* Исправления тачскрина (бинарные файлы прошивки интегрированы непосредственно в `initramfs /lib/firmware`),
* Новая утилита `tc` (управление фонариком, яркостью экрана и т.д.),
* Утилита `btop` теперь предустановлена по умолчанию,
* SSH-сервер (`openssh`) теперь предустановлен по умолчанию (разрешен вход для root: `PermitRootLogin yes`),
* Исправлена опечатка в `initramfs`,

## 1.0
* Начальная сборка.
