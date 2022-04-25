## 設定確認
```
[setupuser@docker-test01 ~]$ localectl
   System Locale: LANG=en_US.UTF-8
       VC Keymap: us
      X11 Layout: n/a
[setupuser@docker-test01 ~]$ 
[setupuser@docker-test01 ~]$ 
[setupuser@docker-test01 ~]$ localectl status
   System Locale: LANG=en_US.UTF-8
       VC Keymap: us
      X11 Layout: n/a
[setupuser@docker-test01 ~]$
```

## 日本語化と時刻再設定
```
[setupuser@docker-test01 ~]$ sudo localectl set-locale LANG=ja_JP.utf8
[setupuser@docker-test01 ~]$ localectl status
   System Locale: LANG=ja_JP.utf8
       VC Keymap: us
      X11 Layout: n/a
[setupuser@docker-test01 ~]$ 
[setupuser@docker-test01 ~]$ date
Mon Apr 25 09:41:52 UTC 2022
[setupuser@docker-test01 ~]$ 
[setupuser@docker-test01 ~]$ source /etc/locale.conf
[setupuser@docker-test01 ~]$ date
2022年  4月 25日 月曜日 09:42:28 UTC
```
