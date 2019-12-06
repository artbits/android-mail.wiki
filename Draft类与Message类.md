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
draft.setHTML("<h1>Hello world !</h1>");

//设置附件
File file = new File("...");
draft.setAttachment(file);
```
## Message类
Message类是一个邮件消息类，使用EmailKit的开发者不能自己创建该类的对象，只能由EmailKit操作邮箱时返回该对象。Message类提供的方法如下：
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

//获取邮件的状态。判断邮件是否已读，必需在获取邮件内容前调用，否则永远是true（即已读）。       
//判断该封邮件是否已读
boolean isRead = msg.getFlags().isRead();
//判断该封邮件是否被星标
boolean isStar = msg.getFlags().isStar();

//以上方法在获取到Message对象时即可拿到数据，以下方法是懒加载，只有调用时才会去拉取数据。

//正文的文本类型（text/plain或text/html）
String type = msg.getContent().getMainBody().getType();
//正文的内容
String text = msg.getContent().getMainBody().getText();
//获取附件
List<Message.Content.Attachment> attachmentList = msg.getContent().getAttachmentList();
//判断该封邮件是否存在附件
if (attachmentList != null) {
    for (Message.Content.Attachment attachment : attachmentList) {
        //附件大小（单位：byte）
        int size = attachment.getSize();
        //附件类型（MIME类型）
        String fileType = attachment.getType();
        //附件名称
        String filename = attachment.getFilename();
        //获取附件（已下载到本地）
        File localFile = attachment.getFile();
        //获取附件（还没下载到本地）
        if (!localFile.exists()) {
            //从邮件服务器中下载附件，下载完成回调
            attachment.download(file -> Log.i(TAG, "附件所在的路径：" + file.getPath()));
        }
    }
}
```

判断附件是否已下载到本地的写法示例：
```java
//获取本地的附件文件
File localFile = attachment.getFile();
//判断一下附件文件是否存在
if (localFile.exists()) {
    //存在，打印附件的路径
    Log.i(TAG, localFile.getPath());
} else {
    //不存在，先下载，再打印附件的路径
    attachment.download(file -> Log.i(TAG, file.getPath()));
}
```

调用系统的“打开方式”功能打开附件的示例：
```java
//设置类型和Uri对象
String type = attachment.getType();
Uri uri = Uri.fromFile(attachment.getFile());
//选择打开附件的方式
Intent intent = new Intent().setAction(Intent.ACTION_VIEW).setDataAndType(uri, type);
startActivity(intent);
```
