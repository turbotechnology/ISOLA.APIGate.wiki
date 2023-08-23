* `cd C:\Program Files\Git\usr\bin`
* Сформируйте ключ  
    `ssh-keygen -t rsa -b 4096 -C "your email"`  
    запросит имя файла с ключа и пароль, можно нажать 3 раза Enter, будет имя ключа по умолчанию id_rsa и без пароля
* Добавьте открытый ключ SSH в учетную запись на [github](https://github.com/settings/ssh/new)/[gitlab](https://gitlab.com/-/profile/keys)  
    чтобы из командной строки взять его в буфер обмена  
    `cat %userprofile%\.ssh\id_rsa.pub | clip`

---
А это похоже нужно для ключей с нестандартным именем и/или запароленных
* Запустите ssh-agent  
    `start-ssh-agent`
* Добавьте закрытый ключ SSH в ssh-agent  
    `ssh-add %userprofile%\.ssh\id_rsa`
