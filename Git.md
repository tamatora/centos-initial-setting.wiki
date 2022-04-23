## Gitインストール
```
yum -y remove git
yum -y install https://repo.ius.io/ius-release-el7.rpm
yum -y install git2u yum-utils
yum-config-manager --disable ius

git --version
```