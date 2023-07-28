Использование нескольких профилей в [Cisco AnyConnect VPN](https://efficientuser.com/2017/04/26/setting-multiple-profile-in-cisco-anyconnect-windows/).  
Профили находятся в папке `%ProgramData%\Cisco\Cisco AnyConnect Secure Mobility Client\Profile`.  
Туда нужно подложить клиентский файл profile.xml и после перезапуска клиента добавленный профиль появится в выпадающем списке.

---
Так же для подключения к Cisco AnyConnect VPN можно использовать [OpenConnect](https://github.com/openconnect/openconnect-gui/releases).  
Обычно для подключения достаточно указать адрес сервера (не забыв написать перед ним https://). Адрес сервера берётся из profile.xml