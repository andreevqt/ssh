# Домашнее задание по теме «Работа с серверами и протокол удалённого управления SSH»

### Кейс 1: Установка и настройка SSH-сервера
```bash
# Установка SSH-сервера
sudo apt-get update
sudo apt-get install openssh-server

# Запуск и проверка статуса
sudo systemctl start ssh
sudo systemctl enable ssh
sudo systemctl status ssh
```

### Кейс 2: Подключение у удаленному серверу
```bash
# Подключение к удаленному серверу
ssh username@server_ip
```

### Кейс 3: Копирование файлов с помощью SCP
```bash
# Копирование файла с локальной машины на удаленный сервер
scp local_file.txt username@server_ip:/path/to/destination/

# Копирование директории рекурсивно
scp -r local_directory/ username@server_ip:/path/to/destination/

# Копирование файла с удаленного сервера на локальную машину
scp username@server_ip:/path/to/remote_file.txt /local/destination/

# Копирование с указанием порта
scp -P 2222 local_file.txt username@server_ip:/path/to/destination/
```

### Кейс 4: Работа с ключами SSH
```bash
# Генерация пары ключей RSA
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Генерация ключей Ed25519 (более современный вариант)
ssh-keygen -t ed25519 -C "your_email@example.com"

# Копирование публичного ключа на сервер
ssh-copy-id username@server_ip

# Альтернативный способ копирования ключа
cat ~/.ssh/id_rsa.pub | ssh username@server_ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

# Подключение с использованием ключей
ssh username@server_ip
```
