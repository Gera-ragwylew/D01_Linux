# DO1_Linux-1

## Part 1. Установка ОС

* Вывод команды `cat /etc/issue`
![screen](ScreenShots/1Quest.JPG)

## Part 2. Создание пользователя

* Команда добавления нового пользователя.
![screen](ScreenShots/2.1Quest.JPG)

* `sudo usermod` -- добавить пользователя в группу.
* `id -Gn` -- проверить группу.

* Вывод команды cat /etc/passwd.
![screen](ScreenShots/2.2Quest.JPG)

## Part 3. Настройка сети ОС

1. `vim /etc/hostname` -- изменение названия машины.

2. `timedatectl list-timezones` -- список зон.  
`timedatectl set-timezone` -- установить времненную зону.
3. `ip addr show` -- вывести названия сетевых интерфейсов.  
lo предназначен для взаимодействия приложений на компьютере с самим компьютером.

4. `ip addr show` -- вывести ip устройства.  
DHCP - протокол, который обеспечивает автоматическую настройку сетевых параметров для
компьютеров в сети. Эти параметры могут включать IP-адрес, маску подсети, адрес шлюза
по умолчанию и адреса DNS-серверов.

5. `wget -qO- https://ipinfo.io/ip` -- вывести внешний ip адрес шлюза.

6. `vim /etc/netplan/00-installer-config.yaml` -- изменить настройки ip, gw, dns.  
`sudo netplan apply` -- применить изменения.  

7. Пингуем 1.1.1.1  
![screen](ScreenShots/3.1Quest.JPG)  

* Пингуем ya.ru  
![screen](ScreenShots/3.2Quest.JPG)

## Part 4. Обновление ОС

* Обновления установлены  
![screen](ScreenShots/4Quest.JPG)

## Part 5. Использование команды sudo

* sudo -- команда в Linux и других Unix-подобных операционных системах, которая позволяет пользователю запускать программы с привилегиями другого пользователя, обычно суперпользователя или администратора.  

* `sudo usermod -aG sudo username` -- Дать права sudo другому пользователю.  

* Изменение hostname ОС  
![screen](ScreenShots/5Quest.JPG)

## Part 6. Установка и настройка службы времени

* Вывод команды timedatectl show  
![screen](ScreenShots/6Quest.JPG)

## Part 7. Установка и использование текстовых редакторов

* Редактор Vim.
* Для выхода :wq  
![screen](ScreenShots/7.1Quest.JPG)

---

* Редактор Nano.
* Для выхода ctrl+x y enter  
![screen](ScreenShots/7.2Quest.JPG)

---

* Редактор MCEDIT
* Для выхода f2 f10  
![screen](ScreenShots/7.3Quest.JPG)

---

* Редактор Vim
* Для выходы без сохранения :q!  
![screen](ScreenShots/7.4Quest.JPG)

---

* Редактор Nano
* Для выходы без сохранения ctrl+x n  
![screen](ScreenShots/7.5Quest.JPG)

---

* Редактор MCEDIT
* Для выходы без сохранения f10 no  
![screen](ScreenShots/7.6Quest.JPG)

---

* Редактор Vim
* Результат поиска слова  
![screen](ScreenShots/7.7Quest.JPG)
* Для замены слова на другое  
![screen](ScreenShots/7.8Quest.JPG)

---

* Редактор Nano
* Результат поиска слова  
![screen](ScreenShots/7.9Quest.JPG)
* Для замены слова на другое  
![screen](ScreenShots/7.10Quest.JPG)

---

* Редактор MCEDIT
* Результат поиска слова  
![screen](ScreenShots/7.11Quest.JPG)
* Для замены слова на другое  
![screen](ScreenShots/7.12Quest.JPG)

---

## Part 8. Установка и базовая настройка сервиса SSHD

