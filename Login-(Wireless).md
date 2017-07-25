Cisco Wireless LAN Controller  
https://wlc.int.kcg.edu/login.html

## HTTP

```
https://wlc.int.kcg.edu/login.html
POST
Content-Type:application/x-www-form-urlencoded
Content:
buttonClicked=4&err_flag=0&err_msg=&info_flag=0&info_msg=&redirect_url=&username=user&password=pass
```

Content:
```
buttonClicked:4
err_flag:0
err_msg:
info_flag:0
info_msg:
redirect_url:
username:user
password:pass
```

## Result for Cases
https://github.com/sakapon/WLC-Agent/tree/master/Lab/HTML/Wireless

- Success.html
  - `Login Required` and `Correct Input`
- Failure.html
  - `Login Required` and `Wrong Input`
- Already.html
  - `Already Logged In`

ログイン済の状態で不正な情報を送信しても、ログインは解除されない。
