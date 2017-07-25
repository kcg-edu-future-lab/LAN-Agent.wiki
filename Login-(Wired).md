APRESIA AccessDefender  
http://10.10.10.10:8080/

## HTTP

```
http://10.10.10.10:8080/cgi-bin/adeflogin.cgi
POST
Content-Type:application/x-www-form-urlencoded
Content:
name=user&pass=pass
```

Content:
```
name:user
pass:pass
```

## Result for Cases
https://github.com/sakapon/WLC-Agent/tree/master/Lab/HTML/Wired

- Success.html
  - `Correct Input`
- Failure.html
  - `Wrong Input`

結果の HTML は、既にログイン済であるかどうかにかかわらない。  
また、ログイン済の状態で不正な情報を送信しても、ログインは解除されない。
