Проверить вес папки:
du -sh /var/log/httpd/ - апач логи
du -sh /var/www/janko164/ - папка пользователя
du -sh ./*
du -s --inodes folder - количество инодов в папке folder
Общее занятое пространство:
df -h
df -h | awk '{c=substr($0, 1, 2); if (p != c && NR != 1){print ""; p = c}; print $0}'
df -i    -  количество инодов

Изменить место на VPS до максимально доступного
resize2fs /dev/vda1
chattr -i /usr/lib/udev/rules.d/60-net.rules && resize2fs /dev/vda1

Очистка лога (обнуление)
> error_log (из папки с файлом, например /var/log/httpd/)
cp /dev/null xxx.log  или так
tee xxx.log < /dev/null или даже так
В ISPmanager, можно войти как пользователь, выбрать раздел "Журнал", выбрать лог и нажать "очистить" - хз как оно очищает, и будет ли работать

Заходим под админом, убиваем все процессы
sudo /usr/bin/pkill -9 -u USER

Очистить логи входа apache
> /var/www/httpd-logs/norm-load.ru.access.log

Просмотр процессов на сервере с ISPmanager
tail -f /usr/local/mgr5/var/usermove.log

Запуск процессов в "окне", чтобы можно было его сворачивать
- screen, screen -r,  -ls, Ctrl+a - команды (d свернуть screen, k  kill)
screen -XS [session # you want to quit] quit     - убить screen

Проверить количество подключений к серверу
netstat -anp |grep 'tcp\|udp' | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -n

Упаковка папки (делать внутри самой папки)
tar -pczf имяархива.tar.gz *

Разархивировать часть бекапа
Для этого необходимо выполнить следующую команду:
tar -zxvf mytar.ball.tar.gz -C /tmp dir-name
При этом необходимо указывать путь к папке, как он сохранен в архиве. Посмотреть можно следующей командой:
tar -ztf backup.tar.gz |grep dir-name
Пример
tar -zxvf mytar.ball.tar.gz -C /tmp www/domain.com/data/
Разархивирует содержимое папки www/domain.com/data/ в папку /tmp

Убить процессы пользователя
sudo /usr/bin/pkill -9 -u user123
pkill -9 -u <user>
убить процесс по ID выполняется из аккаунта пользователя
kill -9 PID

VPS (CentOS)
вывод количества запросов с одного IP
cat /var/www/httpd-logs/chickensfarm.biz.access.log | grep "66.249.82.114" | sort | uniq -c | awk '{print $1,$2}'| wc -l

вывод количества запросов со всех IP в логе доступа
cat /var/www/httpd-logs/chickensfarm.biz.access.log | awk '{print $1}'| sort | uniq -c

Узнать количество ядер в системе:
nproc или grep -c '^processor' /proc/cpuinfo

Узнать разрядность системы
uname -a

Centos список репозиториев
/etc/yum.repos.d/

чтобы активировать epel
vim /etc/yum.repos.d/epel.repo и там ставим 1 напротив enable

Установка mod_rpaf для CentOS 32bit
rpm -ivh http://www6.atomicorp.com/channels/atomic/centos/6/i386/RPMS/mod_rpaf-0.8-3.el6.art.i686.rpm

CentOS
Если при входе в phpMyAdmin через ISPmanager кидает на 80 порт а затем при авторизации пишет что-то про ssl_too_long добавляем в
/etc/phpMyAdmin/config.inc.php
$cfg['PmaAbsoluteUri'] = ‘https://ваш домен/myadmin’;
$cfg['ForceSSL'] = true;
или просто
$cfg['ForceSSL'] = true;

Чистим папку в которой очень много файлов:
find /home/pac150/Maildir/new/ -type f -exec rm {} \;
find  public_html/cache/pages_delete -type f | xargs rm -f

perl -e 'chdir "/path/to/dir/" or die; opendir D, "."; while ($n = readdir D) { unlink $n }'

find . -type f -name "filename*" -delete  #заходим в папку с файлами , кот. нужно удалить

Посчитать количество файлов в папке:
ls -f . | wc -l
или
find . -type f -maxdepth 1 | wc -l
рекурсивно в поддиректориях
find . -type f | wc -l
с определенным расширением
find . -type f -name "*.txt" | wc -l

Проверить включен ли mod_rewrite
grep -i LoadModule /etc/httpd/conf/httpd.conf | grep rewrite

Добавить порты для nginx:
В файл /etc/nginx/nginx.conf
server {
server_name domain.ru www.domain.ru;
listen 185.43.220.31;
listen 8080;
listen 8081;
и т.д.
Если портов очень дохуя, тогда такая строка в httpd.conf:
listen 185.43.221.231:8081 185.43.221.231:8082 185.43.221.231:8083 185.43.221.231:8084 185.43.221.231:8085 185.43.221.231:8086 185.43.221.231:8087 185.43.221.231:8088 185.43.221.231:8089 185.43.221.231:8090 185.43.221.231:8091 185.43.221.231:8092 185.43.221.231:8093 185.43.221.231:8094 185.43.221.231:8095 185.43.221.231:8096 185.43.221.231:8097 185.43.221.231:8098 185.43.221.231:8099 185.43.221.231:8100 185.43.221.231:8101 185.43.221.231:8102 185.43.221.231:8103 185.43.221.231:8104 .....

Найти файлы измененные в последние 2 дня
find /home/yourdirectory/yoursite/ -mtime -2 -ls

Запуск aibolit
 for i in `/usr/local/ispmgr/sbin/mgrctl -m ispmgr user | sed 's/=/ /' | awk '{print $2}'`; do /usr/bin/php /var/www/$i/data/www/ai-bolit.php --report=/tmp/report/$i.html ; done
или так
 for i in `/usr/local/ispmgr/sbin/mgrctl -m ispmgr user | sed 's/=/ /' | awk '{print $2}'`; do /usr/bin/php -d shot_open_tag=1 /ai-bolit.php --path=/var/www/$i/data/www/ --report=/tmp/report/$i.html ; done

получить корневые папки всех доменов
/usr/local/ispmgr/sbin/mgrctl -m ispmgr wwwdomain | awk '{print $4}' | sed 's/docroot=//g'

отправка результатов вывода top на email в Debian
Чтобы отправить результат команды top в файл в Debian недостаточно просто написат
top > /path/to/file.txt

Нам понадобится указать дополнительные параметры -b ("Batch mode") и -n (кол-во итераций):
top -n1 -b > /path/to/file.txt

Эта команда выдаст всю необходимую информацию аккуратно в файл.

Сможете даже отправить себе результат на email
top -n1 -b | mail -s "Email subject" your@email.com

Узнать в каом режиме работает апач(mpm-itk или prefork)
Debian
apache2ctl -t -D DUMP_MODULES  
или
apache2 -V
Смотреть, какой из модулей загружен: mpm_prefork_module или mpm_worker_module.

Centos
httpd -V
смотреть строку Server MPM:

Удалить репозиторий в Centos
rpm -qf /etc/yum.repos.d/RepoName.repo  - это посмотреть имя
и потом
yum remove полученное имя

Перезагрузка сервера
echo b > /proc/sysrq-trigger

Логирование Mysql включено изначально и лог находится в папке
/var/lib/mysql/$hostname.err

Проверить нагрузку на порт

Либо:
vnstat

Или:
vnstat -l -i enp4s0

Где, enp4s0 - порт

Количество соединений с IP на сервере
netstat -n | grep :80 | awk '{print $5}' | cut -d':' -f1 | sort | uniq -c | sort -nr | head

Вывод значения ссылки
readlink -f /path/to/link/ - выведет значение ссылкиnetstat -n --tcp | grep SYN_RECV | wc -l

Проверка порта
netstat -n --tcp | grep 80
https://rusua.org.ua/2013/01/07/411/

IP направить в ноль
# ip route add blackhole 193.19.153.3
убрать
ip route del blackhole 193.19.153.3



Вы ничего не меняли. Вот выборка файлов в которых указано старое имя сайта :


d3232207@sr43 [~]# find molotpro.ru/ -type f 2>/dev/null | xargs grep -rl restoran-shop.ru 2>/dev/null
molotpro.ru/phpinc/modal.php
molotpro.ru/korzina.php
molotpro.ru/admin/func/city.php
molotpro.ru/xml/xml.php
molotpro.ru/func/catalog/idtovar.php
molotpro.ru/func/guest.php
molotpro.ru/politika.php

Поиск содержимого в файлах

grep -Ril "text-to-find-here" /

    i обозначает случай игнорирования (необязательно в вашем случае).
    R означает рекурсивный.
    l означает "показать имя файла, а не сам результат".
    / означает начало с корня вашей машины.


Установка Centos 6 (Для ISP4 подходит)
yum install php-pdo php-mysqli

Изменить права папок и файлов
find ./ -type f -exec chmod 644 {} \;
find ./ -type d -exec chmod 755 {} \;
