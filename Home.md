**目录**

[TOC]
# 测试用例
## 注册模块
###  facebook注册
#### 手机注册
##### 用例1
```
* 用例标题： 手机注册
* 前提条件： 1、打开vbike
* 测试步骤：
              1. 单击【log  in】
              2.单击【continue withfacebook】
              3. 单击【创建账户】
              4.在“你的姓名是”里输入姓：weyuh  名：gdwjq，单击【下一页】
              5. 在“你的生日”里选择你的生日，单击【下一页】
              6. 单击【是】
              7.在“电话号码”里输入正确的手机号，单击【下一页】
              8. 在“你的性别”里选择男、女，单击【下一页】
              9. 在“新密码”里输入你想要设置的密码，单击注册
* 期望结果：
               1、弹出一个“邮箱注册”的界面
               2、跳转到facebook的注册网页
               3、弹出一个“你的姓名是”的界面
               4、弹出一个“你的生日”的界
               5、出现一个“验证生日”的弹出框
               6、弹出一个“请输入手机号”的界面
               7、弹出一个“你的性别”的界面
               8、弹出一个“新密码”的界面
               9、注册成功
```
#### 邮箱注册
##### 用例1
```
* 用例标题：邮箱注册
* 前提条件：1、打开vbike
* 测试步骤 ：
        1.单击【log  in】
	    2.单击【continue with facebook】
	    3.单击【创建账户】
	    4.在“你的姓名是”里输入姓：weyuh  名：gdwjq，单击【下一页】
	    5.在“你的生日”里选择你的生日，单击【下一页】
	    6.单击【是】
	    7.单击【使用邮箱注册】
	    8.在“电子邮箱”里输入正确的邮箱号，单击【下一页】
	    9.在“你的性别”里选择男、女，单击【下一页】
	    10.在“新密码”里输入你想要设置的密码，单击注册
* 期望结果：
         1、弹出一个“邮箱注册”的界面
	     2、跳转到facebook的注册网页
	     3、弹出一个“你的姓名是”的界面
	     4、弹出一个“你的生日”的界面
	     5、出现一个“验证生日”的弹出框
	     6、弹出一个“请输入手机号”的界面
	     7、弹出一个“请输入邮箱号”的界面
	     8、弹出一个“你的性别”的界面
	     9、弹出一个“新密码”的界面
	     10、注册成
```
### 本地注册
#### 手机注册
##### 用例1
```
* 用例标题： 验证手机注册中“手机号码”的有效性测试
* 前提条件： 1、打开vbike
* 测试步骤：
        1.单击【log in】
	    2.单击【Mobile】
	    3.在“mobile”里选择自己国家的区号以及自己的电话号码，其它输入框都填写正确
	    4.单击勾选框
	    5.单击【register】并单击【ok】
	    6.在“mobile  verification”里输入正确的短信验证码，其它都填写正确
	    7.单击【sign up】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“手机注册”的界面
	    5、弹出一个“mobile  verification”的界面，在短信里收到验证码
	    7、手机注册成功并登陆
```
##### 用例2
```
* 用例标题：验证手机注册中“被注册过手机号码”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
         1.单击【log in】
	     2.单击【Mobile】
	     3.在“mobile”里选择自己国家的区号以及自己的电话号码，其它输入框都填写正确
	    4. 单击勾选框
	     5.单击【register】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“手机注册”的界面
	    5、弹出一个“cell  number has been  registered”的说明
```
##### 用例3
```
* 用例标题：验证手机注册中“隐私协议”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log in】
	    2.单击【Mobile】
	    3.在“mobile”里选择自己国家的区号以及自己的电话号码，其它输入框都填写正确
	    4.单击【register】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“手机注册”的界面
	    4、弹出一个“you will have to accept   our terms and conditions as well as the privacy policy to use our services“的说明
```
##### 用例4
```
* 用例标题：验证手机注册中“短信验证码”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log in】
	    2.单击【Mobile】
	    3.在“mobile”里选择自己国家的区号以及自己的电话号码，其它输入框都填写正确
	    4.单击勾选框
	    5.单击【register】并单击【ok】
	    6.在“mobile  verification”里输入错误的4位数短信验证码，其它都填写正确
	    7.单击【sign up】
	    8.在“mobile  verification”里输入错误的6位数短信验证码，其它都填写正确
	    9.单击【sign up】
	    10.在“mobile  verification”里输入正确的短信验证码，其它都填写正确
	    11.单击【sign up】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“手机注册”的界面
	    5、弹出一个“mobile  verification”的界面，在短信里收到验证码
	    7、弹出一个“please enter a valid verification number”的说明
	    9、弹出一个“verification code has expired please obtain a new one”的说明
	    11、手机注册成功并登陆
```
##### 用例5
```
* 用例标题：验证手机注册中“密码”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log in】
	    2.单击【Mobile】
	    3.在“mobile”里选择自己国家的区号以及自己的电话号码，其它输入框都填写正确
	    4.单击勾选框
	    5.单击【register】并单击【ok】
	    6.在“password”里输入为空，其它都填写正确
	    7.单击【sign up】
* 期望结果：
         1、弹出一个“邮箱注册”的界面
	     2、弹出一个“手机注册”的界面
	     5、弹出一个“mobile  verification”的界面，在短信里收到验证码
	     7、弹出一个“please enter a vlid password”的说明
```
##### 用例6
```
* 用例标题：验证手机注册中“确认密码”的无效性测试   
* 前提条件：验证手机注册中“确认密码”的无效性测试   
* 测试步骤：
        1.单击【log in】
	    2.单击【Mobile】
	    3.在“mobile”里选择自己国家的区号以及自己的电话号码，其它输入框都填写正确
	    4.单击勾选框
	    5.单击【register】并单击【ok】
	    6.在“password”里输入weike5217.在“confirm”里输入weike，其它都填写正确
	    7.单击【sign up】
	    8.在“password”里输入weike521
	    9.在“confirm”里输入为空，其它都填写正确
	    10.单击【sign up】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“手机注册”的界面
	    5、弹出一个“mobile  verification”的界面，在短信里收到验证码
	    7、弹出一个“password are inconsistent please re-enter”的说明
	    10、弹出一个“password are inconsistent please re-enter”的说明
```
##### 用例7
```
* 用例标题：验证手机登录中“区号”的有效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【mobile】
	    4.在“mobile”里选择自己国家的区号，输入正确的手机号
	    5.在“password”里输入正确的密码
	    6.单击【log in】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“手机登录”的界面
	    6、登录成功并跳转到vbike主页面
```
##### 用例8
```
* 用例标题：验证手机登录中“区号”的无效性测试 
* 前提条件： 1、打开vbike 
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【mobile】
	    4.在“mobile”里选择错误的国家区号，输入正确的手机号
	    5.在“password”里输入正确的密码
	    6.单击【log in】
	    7.在“mobile”里选择正确的国家区号，输入正确的手机号
	    8.在“password”里输入正确的密码
	    9.单击【log in】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“手机登录”的界面
	    6、弹出一个“incorrect username or password”的说明
	    9、登录成功并跳转到vbike主页面
```
##### 用例9
```
* 用例标题： 验证手机登录中“手机号”的无效性测试
* 前提条件： 1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【mobile】
	    4.在“mobile”里选择正确的国家区号，输入错误的手机号
	    5.在“password”里输入正确的密码
	    6.单击【log in】
	    7.在“mobile”里选择正确的国家区号，手机号输入为空
	    8.在“password”里输入正确的密码
	    9.单击【log in】
	    10.在“mobile”里选择正确的国家区号，输入正确的手机号
	    11.在“password”里输入正确的密码
	    12.单击【log in】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“手机登录”的界面
	    6、弹出一个“incorrect username or password”的说明
	    9、弹出一个“enter your mobile number”的说明
	    12、登录成功并跳转到vbike主页面
```
#### 邮箱注册
##### 用例1
```
* 用例标题：验证邮箱注册中“邮箱”的有效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.在“email”里输入正确的邮箱号，其它输入框填写正确
	    3.单击勾选框
	    4.单击【register】并单击【ok】
	    5.在“verification code”里输入正确邮箱验证码，其他都填写正确
	    6.单击【sign  up】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    4、弹出一个“email  verification”的界面，在邮箱里收到验证码
	    6、邮箱注册成功并登陆
```
##### 用例2
```
* 用例标题：验证邮箱注册中“邮箱”的有无效性测试
* 前提条件： 1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.在“email”里输入错误的邮箱号，其它输入框填写正确
	    3.单击勾选框
	    4.单击【register】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    4、弹出一个“incorrect email address entered”的说明
```
##### 用例3
```
* 用例标题：验证邮箱注册中“被绑定过的邮箱”的无效性测试
* 前提条件： 1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.在“email”里输入已注册过的邮箱号，其它输入框填写正确
	    3.单击勾选框
	    4.单击【register】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    4、弹出一个“account has been  registered”的说明
```
##### 用例4
```
* 用例标题：验证邮箱注册中“隐私协议”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.在“email”里输入正确的邮箱号，其它输入框填写正确
	    3.单击【register】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
        3、弹出一个“you will have to accept   our terms and conditions as well as the privacy policy to use our services”的说明
```
##### 用例5
```
* 用例标题：验证邮箱注册中“邮箱验证码”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
         1.单击【log  in】
	     2.在“email”里输入正确的邮箱号，其它输入框填写正确
	     3.单击勾选框
	     4.单击【register】并单击【ok】
	     5.在“verification code”里输入错误的4位数邮箱验证码，其他都填写正确
	     6.单击【sign  up】
	     7.在“verification code”里输入错误的6位数邮箱验证码，其他都填写正确
	     8.单击【sign up】
	     9.在“verification code”里输入正确邮箱验证码，其他都填写正确
	     10.单击【sign up】
* 期望结果：
         1、弹出一个“邮箱注册”的界面
	     4、弹出一个“email  verification”的界面，在邮箱里收到验证码
	     6、弹出一个“please enter a valid verification number”的说明
	     8、弹出一个“verification code has expired please obtain a new one”的说明
	     10、邮箱注册成功，跳转到主页面
```
##### 用例6
```
* 用例标题：验证邮箱注册中“密码”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.在“email”里输入正确的邮箱号，其它输入框填写正确
	    3.单击勾选框
	    4.单击【register】并单击【ok】
	    5.在“verification code”里输入正确邮箱验证码
	    6.在“password”里输入空，在“confirm password”里输入weike
	    7.单击【sign  up】
	    8.在“password”和“confirm password”里输入正确的值
	    9.单击【sign up 】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    4、弹出一个“email  verification”的界面，在邮箱里收到验证码
	    7、弹出一个“please enter a vlid password”的说明
	    9、邮箱注册成功并登陆，跳转到主页面
```
##### 用例7
```
* 用例标题：验证邮箱注册中“确认密码”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.在“email”里输入正确的邮箱号，其它输入框填写正确
	    3.单击勾选框
	    4.单击【register】并单击【ok】
	    5.在“verification code”里输入正确邮箱验证码
	    6.在“password”里输入weikexiang521，在“confirm password”里输入weike
	    7.单击【sign  up】
	    8.在“password”里输入weike521，在“confirm password”里都输入空
	    9.单击【sign up】
	    10.在“password”和“confirm password”里输入正确的值
	    11.单击【sign up 】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    4、弹出一个“email  verification”的界面，在邮箱里收到验证码
	    8、弹出一个“password are inconsistent please re-enter”的说明
	    10、弹出一个“password are inconsistent please re-enter”的说明
	    11、邮箱注册成功并登陆，跳转到主页面
```
## 登录模块
### facebook登录
#### 手机登录
##### 用例1
```
* 用例标题：手机登录
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log in】
	    2.单击【continue  with  facebook】
	    3.在“邮箱或手机”里输入正确的手机号 
	    4.在“facebook 密码”里输入正确的密码 
	    5.单击【登录】
	    6.单击【继续】
* 期望结果：
        1、弹出一个“email 注册”的界面
	    2、跳转到“facebook登录”界面 
	    5、弹出一个“确认登录”的界面
	    6、成功登录并跳转到vbike主页面
```
##### 用例2
```
* 用例标题：手机忘记密码
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log in】
	    2.单击【continue  with  facebook】
	    3.单击【忘记密码】
	    4.在“邮箱或手机”里输入正确的手机号
	    5.单击【搜索】
	    6.在“facebook 验证码”里输入正确的短信验证码
	    7.单击【继续】
	    8.在“输入新密码”里输入新密码 
	    9.单击【继续】
	    10.单击【继续】
	    11.单击【确认】
* 期望结果：
        1、弹出一个“email 注册”的界面
	    2、跳转到“facebook登录”界面
	    3、弹出一个“facebook”的界面 
	    5、弹出一个“facebook  验证码”的界面，在手机里收到短信验证码 
	    7、弹出一个”新建密码“的界面 
	    9、弹出一个”密码已更改“的界面
	    10、弹出一个”一键登录“的界面
	    11、登录成功
```
#### 邮箱登录
##### 用例1
```
* 用例标题：邮箱登录
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log in】
	    2.单击【continue  with  facebook】
	    3.在“邮箱或手机”里输入正确的邮箱号
	    4.在“facebook 密码”里输入正确的密码
	    5.单击【登录】
	    6.单击【继续】
* 期望结果：
        1、弹出一个“email 注册”的界面
	    2、跳转到“facebook登录”界面
	    5、弹出一个“确认登录”的界面
	    6、成功登录并跳转到vbike主页面
```
##### 用例2
```
* 用例标题：email忘记密码
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log in】
	    2.单击【continue  with  facebook】
	    3.单击【忘记密码】
	    4.在“邮箱或手机”里输入正确的邮箱号 
	    5.单击【搜索】
	    6.在“facebook 验证码”里输入正确的邮箱验证码
	    7.单击【继续】
	    8.在“输入新密码”里输入新密码
	    9.单击【继续】
	    10.单击【继续】
	    11.单击【确认】
* 期望结果：
        1、弹出一个“email 注册”的界面
	    2、跳转到“facebook登录”界面
	    3、弹出一个“facebook”的界面
	    5、弹出一个“facebook 验证码”的界面，在邮箱里收到验证码 
	    7、弹出一个”新建密码“的界面
	    9、弹出一个”密码已更改“的界面
	    10、弹出一个”一键登录“的界面
	    11、登录成功
```
### 本地登录
#### 手机登录
##### 用例1
```
* 用例标题：验证手机登录中“区号”的有效性测试 
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【mobile】
	    4.在“mobile”里选择自己国家的区号，输入正确的手机号
	    5.在“password”里输入正确的密码
	    6.单击【log in】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“手机登录”的界面
	    6、登录成功并跳转到vbike主页面
```
##### 用例2
```
* 用例标题： 验证手机登录中“区号”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【mobile】
	    4.在“mobile”里选择错误的国家区号，输入正确的手机号
	    5.在“password”里输入正确的密码
	    6.单击【log in】
	    7.在“mobile”里选择正确的国家区号，输入正确的手机号
	    8.在“password”里输入正确的密码
	    9.单击【log in】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“手机登录”的界面
	    6、弹出一个“incorrect username or password”的说明
	    9、登录成功并跳转到vbike主页面
```
##### 用例3
```
* 用例标题：验证手机登录中“手机号”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【mobile】
	    4.在“mobile”里选择正确的国家区号，输入错误的手机号
	    5.在“password”里输入正确的密码
	    6.单击【log in】
	    7.在“mobile”里选择正确的国家区号，手机号输入为空
	    8.在“password”里输入正确的密码
	    9.单击【log in】
	    10.在“mobile”里选择正确的国家区号，输入正确的手机号
	    11.在“password”里输入正确的密码
	    12.单击【log in】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“手机登录”的界面
	    6、弹出一个“incorrect username or password”的说明
	    9、弹出一个“enter your mobile number”的说明
	    12、登录成功并跳转到vbike主页面
```
#### 手机忘记密码
##### 用例1
```
* 用例标题：验证手机忘记密码中“区号”的有效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【mobile】
	    4.单击【forgot  your  password】
	    5.在“mobile”里选择自己国家的区号并填写正确的手机号
	    6.单击【request  verification  code】
	    7.在“verification code”里输入正确的短信验证码
	    8.在“password”里输入你要修改的密码
	    9.在“confirm password”里输入“同7”的密码
	    10.单击【submit】
* 期望结果：
         1、弹出一个“邮箱注册”的界面
	     2、弹出一个“邮箱登录”的界面
	     3、弹出一个“手机登录”的界面
	     4、弹出一个“forgotten password”的界面
	     6、弹出一个”verification code“的界面，在手机里收到短信验证码
	     10、密码修改成功并跳转到”邮箱登录“界面
```
##### 用例2
```
* 用例标题： 验证手机忘记密码中“区号”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【mobile】
	    4.单击【forgot  your  password】
	    5.在“mobile”里选择错误的国家区号，输入正确的手机号
	    6.单击【request  verification  code】
	    7.在“mobile”里选择正确的国家区号，输入正确的手机号
	    8.单击【request  verification  code】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“手机登录”的界面
	    4、弹出一个“forgotten password”的界面
	    6、弹出一个”cell number not yet registered“的说明
	    8、弹出一个”verification code“的界面，在手机里收到短信验证码
```
##### 用例3
```
* 用例标题：验证手机忘记密码中“手机号码”的无效性测试 
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【mobile】
	    4.单击【forgot  your  password】
	    5.在“mobile”里选择正确的国家区号，输入错误的手机号
	    6.单击【request  verification  code】
	    7.在“mobile”里选择正确的国家区号，手机号输入为空
	    8.单击【request  verification  code】
	    9.在“mobile”里选择正确的国家区号，输入正确的手机号
	    10.单击【request  verification  code】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“手机登录”的界面
	    4、弹出一个“forgotten password”的界面
	    6、弹出一个”cell number not yet registered“的说明
	    8、弹出一个“please enter your mode”
	    10、弹出一个”verification code“的界面，在手机里收到短信验证码
```
##### 用例4
```
* 用例标题： 验证手机忘记密码中“短信验证码”的无效性测试 
* 前提条件：1、打开vbike
* 测试步骤：
          1.单击【log  in】
	      2.单击【log  in】
	      3.单击【mobile】
	      4.单击【forgot  your  password】
	      5.在“mobile”里选择错误的国家区号，输入正确的手机号
	      6.单击【request  verification  code】
	      7.在“verification code”里输入错误的6位短信验证码，其它填写正确
	      8.单击【submit】
	      9.在“verification code”里短信验证码输入为空，其它填写正确
	      10.单击【submit】
	      11.在“verification code”里输入错误的10位短信验证码，其它填写正确
	      12.单击【submit】
* 期望结果：
         1、弹出一个“邮箱注册”的界面
	     2、弹出一个“邮箱登录”的界面
	     3、弹出一个“手机登录”的界面
	     4、弹出一个“forgotten password”的界面
	     6、弹出一个”verification code“的界面，在邮箱里收到验证码
	     8、弹出一个“verification code has expired please obtain a new one“的说明
	     10、弹出一个“please enter a valid verification number”的说明
	     12、弹出一个“please enter a valid verification number”的说明
```
#### 邮箱登录
##### 用例1
```
* 用例标题：验证邮箱登录中“邮箱”的有效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.在“email”里输入正确的邮箱号
	    4.在“password”里输入正确的密码
	    5.单击【log in】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    5、登录成功并跳转到vbike主页面
```
##### 用例2
```
* 用例标题：验证邮箱登录中“邮箱”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.在“email”里输入错误的邮箱号
	    4.在“password”里输入正确的密码
	    5.单击【log in】
	    6.在“email”里输入空
	    7.在“password”里输入正确的密码
	    8.单击【log in】
	    9.在“email”里输入正确的邮箱
	    10.在“password”里输入正确的密码
	    11.单击【log in】
* 期望结果：
         1、弹出一个“邮箱注册”的界面
	     2、弹出一个“邮箱登录”的界面
	     5、弹出一个“incorrect username or password”的说明
	     8、弹出一个“please enter  your email”的说明
	     11、登录成功并跳转到vbike主页面
```
##### 用例3
```
* 用例标题：验证邮箱登录中“密码”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.在“email”里输入正确的邮箱号
	    4.在“password”里输入错误的密码
	    5.单击【log in】
	    6.在“email”里输入正确的邮箱号
	    7.在“password”里输入空
	    8.单击【log in】
	    9.在“email”里输入正确的邮箱
	    10.在“password”里输入正确的密码
	    11.单击【log in】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    5、弹出一个“incorrect username or password”的说明
	    8、弹出一个“please enter  your password”的说明
	    11、登录成功并跳转到vbike主页面
```
#### 邮箱忘记密码
##### 用例1
```
* 用例标题： 验证email忘记密码中“邮箱”的有效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【forgot  your  password】
	    4.在“email”里输入正确的邮箱号
	    5.单击【request  verification  code】
	    6.在“verification code”里输入正确的邮箱验证码
	    7.在“password”里输入你要修改的密码
	    8.在“confirm password”里输入“同7”的密码
	    9.单击【submit】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“forgotten password”的界面
	    5、弹出一个”verification code“的界面，在邮箱里收到验证码
	    9、密码修改成功并跳转到”邮箱登录“界面
```
##### 用例2
```
* 用例标题：验证email忘记密码中“邮箱”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
         1.单击【log  in】
	     2.单击【log  in】
	     3.单击【forgot  your  password】
	     4.在“email”里输入错误的邮箱号
	     5.单击【request  verification  code】
	     6.在“email”里输入邮箱号为空
	     7.单击【request  verification  code】
	     8.在“email”里输入正确邮箱
	     9.单击【request  verification  code】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“forgotten password”的界面
	    5、弹出一个“email address not yet registered”的说明
	    7、弹出一个“please enter your email”的说明
	    9、弹出一个”verification code“的界面，在邮箱里收到验证码
```
##### 用例3
```
* 用例标题： 验证email忘记密码中“邮箱验证码”的无效性测试
* 前提条件：1、打开vbike
* 测试步骤：
        1.单击【log  in】
	    2.单击【log  in】
	    3.单击【forgot  your  password】
	    4.在“email”里输入正确的邮箱号
	    5.单击【request  verification  code】
	    6.在“verification code”里输入错误的6位邮箱验证码，其它填写正确
	    7.单击【submit】
	    8.在“verification code”里邮箱验证码输入为空，其它填写正确
	    9.单击【submit】
	    10.在“verification code”里输入错误的8位邮箱验证码，其它填写正确
	    11.单击【submit】
* 期望结果：
        1、弹出一个“邮箱注册”的界面
	    2、弹出一个“邮箱登录”的界面
	    3、弹出一个“forgotten password”的界面
	    5、弹出一个”verification code“的界面，在邮箱里收到验证码
	    7、弹出一个“verification code has expired please obtain a new one“的说明
	    9、弹出一个“please enter a valid verification number”的说明
	    11、弹出一个“please enter a valid verification number”的说明
```
## 支付模块
### 年会员充值
##### 用例1
```
* 用例标题：验证balance中“充值年会员”的有效性测试
* 前提条件：
         1、打开vbike
	     2、登录vbike
	     3、绑定一张信用卡
* 测试步骤：
         1.单击【设置】
	     2.单击【balance】
	     3.单击【subscribe a membership】
	     4.在“membership  subscription”里选择充值年会员
	     5.单击【pay】
	     6.在“cvv”里输入正确的信用卡核对值
	     7.单击【confirm】
* 期望结果：
         1、弹出一个“用户信息”界面
	     2、弹出一个“my wallet ”的界面
	     3、弹出一个“membership  subscription”的界面
	     5、出现一个“payment  confirmation”的弹出框
	     7、充值成功并跳转到“my  wallet”的界面，在expiry  date后的日期更你充值的日期刚好相差一年
* 备注： 信用卡只支持visa和master card这两种卡
```
##### 用例2
```
* 用例标题： 验证我的会员中“充值年会员”的有效性测试
* 前提条件：
         1、打开vbike
	     2、登录vbike
	     3、绑定一张信用卡
* 测试步骤：
        1.单击【设置】
	    2.单击【my membership】
	    3.单击【subscribe a membership】
	    4.在“membership  subscription”里选择充值年会员
	    5.单击【pay】
	    6.在“cvv”里输入正确的信用卡核对值
	    7.单击【confirm】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“my wallet ”的界面
	    3、弹出一个“membership  subscription”的界面
	    5、出现一个“payment  confirmation”的弹出框
	    7、充值成功并跳转到“my  wallet”的界面，在expiry  date后的日期更你充值的日期刚好相差一年
```
### 月会员充值
##### 用例1
```
* 用例标题：验证balance中“充值6月会员”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
* 测试步骤：
        1.单击【设置】
	    2.单击【balance】
	    3.单击【subscribe a membership】
	    4.在“membership  subscription”里选择充值6月会员
	    5.单击【pay】
	    6.在“cvv”里输入正确的信用卡核对值7.单击【confirm】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“my wallet ”的界面
	    3、弹出一个“membership  subscription”的界面
	    5、出现一个“payment  confirmation”的弹出框
	    7、充值成功并跳转到“my  wallet”的界面，在expiry  date后的日期更你充值的日期刚好相差6月
* 备注：信用卡只支持visa和master card这两种卡
```
##### 用例2
```
* 用例标题：验证我的会员中“充值6月会员”的有效性测试 
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
* 测试步骤：
         1.单击【设置】
	     2.单击【my membership】
	     3.单击【subscribe a membership】
	     4.在“membership  subscription”里选择充值6月会员
	     5.单击【pay】
	     6.在“cvv”里输入正确的信用卡核对值
	     7.单击【confirm】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“my wallet ”的界面
	    3、弹出一个“membership  subscription”的界面
	    5、出现一个“payment  confirmation”的弹出框
	    7、充值成功并跳转到“my  wallet”的界面，在expiry  date后的日期更你充值的日期刚好相差6月
```
##### 用例3
```
* 用例标题：验证我的会员中“充值1月会员”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
* 测试步骤：
         1.单击【设置】
	     2.单击【my membership】
	     3.单击【subscribe a membership】
	     4.在“membership  subscription”里选择充值1会月员
	     5.单击【pay】
	     6.在“cvv”里输入正确的信用卡核对值
	     7.单击【confirm】
* 期望结果：
         1、弹出一个“用户信息”界面
	     2、弹出一个“my wallet ”的界面
	     3、弹出一个“membership  subscription”的界面
	     5、出现一个“payment  confirmation”的弹出框
	     7、充值成功并跳转到“my  wallet”的界面，在expiry  date后的日期更你充值的日期刚好相差1月 
```
##### 用例4
```
* 用例标题：验证balance中“充值1月会员”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
* 测试步骤：
         1.单击【设置】
	     .单击【balance】
	     3.单击【subscribe a membership】
	     4.在“membership  subscription”里选择充值1月会员
	     5.单击【pay】
	     6.在“cvv”里输入正确的信用卡核对值
	     7.单击【confirm】 
* 期望结果：
         1、弹出一个“用户信息”界面
	     2、弹出一个“my wallet ”的界面
	     3、弹出一个“membership  subscription”的界面
	     5、出现一个“payment  confirmation”的弹出框
	     7、充值成功并跳转到“my  wallet”的界面，在expiry  date后的日期更你充值的日期刚好相差1月
* 备注：信用卡只支持visa和master card这两种卡
```
### 余额充值
##### 用例1
```
* 用例标题：验证balance中“充值余额”的有效性测试
* 前提条件：
         1、打开vbike
	     2、登录vbike
	     3、绑定一张信用卡
* 测试步骤：
        1.单击【设置】
	    2.单击【my membership】
	    3.单击【subscribe a membership】
	    4.在“additional crefit”里选择充值的金额
	    5.单击【pay】
	    6.在“cvv”里输入正确的信用卡核对值
	    7.单击【confirm】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“my wallet ”的界面
	    3、弹出一个“add credit”的界面
	    5、出现一个“payment  confirmation”的弹出框
	    7、充值成功并跳转到“my  wallet”的界面，在这个界面可以在“balance”下面看到余额增加了
```
## 骑行模块
### 开锁
##### 用例1
```
* 用例标题：验证开锁中”扫码开锁“的有效性测试 
* 前提条件：
         1、打开vbike
	     2、登录vbike
	     3、绑定一张信用卡
	     4、余额里必须有10
* 测试步骤：
        1.单击【unlock bike】
	    2.单击【允许】
	    3.单击【unlock bike】
	    4.扫描正确的二维码，进行开锁
* 期望结果：
        1、出现一个“vbike应用，想要打开蓝牙”的弹出框
	    2、弹出框消失，手机蓝牙自动打开
	    3、弹出一个“scan QR code”的界面
	    4、弹出一个“开锁时间”的界面，开锁成功跳转到主页面并且主页会显示骑行信息
* 备注： 在开锁时必须要添加信用卡，而且余额必须大于等于每次骑行的金额骑行的支付方式为余额支付
```
##### 用例2
```
* 用例标题：验证开锁中”扫码开锁“的无效性测试
* 前提条件：
         1、打开vbike
	     2、登录vbike
	     3、绑定一张信用卡
	     4、余额里必须有10 
* 测试步骤：
        1.单击【unlock bike】
	    2.单击【允许】
	    3.单击【unlock bike】
	    4.扫描错误的二维码，进行开锁
	    5.单击【ok】
* 期望结果：
        1、出现一个“vbike应用，想要打开蓝牙”的弹出框
	    2、弹出框消失，手机蓝牙自动打开
	    3、弹出一个“scan QR code”的界面
	    4、弹出一个“开锁时间”的界面，弹出一个“this is temporarily  out of order”的说明
	    5.开锁失败，返回主页面
```
##### 用例3
```
* 用例标题：验证开锁中“手动开锁”的有效性测试
* 前提条件：
          1、打开vbike
	      2、登录vbike
	      3、绑定一张信用卡
	      4、余额里必须有10
* 测试步骤：
        1.单击【unlock bike】
	    2.单击【允许】
	    3.单击【unlock bike】
	    4.单击【manually enter yobike no】
	    5.在输入框中输入正确车牌号
	    6.单击【confirm】
* 期望结果：
        1、出现一个“vbike应用，想要打开蓝牙”的弹出框
	    2、弹出框消失，手机蓝牙自动打开
	    3、弹出一个“scan QR code”的界面
	    4、弹出一个“”的界面
	    6、弹出一个“开锁时间”的界面，开锁成功跳转到主页面并且主页会显示骑行信息
```
##### 用例4
```
* 用例标题： 验证开锁中“手动开锁”的无效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
	    4、余额里必须有10
* 测试步骤：
        1.单击【unlock bike】
	    2.单击【允许】
	    3.单击【unlock bike】
	    4.单击【manually enter yobike no】
	    5.在输入框中输入错误车牌号
	    6.单击【confirm】
	    7.单击【ok】 
* 期望结果：
        1、出现一个“vbike应用，想要打开蓝牙”的弹出框
	    2、弹出框消失，手机蓝牙自动打开
	    3、弹出一个“scan QR code”的界面
	    4、弹出一个“”的界面
	    6、弹出一个“开锁时间”的界面，弹出一个“this is temporarily  out of order”的说明
	    7.开锁失败，返回主页面
```
##### 用例5
```
* 用例标题：验证开锁中“手电筒”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
	    4、余额里必须有10
* 测试步骤：
        1.单击【unlock bike】
	    2.单击【允许】
	    3.单击【unlock bike】
	    4.单击【llluminate qr code】
* 期望结果：
        1、出现一个“vbike应用，想要打开蓝牙”的弹出框
	    2、弹出框消失，手机蓝牙自动打开
	    3、弹出一个“scan QR code”的界面
	    4、手机自带手电筒自动打开
```
##### 用例6
```
* 用例标题： 验证开锁中“再次开锁”的无效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
	    4、余额里必须有10
	    5、扫码开锁，骑行1分钟
	    6、结束订单
* 测试步骤：
        1.在结束订单的一分钟内，单击【unlock bike】
	    2.单击【允许】
	    3.单击【unlock bike】
	    4.扫描正确的二维码，进行开锁
* 期望结果：
        1、出现一个“vbike应用，想要打开蓝牙”的弹出框
	    2、弹出框消失，手机蓝牙自动打开
	    3、弹出一个“scan QR code”的界面
	    4、弹出一个“开锁时间”的界面，然后出现一个“please wait a minute  while this bike communicates with  our server”的说明
* 备注：在订单结束一分钟内，不能再次开锁 
```
### 关锁
##### 用例1
```
* 用例标题：验证关锁中”结束订单“的有效性 
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
	    4、余额里必须有10
	    5、扫码开锁，骑行5分钟
* 测试步骤：
         1.手动将共享单车的锁关闭
	     2.单击【end journey】
	     3.单击【yes i have】
	     4.单击【i unnderstand】
* 期望结果：
        2、弹出一个“have you physically  locked up this bike”的界面
	    3、成功结束订单，并弹出一个“important ！before you Go”的界面
	    4、出现一个“journey completed”的界面，里面记录了自己的消费情况
```
##### 用例2
```
* 用例标题：验证关锁中”结束订单“的无效性
* 前提条件：
         1、打开vbike
	     2、登录vbike
	     3、绑定一张信用卡
	     4、余额里必须有10
	     5、扫码开锁，骑行5分钟
* 测试步骤：
        1.单击【end journey】
	    2.单击【yes i have 】
	    3.单击【ok】
* 期望结果：
        1、弹出一个“have you physically  locked up this bike”的界面
	    2、弹出一个“have you not   locked up your bike yet”的界面
	    3、跳转到主页面，结束订单失败
```
## 用户模块
### 个人信息
##### 用例1
```
* 用例标题：验证用户信息中“拍照更换头像”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
         1.单击【个人中心】  在vbike主页的左上角
	     2.单击【用户头像】
	     3.单击【profile photo】
	     4.单击【take a photo】
	     5.单击【允许】
	     6.进行拍照
	     7.单击【√】
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“personal details”的界面
	    3、弹出一个“拍照、选择照片、取消”的选择框
	    4、出现一个“是否允许vbike访问您设备上的照片、媒体内容和文件”弹出框
	    5、跳转到“照相机”的界面
	    7、成功更换头像，跳转到“personal details”界面
```
##### 用例2
```
* 用例标题：验证用户信息中“选择照片更换头像”的有效性测试 
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【个人中心】  在vbike主页的左上角
	    2.单击【用户头像】
	    3.单击【profile photo】
	    4.单击【select from photo  stream】
	    5.单击【相册】
	    6.选择照片进行单击
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“personal details”的界面
	    3、弹出一个“拍照、选择照片、取消”的选择框
	    4、出现一个“选择使用的应用”的弹出框
	    5、跳转到“照片管理”的界面
	    7、成功更换头像，跳转到“personal details”界面
```
##### 用例3
```
* 用例标题：验证用户信息中“取消更换头像”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【个人中心】  在vbike主页的左上角
	    2.单击【用户头像】
	    3.单击【profile photo】
	    4.单击【cancel】
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“personal details”的界面
	    3、弹出一个“拍照、选择照片、取消”的选择框
	    4、退出选择框
```
##### 用例4
```
* 用例标题：验证用户信息中“修改用户名”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【个人中心】  在vbike主页的左上角
	    2.单击【用户头像】
	    3.单击【username】
	    4.在输入框中输入你要修改的用户名
	    5.单击【save 】
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“personal details”的界面
	    3、弹出一个“username”的界面
	    5.、修改成功，跳转到“personal details”界面
```
##### 用例5
```
* 用例标题：验证用户信息中“修改姓名”的有效性测试 
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
         1.单击【个人中心】  在vbike主页的左上角
	     2.单击【用户头像】
	     3.单击【full name】
	     4.在输入框中输入你要修改的姓名
	     5.单击【save】
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“personal details”的界面
	    3、弹出一个“full name”的界面
	    5.、修改成功，跳转到“personal details”界面
```
##### 用例6
```
* 用例标题： 验证用户信息中“修改出生日期”的有效性测试
* 前提条件：
         1、打开vbike
	     2、登录vbike
* 测试步骤：
        1.单击【个人中心】  在vbike主页的左上角
	    2.单击【用户头像】
	    3.单击【birthday date】
	    4.在选择框里选择自己的出生日期
	    5.单击【done】
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“personal details”的界面
	    3、出现一个“选择日期”弹出框
	    5.、修改成功，跳转到“personal details”界面
```
##### 用例7
```
* 用例标题： 验证用户信息中“修改性别”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【个人中心】  在vbike主页的左上角
	    2.单击【用户头像】
	    3.单击【gender】
	    4.在选择框里选择自己的性别，进行单击
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“personal details”的界面
	    3、出现一个“选择性别”弹出框
	    4.、修改成功，跳转到“personal details”界面
```
##### 用例8
```
* 用例标题：验证用户信息中“取消修改性别”的有效性测试 
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【个人中心】  在vbike主页的左上角
	    2.单击【用户头像】
	    3.单击【gender】
	    4.单击【cancel】
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“personal details”的界面
	    3、出现一个“选择性别”弹出框
	    4.退出弹出框
```
#### 重置密码
##### 用例1
```
* 用例标题：验证用户信息“邮箱登录时重置密码”的有效性测试
* 前提条件： 
        1、打开vbike
	    2、本地邮箱号登录vbike
* 测试步骤： 
         1.单击【个人中心】  在vbike主页的左上角
	     2.单击【用户头像】
	     3.单击【reset password】
	     4.单击【reset】
	     5.在“verification code”里输入验证码
	     6.在“password”和“confirm password”里输入修改的密码
	     7.单击【submit 】
* 期望结果：
           1、弹出一个“vbike 用户信息”的界面
	       2、弹出一个“personal details”的界面
	       3、弹出一个“是否重置密码“的弹出框
	       4、弹出一个“forgotten password”的界面 ，在自己邮箱里收到验证码 
	       7、密码成功重置，跳转到“user registration”界面，需要重新登录
```
##### 用例2
```
* 用例标题： 验证用户信息“邮箱登录时重置密码”的无效性测试
* 前提条件：
         1、打开vbike
	     2、本地邮箱号登录vbike
* 测试步骤：
         1.单击【个人中心】  在vbike主页的左上角
	     2.单击【用户头像】
	     3.单击【reset password】
	     4.单击【reset】
	     5.在“verification code”里输入错误的4位数邮箱验证码，其他都填写正确
	     6.单击【submit 】
	     7.在“verification code”里输入错误的6位数邮箱验证码，其他都填写正确
	     8.单击【submit 】
	     9.在“verification code”里输入验证码
	     10.在“password”和“confirm password”里输入修改的密码
	     11.单击【submit 】
* 期望结果：
          1、弹出一个“vbike 用户信息”的界面
	      2、弹出一个“personal details”的界面
	      3、弹出一个“是否重置密码“的弹出框
	      4、弹出一个“forgotten password”的界面 ，在自己邮箱里收到验证码
	      6、弹出一个“please enter a valid verification number”的说明
	      8、弹出一个“verification code has expired please obtain a new one”的说明
	      11、密码成功重置，跳转到“user registration”界面，需要重新登录
```
##### 用例3
```
* 用例标题：验证用户信息中“手机登录时重置密码”的有效性测试
* 前提条件：
        1、打开vbike
	    2、手机号登录vbike
* 测试步骤：
        1.单击【个人中心】  在vbike主页的左上角
	    2.单击【用户头像】
	    3.单击【reset password】
	    4.单击【reset】
	    5.在“verification code”里输入验证码
	    6.在“password”和“confirm password”里输入修改的密码
	    7.单击【submit 】
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“personal details”的界面
	    3、弹出一个“是否重置密码“的弹出框
	    4、弹出一个“forgotten password”的界面 ，在自己手机短信里收到验证码
	    7、密码成功重置，跳转到“user registration”界面，需要重新登录
```
##### 用例4
```
* 用例标题：验证用户信息“手机登录时重置密码”的无效性测试
* 前提条件：
        1、打开vbike
	    2、本地手机号登录vbike
* 测试步骤：
        1.单击【个人中心】  在vbike主页的左上角
	    2.单击【用户头像】
	    3.单击【reset password】
	    4.单击【reset】
	    5.在“verification  code”里输入错误的4位数短信验证码，其它都填写正确
	    6.单击【sign up】
	    7.在“mobile  verification”里输入错误的6位数短信验证码，其它都填写正确
	    8.单击【sign up】
	    9.在“mobile  verification”里输入正确的短信验证码，其它都填写正确
	    10.单击【sign up】
* 期望结果：
         1、弹出一个“vbike 用户信息”的界面
	     2、弹出一个“personal details”的界面
	     3、弹出一个“是否重置密码“的弹出框
	     4、弹出一个“forgotten password”的界面 ，在自己手机短信里收到验证码
	     6、弹出一个“please enter a valid verification number”的说明
	     8、弹出一个“verification code has expired please obtain a new one”的说明
	     10、密码成功重置，跳转到“user registration”界面，需要重新登录
```
#### 退出登录
##### 用例1
```
* 用例标题：验证用户信息中“退出登录”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
         1.单击【个人中心】  在vbike主页的左上角
	     2.单击【用户头像】
	     3.单击【sing  out 】
	     4.单击【ok 】
	     5.单击【ok】
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“personal details”的界面
	    3、弹出一个“are your sure  you want to logout”的界面
	    4、弹出一个“logout”的界面
	    5、退出登录成功，跳转到vbike主页面
```
## 查询模块
### 积分查询
##### 用例1
```
* 用例标题：验证我的积分中“查看积分记录”的正确性性测试
* 前提条件：
        1、打开vbike
	    2、注册并登录vbike
* 测试步骤：
         1.单击【设置】
	     2.单击【my vpoints】
	     3.单击【view more records】
	     4.验证积分记录是否正确
* 期望结果：
         1、弹出一个“用户信息”界面
	     2、弹出一个“my voints ”的界面
	     3、弹出一个“显示积分信息”的界面，里面记录的获取积分的时间和途径，并且会有一个注册奖励20的积分记录
	     4、积分记录正确
```
### 骑行记录
##### 用例1
```
* 用例标题：验证用户信息中“查看骑行记录”的有效性 
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
         1.单击【设置】
* 期望结果：
        1、弹出一个“用户信息”的界面，并且会有一记录用户骑行的米数、碳排放、卡路里
```
##### 用例2
```
* 用例标题： 验证骑行记录中“查看骑行记录”的正确性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
	    4、充值会员
	    5、充值余额50
	    6、扫码开锁
	    7、骑行5分钟后结束订单
* 测试步骤：
        1.单击【设置】
	    2.单击【my vpoints】
	    3.单击【view more records】
	    4.验证骑行记录是否正确
* 期望结果：
           1、弹出一个“用户信息”界面
	       2、弹出一个“my journeys ”的界面
	       3、弹出一个“显示骑行信息”的界面，里面记录的骑行的时间、扣除的金额、车辆ID、骑行当天的日期。
	       4、骑行记录正确
```
### 余额查询
##### 用例1
```
* 用例标题： 验证balance中“查看余额”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
          1.单击【个人中心】  在vbike主页的左上角
	      2.单击【balance】
* 期望结果：
          1、弹出一个“vbike 用户信息”的界面
	      2、弹出一个“my wallet “的界面，在界面的上方“balance：”下面显示这个账户的余额
```
##### 用例2
```
* 用例标题： 验证我的会员中“查看余额”的正确性测试 
* 前提条件：
         1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
	    4、充值余额50
* 测试步骤：
        1.单击【设置】
	    2.单击【my  membership】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“my wallet ”的界面，在这个界面可以在“balance”下面看到余额为50
```
### 会员查询
##### 用例1
```
* 用例标题：验证balance中“查看会员”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【个人中心】  在vbike主页的左上角
	    2.单击【balance】
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“my wallet “的界面，在界面“current  membership：”  下面会显示会员到期的时间
```
##### 用例2
```
* 用例标题： 验证我的会员中“查看会员日期”的正确性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
	    4、充值会员，充值时间为1997-09-25 
* 测试步骤：
        1.单击【设置】
	    2.单击【my  membership】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“my wallet ”的界面，在expiry  date后的日期就是你会员的时间,会员时间显示1998-09-25
```
##### 用例3
```
* 用例标题： 验证我的会员中“查看充值记录”的正确性性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
	    3、绑定一张信用卡
	    4、充值会员
	    5、充值余额50
* 测试步骤：
        1.单击【设置】
	    2.单击【my membership】
	    3.单击【details】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“my wallet ”的界面
	    3、弹出一个“details”的界面，里面记录的充值余额和会员的时间以金额，并且会有一条充值50的记录
```
## 信用卡模块
### 添加信用卡
##### 用例1
```
* 用例标题：验证绑定信用卡中“卡号”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike 
* 测试步骤：
          1.单击【add your debit/credit card】
	      2.在“card  number”里输入正确的卡号,其它都填写正确
	      3.单击【add  credit  card】
* 期望结果：
        1、弹出一个“add  credit card” 的界面
	    3、添加成功并跳转到主页面
* 备注： 信用卡只支持visa和master card这两种卡
```
##### 用例2
```
* 用例标题： 验证绑定信用卡中“卡号”的无效性测试
* 前提条件：
         1、打开vbike
	     2、登录vbike
* 测试步骤：
         1.单击【add your debit/credit card】
	     2.在“card  number”里输入错误16位数的卡号,其它都填写正确
	     3.单击【add  credit  card】
	     4.在“card  number”里输入卡号为空,其它都填写正确
	     5.单击【add credit card】
	     6.在“card  number”里输入错误10位数的卡号,其它都填写正确
	     7.单击【add  credit  card】
	     8.在“card  number”里输入正确的卡号,其它都填写正确
	     9.单击【add  credit  card】
* 期望结果：
        1、弹出一个“add  credit card” 的界面
	    3、弹出一个“the card number verification digit is invalid”的说明
	    5、弹出一个“card number is required ,card number is required”的说明
	    7、弹出一个“card number length is invalid”的说明
	    9、添加成功并跳转到主页面
* 备注： 信用卡只支持visa和master card这两种卡
```
##### 用例3
```
* 用例标题： 验证绑定信用卡中“cvv”的无效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【add your debit/credit card】
	    2.在“cvv”里输入错误3位数的,其它都填写正确
	    3.单击【add  credit  card】
	    4.在“cvv”里输入错误4位数的,其它都填写正确
	    5.单击【add  credit  card】
	    6.在“cvv”里输入cw为空,其它都填写正确
	    7.单击【add credit card】
	    8.在“cvv”里输入正确的卡号,其它都填写正确
	    9.单击【add  credit  card】
* 期望结果：
        1、弹出一个“add  credit card” 的界面
	    3、弹出一个“you  card was declined”的说明
	    5、弹出一个“your card's security code is invalid”的说明
	    7、弹出一个“incorrect credit card  information entered”
	    9、添加成功并跳转到主页面
* 备注： 信用卡只支持visa和master card这两种卡
```
##### 用例4
```
* 用例标题： 验证绑定信用卡中“用户名”的无效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【add  credit  card】
	    2.在“cardholder name”里输入为空,其它都填写正确
	    3.单击【add credit card】
	    4.在“cardholder name”里输入错误的用户名,其它都填写正确
	    5.单击【add  credit  card】
	    6.在“cardholder name”里输入正确的用户名,其它都填写正确
	    7.单击【add  credit  card】 
* 期望结果：
        1、弹出一个“add  credit card” 的界面
	    3、添加成功并跳转到主页面5、添加成功并跳转到主页面
	    7、添加成功并跳转到主页面
* 备注： 信用卡只支持visa和master card这两种卡
```
##### 用例5
```
* 用例标题： 验证绑定信用卡中“日期”的无效性测试
* 前提条件：
         1、打开vbike
	     2、登录vbike
* 测试步骤： 
        1.单击【add your debit/credit card】
	    2.在“expiry date”里选择错误的日期,其它都填写正确
	    3.单击【add  credit  card】
	    4.在“expiry date”里输入为空,其它都填写正确
	    5.单击【add credit card】
	    6.在“expiry date”里选择正确的日期,其它都填写正确
	    7.单击【add  credit  card】
* 期望结果：
        1、弹出一个“add  credit card” 的界面
	    3、弹出一个“you  card has expired”的说明
	    5、无法单击【add credit card】
	    7、添加成功并跳转到主页面
* 备注： 信用卡只支持visa和master card这两种卡
```
##### 用例6
```
* 用例标题：验证balance中“添加信用卡”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【个人中心】  在vbike主页的左上角
	    2.单击【balance】
	    3.单击【add credit 】
	    4.单击【ok】
	    5.单击【add a new card 】
	    6.在“card number” 里输入信用卡号，其它都填写正确
	    7.单击【add credit  card】
* 期望结果：
        1、弹出一个“vbike 用户信息”的界面
	    2、弹出一个“my wallet “的界面
	    3、弹出一个”you have not  yet registered your payment method ，would you like to register now“的弹出框 
	    4、弹出一个”payment  methods“  的界面
	    5、弹出一个”add  credit  card “的界面
	    7、成功添加信用卡
```
##### 用例7
```
* 用例标题：验证我的会员中“添加信用卡”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
         1.单击【个人中心】  在vbike主页的左上角
	     2.单击【my membership】
	     3.单击【add credit 】
	     4.单击【ok】
	     5.单击【add a new card 】
	     6.在“card number” 里输入信用卡号，其它都填写正确
	     7.单击【add credit  card】 
* 期望结果：
          1、弹出一个“vbike 用户信息”的界面
	      2、弹出一个“my wallet “的界面
	      3、弹出一个”you have not  yet registered your payment method ，would you like to register now“的弹出框  
	      4、弹出一个”payment  methods“  的界面
	      5、弹出一个”add  credit  card “的界面 
	      7、成功添加信用卡
```
##### 用例8
```
* 用例标题：验证付款方式中“添加信用卡”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤： 
        1.单击【设置】
	    2.单击【payment  methods】
	    3.单击【+add  a new card】
	    4.在“card number”里输入正确的卡号，其它都填写正确
	    5.单击【add  credit card】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“payment methods ”界面
	    3、弹出一个“add credit card”的界面
	    5、成功添加信用卡
```
### 更换信用卡
##### 用例1
```
* 用例标题：验证付款方式中“移除信用卡”的有效性测试
* 前提条件： 
        1、打开vbike
	    2、登录vbike
* 测试步骤： 
         1.单击【设置】
	     2.单击【payment  methods】
	     3.单击【卡】
	     4.单击【remove credit card】
	     5.单击【ok】
* 期望结果：
         1、弹出一个“用户信息”界面
	     2、弹出一个“payment methods ”界面
	     3、出现一个“删除卡 、更换、取消”的弹出框
	     4、出现一个“你是否要删除卡”的说明
	     5、出现一个“请与我们的客户服务联系，以删除信用卡”的说明
```
### 删除信用卡
##### 用例1
```
* 用例标题： 验证付款方式中“更换信用卡”的有效性测试 
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【设置】
	    2.单击【payment  methods】
	    3.单击【卡】
	    4.单击【replace card】
	    5.在“card number”里输入正确的卡号，其它都填写正确
	    6.单击【replace card】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“payment methods ”界面
	    3、出现一个“删除卡 、更换、取消”的弹出框
	    4、弹出一个“replace card”的界面
	    6、更换成功
```
## 地图模块
### 刷新
##### 用例1
```
* 用例标题： 验证地图中“刷新”的有效性测试
* 前提条件：1、打开vbike
* 测试步骤：1.单击【刷新】
* 期望结果：1、可以在vbike主页面上刷新地图，并且你滑动地图时有地图位置没有显示它会自动刷新
```
### 定位
##### 用例1
```
* 用例标题： 验证地图中“定位”的有效性测试 
* 前提条件：1、打开vbike
* 测试步骤：1.单击【定位】
* 期望结果： 1、在vbike主页面上就会出现自己所在位置的地图
```
### 搜索
##### 用例1
```
* 用例标题：验证地图中“搜索”的有效性测试
* 前提条件：1、打开vbike
* 测试步骤： 
        1.单击【搜索】 在主页的右上角
	    2.在“搜索框”里输入上海
	    3.单击【cancel】
	    4.选择具体的地点进行单机
* 期望结果：
        1.弹出一个“搜索”的界面
	    3.出现一些带有“上海”的地区
	    4.跳转到主页面并且主页面出现该地区的地图
```
### 帮助
##### 用例1
```
* 用例标题： 验证地图中“帮助”的有效性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
         1.单击【?】
	     2.翻至最后一页
	     3.单击【start】
* 期望结果：
        1、弹出一个“vbike 使用说明”
	    2、会有6页来介绍如何使用vbike
	    3、退出，跳转到主页面
```
### 工具
##### 用例1
```
* 用例标题： 验证工具中“lock issue”的有效性测试
* 前提条件：
         1、打开vbike
	     2、登录vbike
* 测试步骤：
        1.单击【工具】  vbike主页面右下角第一个
	    2.单击【lock issue】
	    3.单击“扫码”的图标
	    4.将扫码框对准锁的二维码进行扫描
	    5.在“lock issue type‘里选择报修类型
	    6.单击”照相框“图标
	    7.对共享单车出现问题的地方进行拍照
	    8.单击【√】
	    9.单击【submit】
* 期望结果：
        1、出现一个“customer service”的弹出框
	    2、弹出一个“lock issue”的界面
	    3、弹出一个“scan QR code”的界面
	    4、跳转到“lock issue”的界面
	    6、跳转到”照相“的界面
	    8、照片上传成功
	    9、成功报修，并跳转到主页面
```
##### 用例2
```
* 用例标题： 验证工具中“broken bike”的有效性测试
* 前提条件：
         1、打开vbike
	     2、登录vbike 
* 测试步骤： 
        1.单击【工具】  vbike主页面右下角第一个
	    2.单击【broken bike】
	    3.单击“扫码”的图标
	    4.将扫码框对准锁的二维码进行扫描
	    5.在“lock‘里选择报修类型
	    6.单击”照相框“图标
	    7.对共享单车出现问题的地方进行拍照
	    8.单击【√】
	    9.在“any comment ”里添加自己的评论
	    10.单击【submit】
* 期望结果： 
        1、出现一个“customer service”的弹出框
	    2、弹出一个“broken bike”的界面
	    3、弹出一个“scan QR code”的界面
	    4、跳转到“lock issue”的界面
	    6、跳转到”照相“的界面
	    8、照片上传成功
	    10、成功报修，并跳转到主页面
```
##### 用例3
```
* 用例标题：验证工具中“parking violation”的有效性测试
* 前提条件：
         1、打开vbike
	     2、登录vbike
* 测试步骤：
         1.单击【工具】  vbike主页面右下角第一个
	     2.单击【parking violation】
	     3.单击“扫码”的图标
	     4.将扫码框对准锁的二维码进行扫描
	     5.在“lock issue type‘里选择违规停车的类型
	     6.单击”照相框“图标
	     7.对共享单车出现问题的地方进行拍照
	     8.单击【√】
	     9.在“any comment ”里添加自己的评论
	     10.单击【submit】
* 期望结果：
         1、出现一个“customer service”的弹出框
	     2、弹出一个“parking violation”的界面
	     3、弹出一个“scan QR code”的界面
	     4、跳转到“lock issue”的界面
	     6、跳转到”照相“的界面
	     8、照片上传成功
	     10、成功报修，并跳转到主页面
```
##### 用例4
```
* 用例标题： 验证工具中“contact customer service”的有效性测试 
* 前提条件：
         1、打开vbike
	     2、登录vbike
* 测试步骤：
         1.单击【工具】  vbike主页面右下角第一个
	     2.单击【contact customer service】3.对客服进行联系
* 期望结果：
         1、出现一个“customer service”的弹出框
	     2、跳转到“手机通话”的界面，并且显示客服电话3、可以对客服进行询问
```
##### 用例5
```
* 用例标题： 验证工具中“other issue”的有效性测试 
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【工具】  vbike主页面右下角第一个
	    2.单击【other issue】
* 期望结果：
        1、出现一个“customer service”的弹出框
	    2、弹出一个“my tickets”的界面，并且里面记录了自己报修过的车辆
```
## 其它
##### 用例1
```
* 用例标题： 验证邀请朋友中“邀请朋友”的有效性测试 
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【设置】
	    2.单击【invite friends to get rewaeds】
	    3.单击【invite  friends】
	    4.单击【qq】
	    5.选择分享的好友尽心单击
	    6.单击【发送】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“invite a friend”的界面
	    3、弹出一个“分享方式”的选项框
	    4、跳转到“qq好友”界面
	    5、出现一个“发送给”的弹出框
	    6、发送给好友一个连接 
* 备注：
        1、在“invite a friend”里面有对于邀请好友的奖励说明
	    2、发给好友的连接可以点击打开，它会出现一个“vbike”界面进行认证
```
##### 用例2
```
* 用例标题： 验证骑行记录中“查看交易与公告记录”有效性测试 
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
        1.单击【设置】
	    2.单击【deals &  qnnouncements】
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“my news ”的界面,在这里可以查看交易与公告的记录
```
##### 用例3
```
* 用例标题：验证设置中“条款和条件”的正确性测试  
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤： 
         1.单击【设置】
	     2.单击【settings】
	     3.单击【terms & conditions】
	     4.验证条款与条件是否与需求文档上的一致
* 期望结果：
        1、弹出一个“用户信息”界面
	    2、弹出一个“setup ”的界面
	    3、弹出一个“vbike terms & conditions”的界面
	    4、条款与条件与需求文档上的一致
```
##### 用例4
```
* 用例标题： 验证设置中“隐私政策”的正确性测试
* 前提条件：
        1、打开vbike
	    2、登录vbike
* 测试步骤：
> 1.单击【设置】
> 2.单击【settings】
> 3.单击【privacy  policy】
> 4.验证隐私政策是否与需求文档上的一致
* 期望结果：
            1、弹出一个“用户信息”界面
	    2、弹出一个“setup ”的界面
	    3、弹出一个“vbike terms & conditions”的界面
	    4、隐私政策需求文档上的一致
```
##### 用例5
```
* 用例标题：验证设置中“帮助”的有效性性测试
* 前提条件：
            1、打开vbike
	    2、登录vbike
* 测试步骤：
            1.单击【设置】
	    2.单击【settings】
	    3.单击【help】
	    4.单击【＋】
	    5.在“description”里写出自己骑行过程遇到的问题
	    6.单击【›】
* 期望结果：
            1、弹出一个“用户信息”界面
	    2、弹出一个“setup ”的界面
	    3、弹出一个“my tickets”的界面，里面记录的有骑行过程中遇到的一些常见问题和使用者自己遇到的问题
	    4、弹出一个“contact us ”的界面
	    6、成功客服提交自己的问题，并跳转到“my tickets”界面
```