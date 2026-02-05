# Broadcom STA (wl) DKMS – Kernel 6.x Compatibility Fix

Патченые исходники проприетарного драйвера **Broadcom STA (wl)** версии  
`6.30.223.271`, адаптированные для сборки и работы на современных ядрах Linux (6.x).

Проект предназначен для старых Wi-Fi чипов Broadcom, где открытые драйверы (`b43`, `brcmsmac`) работают нестабильно или медленно.

---

## ✨ Что сделано

В исходники внесены минимальные изменения:

- Замена устаревших макросов (`from_timer`)
- Исправления таймеров под новый kernel API
- Совместимость с обновлённым `netif_napi_add`
- Поддержка новых заголовков ядра
- Устранены ошибки `implicit declaration`
- Сборка без ошибок на ядрах ≥ 6.0

Функциональность драйвера не менялась.

---

## 📡 Поддерживаемые чипы (наиболее распространённые)

| Chipset | PCI ID пример |
|--------|---------------|
| BCM4311 | 14e4:4311 |
| BCM4312 | 14e4:4315 |
| BCM4313 | 14e4:4727 |
| BCM4321 | 14e4:4328 |
| BCM4322 | 14e4:432b |
| BCM43224 | 14e4:4353 |
| BCM43225 | 14e4:4357 |
| BCM4331 | 14e4:4331 |
| BCM4360 | 14e4:43a0 |

Проверить свой адаптер:

```bash
lspci -nn | grep -i broadcom
```

## ✅ Поддерживаемые системы

- Ubuntu / Linux Mint / Debian
- Kernel 6.0+
- DKMS
- Secure Boot (модуль подписывается автоматически)

## 📦 Установка

### 1. Зависимости

```bash
sudo apt update

sudo apt install -y dkms build-essential linux-headers-$(uname -r)
```

### 2. Клонирование

```bash
git clone https://github.com/WebProWWW/broadcom-sta-6.30.223.271.git

cd broadcom-sta-6.30.223.271
```

### 3. Регистрация в DKMS

```bash
sudo dkms add .

sudo dkms build broadcom-sta/6.30.223.271

sudo dkms install broadcom-sta/6.30.223.271
```

### 4. Удалить конфликтующие драйверы

```bash
sudo modprobe -r b43 ssb bcma brcmsmac
```

### 5. Загрузить wl

```bash
sudo modprobe wl
```

### 6. Заблокировать b43 навсегда

```bash
sudo tee /etc/modprobe.d/blacklist-broadcom.conf <<EOF
blacklist b43
blacklist ssb
blacklist bcma
blacklist brcmsmac
EOF
```
Перезагрузка:

```bash
sudo reboot
```

## 🔍 Проверка

```bash
lsmod | grep wl

ip link

iw dev
```

Ожидается интерфейс типа:

```
wlan0

wlp2s0
```

## 🔄 Автопересборка

DKMS автоматически пересобирает модуль при обновлении ядра.

Проверка:

```bash
dkms status
```

Пример:

```bash
broadcom-sta/6.30.223.271, 6.17.0-14-generic, x86_64: installed
```

## 🛠 Troubleshooting
### ❌ Module wl not found

```bash
sudo dkms install broadcom-sta/6.30.223.271

sudo depmod -a

sudo modprobe wl
```

### ❌ Secure Boot блокирует модуль

В BIOS отключить Secure Boot

ИЛИ

```bash
sudo mokutil --disable-validation
```

### ❌ Wi-Fi есть, но нет сетей

```bash
sudo nmcli radio wifi on

sudo rfkill unblock all

sudo systemctl restart NetworkManager
```

### ❌ Низкая скорость

```bash
sudo iwconfig wlan0 power off
```

(заменить wlan0 на свой интерфейс)

### ❌ b43 снова загрузился

```bash
lsmod | grep b43
```

Если есть — проверить blacklist файл и пересобрать initramfs:

```bash
sudo update-initramfs -u
```

## ⚠️ Ограничения

- Некоторые карты не поддерживают 5GHz
- Драйвер проприетарный и не развивается

## 📜 Лицензия

Оригинальный код: Broadcom Corporation

Патчи: MIT

## 👤 Авторы

- Broadcom Corporation — оригинальный драйвер
- ChatGPT — анализ API ядра, подготовка патчей и адаптация под Kernel 6.x

## ⭐ Если проект помог

Поставьте звезду ⭐