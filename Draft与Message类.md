# Draft类与Message类

## Draft类
Draft类的对象主要在发送邮件时和保存草稿邮件到草稿箱时使用。需要发送一封邮件时，可以使用Draft类的对象进行邮件内容的设置，该类提供丰富的功能，你只要按需选择使用即可，还可使用链式调用优雅使用。Draft类提供功能如下：
```java
//创建draft对象
Draft draft = new Draft();

//设置发件人昵称
draft.setNickname("小学生");

//设置收件人邮箱
draft.setTo("to@foxmail.com");
//设置抄送人邮箱
draft.setCc("to@outlook.com");
//设置密送人邮箱
draft.setBcc("to@gmail.com");

//存在多个收件人、抄送人或密送人时
Set<String> set = new HashSet<>();
set.add("to@foxmail.com");
set.add("to@outlook.com");
set.add("to@gmail.com");
//设置多个多个收件人
draft.setBcc(set);
//设置多个抄送人
draft.setCc(set);
//设置多个密送人
draft.setBcc(set);

//邮件主题
draft.setSubject("这是一封测试邮件");
//邮件正文（纯文本类型）
draft.setText("Hello world !");
//邮件正文（HTML类型）
String html = "<!DOCTYPE html>\n<html>\n<head>\n<meta charset=\"utf-8\">\n" +
        "</head>\n" + "<body>\n<h1>Hello world !</h1>\n</body>\n</html>";
draft.setHTML(html);

//设置附件
File file = new File("...");
draft.setAttachment(file);
```
## Message类
Message类是一个邮件消息类，使用EmailKit的开发者不能自己创建该类的对象，只能由EmailKit操作邮箱时返回该对象。目前Message类可以使用的方法如下：
```java
Message msg;

//该封邮件的uid
long uid = msg.getUID();
//该封邮件的发送时间的时间戳
long millisecond = msg.getSentDate().getMillisecond();
//该封邮件的发送时间的日期（格式：年-月-日 时:分）
String date = msg.getSentDate().getText();
//该封邮件的发件人昵称
String senderNickname = msg.getSender().getNickname();
//该封邮件的发件人邮箱地址
String senderAdress = msg.getSender().getAddress();
//收件人列表（有可能对方设置多个收件人）
List<Message.Recipients.To> toList = msg.getRecipients().getToList();
//抄送人列表
List<Message.Recipients.Cc> ccList = msg.getRecipients().getCcList();
//邮件主题
String subject = msg.getSubject();

//以上方法在获取到Message对象时即可拿到数据，以下方法是懒加载，只有调用时才会去拉取数据。

//邮件正文
String mianBody = msg.getContent().getMainBody();
//邮件中的附件（该功能有概率出现缺陷，待有优化）
List<File> fileList = msg.getContent().getAttachments();
```

## 结语
了解上面的Draft类和Message类的功能，即可正式进入EmailKit的使用环节，请继续阅读后续文档内容。