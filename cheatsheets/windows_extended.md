## 📋Содержание

- [1. Сетевые подключения](#1-сетевые-подключения)
- [2. Процессы и службы](#2-процессы-и-службы)
- [3. Пользователи и группы](#3-пользователи-и-группы)
- [4. Журналы событий](#4-журналы-событий)
- [5. Файловая система и права](#5-файловая-система-и-права)
- [6. Политики безопасности](#6-политики-безопасности)
- [7. Аудит и мониторинг](#7-аудит-и-мониторинг)
- [8. PowerShell для ИБ](#8-powershell-для-иб)

---

## 1. Сетевые подключения

| Команда | Описание |
|---------|----------|
| `netstat -ano` | Все активные подключения с PID |
| `netstat -anob` | Подключения с именем исполняемого файла (требует прав администратора) |
| `netstat -r` | Таблица маршрутизации |
| `netstat -e` | Статистика Ethernet |
| `netstat -s` | Статистика по протоколам |
| `netstat -ano \| findstr ESTABLISHED` | Только установленные соединения |
| `netstat -ano \| findstr :3389` | Проверка RDP-подключений |
| `Get-NetTCPConnection` | PowerShell: активные TCP-подключения |
| `Get-NetUDPEndpoint` | PowerShell: UDP-эндпоинты |
| `Get-NetFirewallRule` | PowerShell: правила фаервола |
| `netsh advfirewall show allprofiles` | Состояние профилей фаервола |
| `netsh advfirewall firewall show rule name=all` | Все правила фаервола |
| `netsh interface portproxy show all` | Проверка port proxy (часто используется злоумышленниками) |
| `ipconfig /displaydns` | Кэш DNS (индикаторы C2) |
| `ipconfig /flushdns` | Очистка кэша DNS |
| `arp -a` | ARP-таблица (обнаружение ARP-spoofing) |
| `route print` | Таблица маршрутизации |
| `nslookup <domain>` | Проверка DNS-записей |
| `Test-NetConnection -ComputerName <host> -Port <port>` | PowerShell: проверка доступности порта |

---

## 2. Процессы и службы

| Команда | Описание |
|---------|----------|
| `tasklist` | Список процессов |
| `tasklist /v` | Подробная информация о процессах |
| `tasklist /svc` | Процессы и связанные службы |
| `tasklist /m` | Загруженные DLL для каждого процесса |
| `tasklist /fi "imagename eq cmd.exe"` | Фильтр по имени |
| `tasklist /fi "pid eq 1234"` | Фильтр по PID |
| `wmic process get name,processid,commandline,parentprocessid` | Процессы с командной строкой и родителем |
| `wmic process where "name='powershell.exe'" get commandline` | Командная строка PowerShell |
| `Get-Process` | PowerShell: список процессов |
| `Get-Process \| Sort-Object CPU -Descending` | Топ процессов по CPU |
| `Get-CimInstance Win32_Process` | WMI: процессы с командной строкой |
| `Get-CimInstance Win32_Process \| Where-Object {$_.CommandLine -like "*encoded*"}` | Поиск encoded-команд |
| `sc query` | Список служб |
| `sc queryex type= service state= all` | Все службы с состоянием |
| `sc qc <service>` | Конфигурация службы (путь к бинарю) |
| `Get-Service` | PowerShell: службы |
| `Get-WmiObject Win32_Service \| Select Name,PathName,StartMode` | Пути служб (поиск подозрительных) |
| `driverquery /v` | Список драйверов |
| `schtasks /query /fo LIST /v` | Планировщик задач (подробно) |
| `Get-ScheduledTask` | PowerShell: задачи планировщика |

---

## 3. Пользователи и группы

| Команда | Описание |
|---------|----------|
| `net user` | Список локальных пользователей |
| `net user <username>` | Информация о пользователе (последний вход, права) |
| `net user <username> /domain` | Информация о доменном пользователе |
| `net localgroup` | Список локальных групп |
| `net localgroup administrators` | Члены группы администраторов |
| `net localgroup "Remote Desktop Users"` | Члены группы RDP |
| `whoami` | Текущий пользователь |
| `whoami /priv` | Привилегии текущего пользователя |
| `whoami /groups` | Группы текущего пользователя |
| `whoami /all` | Полная информация о пользователе |
| `Get-LocalUser` | PowerShell: локальные пользователи |
| `Get-LocalGroupMember -Group Administrators` | PowerShell: члены группы администраторов |
| `Get-ADUser -Filter *` | Доменные пользователи (требует RSAT) |
| `Get-ADGroupMember -Identity "Domain Admins"` | Члены Domain Admins |

---

## 4. Журналы событий

| Команда | Описание |
|---------|----------|
| `eventvwr.msc` | Графический просмотрщик событий |
| `wevtutil el` | Список всех журналов событий |
| `wevtutil qe Security /c:50 /f:text` | Последние 50 событий Security |
| `wevtutil qe System /c:50 /f:text` | Последние 50 событий System |
| `wevtutil qe Security /q:"*[System[(EventID=4625)]]" /f:text` | Неудачные входы (4625) |
| `wevtutil qe Security /q:"*[System[(EventID=4624)]]" /f:text` | Успешные входы (4624) |
| `Get-WinEvent -LogName Security -MaxEvents 50` | PowerShell: последние события Security |
| `Get-WinEvent -FilterHashtable @{LogName='Security';ID=4625}` | PowerShell: неудачные входы |
| `Get-WinEvent -FilterHashtable @{LogName='Security';ID=4688}` | PowerShell: создание процессов |
| `Get-WinEvent -FilterHashtable @{LogName='System';Level=1,2}` | PowerShell: критические ошибки |
| `Get-EventLog -LogName Security -Newest 50` | Устаревший, но рабочий вариант |

**Ключевые Event ID:**

| Event ID | Описание |
|----------|----------|
| 4624 | Успешный вход |
| 4625 | Неудачный вход |
| 4634 | Выход из системы |
| 4648 | Вход с явными учётными данными |
| 4672 | Назначены привилегии администратора |
| 4688 | Создан новый процесс |
| 4698 | Создана задача планировщика |
| 4720 | Создан пользователь |
| 4726 | Удалён пользователь |
| 4728 | Добавлен в глобальную группу |
| 4732 | Добавлен в локальную группу |
| 7045 | Установлена новая служба |
| 1102 | Очищен журнал аудита |

---

## 5. Файловая система и права

| Команда | Описание |
|---------|----------|
| `icacls <path>` | Права доступа к файлу/папке |
| `icacls <path> /grant <user>:<perm>` | Выдать права |
| `icacls <path> /deny <user>:<perm>` | Запретить права |
| `icacls <path> /reset /t` | Сброс прав рекурсивно |
| `takeown /f <path> /r` | Взять ownership рекурсивно |
| `attrib` | Атрибуты файлов |
| `attrib -h -r -s <file>` | Снять скрытые/только чтение/системные атрибуты |
| `dir /a` | Показать все файлы, включая скрытые |
| `dir /o:d` | Сортировка по дате |
| `Get-Acl <path>` | PowerShell: ACL объекта |
| `Get-ChildItem -Force` | PowerShell: все файлы, включая скрытые |
| `Get-ChildItem -Recurse -Hidden` | Рекурсивный поиск скрытых файлов |
| `Get-FileHash <file> -Algorithm SHA256` | Хеш файла (IOC-проверка) |
| `certutil -hashfile <file> SHA256` | Альтернативный способ хеша |
| `findstr /s /i "password" *.*` | Поиск строки в файлах рекурсивно |
| `where /r C:\ <filename>` | Поиск файла по имени |

**Поиск подозрительных файлов:**

```text
Get-ChildItem C:\ -Recurse -Include *.exe,*.dll -ErrorAction SilentlyContinue |
  Where-Object {$_.CreationTime -gt (Get-Date).AddDays(-7)}
