# SMTP与IMAP的服务类

## SMTP简述
SMTP是一种提供可靠且有效的电子邮件传输的协议。SMTP是建立在FTP文件传输服务上的一种邮件服务，主要用于系统之间的邮件信息传递，并提供有关来信的通知。SMTP独立于特定的传输子系统，且只需要可靠有序的数据流信道支持，SMTP的重要特性之一是其能跨越网络传输邮件，即“SMTP邮件中继”。使用SMTP，可实现相同网络处理进程之间的邮件传输，也可通过中继器或网关实现某处理进程与其他网络之间的邮件传输。

关于SMTP的更多详细内容，请查看[《SMTP百度百科》](https://baike.baidu.com/item/SMTP)

## SMTP服务类
使用EmailKit发送邮件前需要通过相关的方法获取一个SMTPService对象，代码如下：
```java
//通过EmailKit.Config对象来获取SMTPService对象的方法
SMTPService service = EmailKit.useSMTPService(config);

//若已使用全局配置参数，可以通过下列代码获取SMTPService对象
SMTPService service = EmailKit.useSMTPService();
```
## IMAP简述
IMAP（Internet Mail Access Protocol）以前称作交互邮件访问协议（Interactive Mail Access Protocol），是一个应用层协议。IMAP是斯坦福大学在1986年开发的一种邮件获取协议。它的主要作用是邮件客户端可以通过这种协议从邮件服务器上获取邮件的信息，下载邮件等。当前的权威定义是RFC3501。IMAP协议运行在TCP/IP协议之上，使用的端口是143。它与POP3协议的主要区别是用户可以不用把所有的邮件全部下载，可以通过客户端直接对服务器上的邮件进行操作。

关于IMAP的更多详细内容，请查看[《IMAP百度百科》](https://baike.baidu.com/item/imap)

## IMAP服务类
使用EmailKit获取邮箱中的邮件，对邮件进行各种操作，需要先获取IMAPService对象，代码如下:
```java
//通过EmailKit.Config对象来获取SMTPService对象的方法
IMAPService service = EmailKit.useIMAPService(config);

//若已使用全局配置参数，可以通过下列代码获取SMTPService对象
IMAPService service = EmailKit.useIMAPService();
```

## 获取授权码与开启IMAP/SMTP服务
QQ、网易（163邮箱、126邮箱等）的邮箱因安全起见，不允许直接使用密码在第三方邮箱客户端中登录，若要在第三方邮箱客户端中登录，需要到它们的官网上进行一些相关设置，它们的官网上也给出详细的设置教程，其他邮箱可适当参考。相关教程链接如下：

* 获取授权码
  + [QQ邮箱：什么是授权码，它又是如何设置？](https://service.mail.qq.com/cgi-bin/help?subtype=1&&id=28&&no=1001256)
  + [网易邮箱：如何开启客户端授权码？](https://help.mail.163.com/faqDetail.do?code=d7a5dc8471cd0c0e8b4b8f4f8e49998b374173cfe9171305fa1ce630d7f67ac2cda80145a1742516)
* 开启IMAP/SMTP服务
  + [QQ邮箱：POP/IMAP和Exchange服务的设置方法](https://service.mail.qq.com/cgi-bin/help?subtype=1&&id=14&&no=1000898)
  + [腾讯企业邮：成员如何开启POP/SMTP/IMAP功能？](https://work.weixin.qq.com/help?person_id=0&doc_id=302&helpType=exmail)
  + [网易邮箱：什么是POP3、SMTP和IMAP?](https://help.mail.163.com/faqDetail.do?code=d7a5dc8471cd0c0e8b4b8f4f8e49998b374173cfe9171305fa1ce630d7f67ac22dc0e9af8168582a)
