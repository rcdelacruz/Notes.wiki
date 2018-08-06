```
$ oc new-project magento-openshift
$ oc adm policy add-scc-to-user anyuid system:serviceaccount:magento-openshift:default #for root access
```

Update PHP version to 7.1
```
kill -9 `ps -ef | grep php-fpm | grep -v grep | awk '{print $2}'`

$ oc new-app --name=mysql -e MYSQL_USER=strat_admin -e MYSQL_PASSWORD=str5t5adm1n$$ -e MYSQL_DATABASE=magento -e MYSQL_AIO=0 registry.access.redhat.com/rhscl/mysql-57-rhel7
$ oc new-app locnh/docker-magento --name magento
$ oc rsync magento-openshift magento-1-tbnrc:/var/www/ #use git instead

$ yum remove php-cli mod_php php-common
$ rpm -Uvh http://rpms.remirepo.net/enterprise/remi-release-7.rpm
$ yum-config-manager --enable remi-php71
$ wget https://getcomposer.org/download/1.6.5/composer.phar
$ yum install php \
                    php-bcmath \
                    php-cli \
                    php-fpm \
                    php-gd \
                    php-intl \
                    php-mbstring \
                    php-mcrypt \
                    php-mysqlnd \
                    php-pdo \
                    php-pecl-igbinary \
                    php-pecl-imagick \
                    php-pecl-oauth \
                    php-pecl-redis \
                    php-pecl-zendopcache \
                    php-process \
                    php-soap \
                    php-xml \
                    php-zip && yum clean all
$ yum install php-pecl-zip
$ yum install cronie
```