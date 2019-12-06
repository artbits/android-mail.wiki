## 邮箱默认文件夹的名称
一般来说，每个邮箱都存在多个文件夹，例如有“收件箱”、“草稿箱”、“垃圾箱”、“已删除”和“已发送”等文件夹，下面的示例是如何获取邮箱中全部文件夹的名称。

示例一：通过回调获取邮箱中的全部文件夹。
```java
EmailKit.useIMAPService(config)
        .getDefaultFolderList(new EmailKit.GetFolderListCallback() {
            @Override
            public void onSuccess(List<String> folderList) {
                Log.i(TAG, Arrays.toString(folderList.toArray()));
            }

            @Override
            public void onFailure(String errMsg) {
                Log.i(TAG, errMsg);
            }
        });
```

示例二：通过返回值的方式获取，如果获取成功返回List对象，获取失败返回null。
```java
List<String> folderList = EmailKit.useIMAPService(config).getDefaultFolderList();
if (folderList != null) {
    Log.i(TAG, Arrays.toString(folderList.toArray()));
}
```

以下是一些常用邮箱的默认文件夹名称，其他邮箱也可以以此作为参考。
```
QQ邮箱、Foxmail、腾讯企业邮：
[其他文件夹, INBOX, Sent Messages, Drafts, Deleted Messages, Junk]

163邮箱、126邮箱：
[INBOX, 草稿箱, 已发送, 已删除, 垃圾邮件, 病毒邮件]

Outlook:
[Notes, Drafts, 存档, Outbox, Junk, Inbox, 同步问题, Sent, Deleted]
```

## 获取邮箱的文件夹
上面示例展示的是如何获取邮箱文件夹的名称，现在是展示如何获取邮箱中的某一个文件夹，即获取文件夹对象（获取文件夹对象可以进行读取邮件，删除邮件，移动邮件等操作），示例如下：
```java
//使用IMAP服务
IMAPService service = EmailKit.useIMAPService(config);

//通用方法：通过文件夹名称获取文件夹对象
//获取收件箱
Folder inbox1 = service.getFolder("INBOX");
//获取草稿箱
Folder drafts = service.getFolder("Drafts");
//获取垃圾箱
Folder junk = service.getFolder("Junk");

//便捷方法：通过特定的方法获取文件夹对象
//获取收件箱
Inbox inbox = service.getInbox();
//获取草稿箱（可能有未知Bug，但目前还没发现）
DraftBox draftBox = service.getDraftBox();
```

## 邮件的UID
邮箱中有多个文件夹，每个文件夹中又有若干封邮件，每封邮件在所在的文件夹中又有一个独一无二的UID，下面是介绍如何查看邮箱中每个文件夹全部邮件UID的方法

示例一：获取收件箱中全部邮件的UID
```java
EmailKit.useIMAPService(config)
        .getInbox()
        .getUIDList(new EmailKit.GetUIDListCallback() {
            @Override
            public void onSuccess(long[] uidList) {
                Log.i(TAG, Arrays.toString(uidList));
            }

            @Override
            public void onFailure(String errMsg) {
                Log.i(TAG, errMsg);
            }
        });
```

示例二：通过文件夹名称获取邮箱中任意一个文件夹中全部邮件的UID，通用方法
```java
EmailKit.useIMAPService(config)
        .getFolder("草稿箱")        //文件夹名称
        .getUIDList(new EmailKit.GetUIDListCallback() {
            @Override
            public void onSuccess(long[] uidList) {
                Log.i(TAG, Arrays.toString(uidList));
            }

            @Override
            public void onFailure(String errMsg) {
                Log.i(TAG, errMsg);
            }
        });
```

以我个人测试用的163邮箱为例，收件箱全部邮件的UID如下：
```
每封邮件对应一个UID
[1566531599, 1566531600, 1566531601]
```