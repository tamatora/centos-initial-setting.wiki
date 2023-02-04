## Gitインストール
```
yum -y remove git
yum install https://repo.ius.io/ius-release-el7.rpm https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
yum install http://mirror.centos.org/centos/7/os/x86_64/Packages/libsecret-0.18.6-1.el7.x86_64.rpm
yum install emacs-filesystem
yum install pcre2
yum install git --enablerepo=ius --disablerepo=
[新しい圧縮された (ZIP) フォルダー.zip](https://github.com/tamatora/centos-initial-setting/files/10593766/ZIP.zip)
base,epel,extras,updates

git --version
```

## リポジトリ用SSH-KEY作成
```
cd ~/.ssh
ssh-keygen -t rsa -C "xxxx"
```

## git configの設定追加
```
git config user.email "e-mail"
git config user.name "アカウント"
```
