# Запуск бота 24/7 на сервере (VPS)

Инструкция для Ubuntu. Для каждого экземпляра бота нужен отдельный токен и каталог данных.

**Автор:** Павел Войтенко · 📧 pavelblack63@gmail.com

## 1. Возьми VPS
Подготовь сервер с Ubuntu 22.04 или новее и доступом по SSH.

Подключись по SSH:
```bash
ssh root@IP_СЕРВЕРА
```

## 2. Установи Python и инструменты
```bash
apt update && apt install -y python3 python3-pip python3-venv git
```

## 3. Загрузи проект
Скопируй папку проекта в `/opt/miamibarber` (через `scp`, `git` или вручную). Затем:
```bash
cd /opt/miamibarber
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 4. Настрой `.env`
```bash
cp .env.example .env
nano .env   # впиши BOT_TOKEN и ADMIN_IDS, сохрани (Ctrl+O, Enter, Ctrl+X)
```

(Опционально применить пресет ниши: `python apply_preset.py barbershop`)

## 5. Автозапуск через systemd
Сервис в `deploy/miamibarber.service` рассчитан на каталог `/opt/miamibarber`. Если путь другой, измени `WorkingDirectory` и `ExecStart`. Затем:
```bash
cp deploy/miamibarber.service /etc/systemd/system/miamibarber.service
systemctl daemon-reload
systemctl enable miamibarber
systemctl start miamibarber
```

## 6. Проверка и управление
```bash
systemctl status miamibarber      # статус
journalctl -u miamibarber -f      # живые логи
systemctl restart miamibarber     # перезапуск после изменений
systemctl stop miamibarber        # остановить
```

## Несколько клиентов на одном сервере
Для каждого клиента — своя папка и свой сервис:
```bash
cp -r /opt/miamibarber /opt/miamibarber-barber1
# свой .env (свой BOT_TOKEN), свой unit-файл miamibarber-barber1.service с WorkingDirectory=/opt/miamibarber-barber1
```
База у каждого своя (`data/miamibarber.db` внутри папки) — данные не пересекаются.

## Обновление кода
```bash
cd /opt/miamibarber
# замени файлы новыми
systemctl restart miamibarber
```

> Бэкап: периодически копируй файл `data/miamibarber.db` каждого бота — там все записи и настройки.
