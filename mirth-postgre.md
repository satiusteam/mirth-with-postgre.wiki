
sed -i s/mirror.centos.org/vault.centos.org/g /etc/yum.repos.d/CentOS-*

sed -i s/^#baseurl=http/baseurl=http/g /etc/yum.repos.d/CentOS-*

sed -i s/^mirrorlist=http/#mirrorlist=http/g /etc/yum.repos.d/CentOS-*

yum clean all

yum makecache






1. Get machine with Centos 7 64bit installed 

   sudo yum install net-tools | epel-release | ntsysv | mc | htop

2. sudo yum update

3. https://www.oracle.com/java/technologies/downloads/

4. install java

5. java -version

6. sudo yum install postgresql-server postgresql-contrib

7. sudo postgresql-setup initdb

8. sudo nano /var/lib/pgsql/data/pg_hba.conf

  host    all    all     127.0.0.1/32     md5

  host    all    all     ::1/128          md5

9. sudo systemctl start postgresql

10. sudo systemctl enable postgresql

11. https://www.nextgen.com/products-and-services/mirth-connect-downloads

12. install mirth
    rpm -Uvh mirthconnect-4.0.1.b293-linux.rpm

13. sudo -u postgres createuser -d -R -P mirthdb

14. sudo -u postgres createdb -O mirthdb mirthdb

15. sudo nano /var/lib/pgsql/data/postgresql.conf

    autovacuum=on

    autovacuum_vacuum_threshold=1000

16. sudo nano /opt/mirthconnect/conf/mirth.properties
    database = postgres

   database.url = jdbc:postgresql://localhost:5432/mirthdb

   database.username = mirthdb

   database.password = "YoUr_PaSsWoRd"

17. sudo nano /opt/mirthconnect/mcservice.vmoptions
    -server

    -Xms512m

    -Xmx1024m

    -Djava.awt.headless=true

    -Dapple.awt.UIElement=true

18. sudo systemctl restart mcservice

Samba


rpm -qa | grep samba

yum instqall samba* -y

yum install ntsysv

service smb start

service nmb start


useradd mirth

groupadd mirth

usermod -a -G mirth mirth

smbpasswd -a mirth

cd /home/mirth

mkdir interfaces

chown -R mirth:mirth interfaces/

chmod -R 0770 interfaces/

service smb restart

service nmb restart

