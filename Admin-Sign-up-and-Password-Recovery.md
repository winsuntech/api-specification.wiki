# Account

```javascript
password: {
  is
}
```

```javascript
user account: {
  "hua-uuid": "<unique user id>",
  "displayName": "<username>",
  "passwords": [
    <>
    ],
  "isAdmin": _boolean_
  
```

# First Time Sign-up

The first sign-up user will become the admin user of the (NAS) host.

1. User name, password, and email address are required.
2. The system will create the first user, set it as admin, mark the account as Waiting-For-Activation.

1. 首次登录时要求用户提供用户名和密码；
2. 系统自动为用户生成一个UUID，作为Host User Account的唯一识别符；该UUID不可更改；
3. 用户名不作为登录凭据，仅用于显示，可更改；
4. 密码需输入两次；
5. 首次登录用户需提供自己的Email邮箱；邮箱作为找回密码的唯一依据；
6. 用户输入Email邮箱、用户名、密码，系统生成UUID之后，会通过Cloud Server代发一份邮件，至用户提供的邮箱；
7. 邮件内包含一个Token字符串，用户需复制该字符串至操作界面；
8. 系统验证Token之后，激活第一个用户帐号，该帐号具有管理员权限；

# 密码找回

1. 用户发起密码找回动作，需指定某个现存的管理员帐号，启动密码找回过程；
2. Host会生成一个具有时效的Token，要求Cloud Server代发邮件至指定邮件地址；
3. 该请求应使用密钥签署；
4. Cloud Server用公钥验证Host身份，代发邮件；
5. 用户通过邮件获取Token填入页面；
6. 用户可以执行修改密码操作；