* `sudo apt install ssh` -- установка  
* `sudo apt install openssh-server` -- установка  
* `sudo systemctl enable --now ssh` -- автостарт
* `vim /etc/ssh/sshd_config` -- настроить порт 2022  
* `netstat -tupln | grep LISTEN`
* `ps -e | grep ssh`
* `/etc/init.d/ssh restart` -- рестарт
* Вывод команды netstat -tan  
![screen](ScreenShots/8Quest.JPG)
Netstate -- это команда, которая позволяет просматривать информацию о сетевых
соединениях на компьютере.  
-t -- фильтрует сетевые соединения по протоколу TCP.  
-a -- показывает все активные и пассивные сетевые соединения.  
-b -- показывает имя программы, связанной с каждым сетевым соединением.  
-n -- показывает сетевые адреса в числовом формате, а не в виде доменных имен.  
-o -- показывает идентификатор процесса (PID), связанный с каждым сетевым соединением.  
-p -- позволяет указать протокол, по которому нужно фильтровать сетевые соединения (например, TCP или UDP).  
Recv-Q -- количество запросов в очередях на приём на данном узле/компьютере.  
Send-Q -- количество запросов в очередях на отправку на данном узле/компьютере.  
Local Address -- адрес и номер локального конца сокета.  
Foreign Address -- адрес и номер порта удаленного порта сокета.  
State -- состояние сокета.  
0.0.0.0 -- значит что можно использовать все имеющиеся на Пк адреса.  

## Part 9. Установка и использование утилит top, htop

* uptime -- up 5 min
* количество авторизованных пользователей -- 1 users
* общую загрузку системы -- load average 0.00
* общее количество процессов -- Tasks:117 total
* загрузку cpu -- %Cpu(s) 0.0 us ...
* загрузку памяти -- Mib Mem: 3911.8 total ...
* pid процесса занимающего больше всего памяти -- 435
* pid процесса, занимающего больше всего процессорного времени -- 1077

---

* Сортировка по PID  
![screen](ScreenShots/9.1Quest.JPG)

* Сортировка по PERCENT_CPU  
![screen](ScreenShots/9.2Quest.JPG)

* Сортировка по PERCENT_MEM  
![screen](ScreenShots/9.3Quest.JPG)

* Сортировка по TIME  
![screen](ScreenShots/9.4Quest.JPG)

* Фильтрация для процесса sshd  
![screen](ScreenShots/9.5Quest.JPG)

* Процесс syslog, найденный, используя поиск  
![screen](ScreenShots/9.6Quest.JPG)

* С добавленным выводом hostname, clock и uptime  
![screen](ScreenShots/9.7Quest.JPG)

## Part 10. Использование утилиты fdisk

* Команда disk -l  
![screen](ScreenShots/10.1Quest.JPG)

* Команда free -h  
![screen](ScreenShots/10.2Quest.JPG)

## Part 11. Использование утилиты df

* df для корневого раздела (/) килобайты  
![screen](ScreenShots/11.1Quest.JPG)

* df -Th для корневого раздела (/) ext4  
![screen](ScreenShots/11.1Quest.JPG)

## Part 12. Использование утилиты du

* Размер папки /home  
![screen](ScreenShots/12.1Quest.JPG)

* Размер папки /var (-sh)  
![screen](ScreenShots/12.2Quest.JPG)

* Размер папки /var/log (-sh)  
![screen](ScreenShots/12.3Quest.JPG)

* Все содержимое в /var/log  
![screen](ScreenShots/12.4Quest.JPG)

## Part 13. Установка и использование утилиты ncdu

* Устанвока ncdu  
![screen](ScreenShots/13.1Quest.JPG)

* Размер папки /home  
![screen](ScreenShots/13.2Quest.JPG)

* Размер папки /var  
![screen](ScreenShots/13.3Quest.JPG)

* Размер папки /var/log  
![screen](ScreenShots/13.4Quest.JPG)

## Part 14. Работа с системными журналами

* время последней успешной авторизации-Jan 30 14:33:53 user-2 sudo: gera

* Сообщение о рестарте службы  
![screen](ScreenShots/14Quest.JPG)

## Part 15. Использование планировщика заданий CRON

* Запуск команды uptime через каждые 2 минуты.  
![screen](ScreenShots/15.1Quest.JPG)

* Вывод cat /var/log/syslog  
![screen](ScreenShots/15.2Quest.JPG)

* Cписок текущих заданий для CRON  
![screen](ScreenShots/15.3Quest.JPG)

* Удаление задачи  
![screen](ScreenShots/15.4Quest.JPG)
