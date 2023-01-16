Welcome to the androidWebview wiki!

参考：https://juejin.cn/post/6844904151256678408

## 一、WbView中addJavascriptInterface()接口

### Android API level 17（ 4.2 ）以及之前的系统版本，由于程序没有正确限制使用addJavascriptInterface方法，
### 远程攻击者可通过使用Java Reflection API利用该漏洞执行任意Java对象的方法。

通过addJavascriptInterface给WebView加入一个JavaScript桥接接口，JavaScript通过调用这个接口可以直接与本地的Java接口进行交互。
就有可能出现手机被安装木马程序、发送扣费短信、通信录和短信被窃取、获取本地设备的SD卡中的文件等信息，从而造成信息泄露，甚至手机被远程控制等安全问题。

### 解决方法：

Android4.2以上，允许被JavaScript调用的方法必须以@JavascriptInterface进行注解声明，从而避免漏洞攻击。

## 二、WebView内置导出的searchBoxJavaBridge_对象和内置导出的accessibility和accessibilityTraversalObject对象远程代码执行漏洞

在Android 4.4 以下的系统中存在一共三个有远程代码执行漏洞的隐藏接口。分别是位于android/webkit/webview中的“searchBoxJavaBridge”接口

和android/webkit/AccessibilityInjector.java中的“accessibility”接口和“accessibilityTraversal”接口。

调用此三个接口的APP在开启辅助功能选项中第三方服务的Android系统上将面临远程代码执行漏洞。

### 解决方法：移除

webView.removeJavascriptInterface("searchBoxJavaBridge_");

webView.removeJavascriptInterface("accessibility");

webView.removeJavascriptInterface("accessibilityTraversal");

## 三、密码明文存储漏洞

WebView默认开启密码保存功能 ：mWebView.setSavePassword(true)

开启后，在用户输入密码时，会弹出提示框：询问用户是否保存密码；

如果选择”是”，密码会被明文保到 /data/data/com.package.name/databases/webview.db 中，这样就有被盗取密码的危险。

### 解决方法：关闭密码保存功能

过 WebSettings.setSavePassword(false) 

## 四、域控制不严格漏洞

将该 WebViewActivity 在Mainifest.xml设置exported属性，android:exported="true"
表示：当前Activity是否可以被另一个Application的组件启动


其他应用可以通过恶意的file 协议的url，从而可以获取手机的内部私有文件。

### 解决方法：

1、webview设置：android:exported="false"，不允许被其他组件启动

2、关闭file域

 ws.setAllowFileAccess(false);

 if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN) {

   // 设置是否允许通过 file url 加载的 Js代码读取其他的本地文件

     ws.setAllowFileAccessFromFileURLs(false);

   //设置是否允许通过fileurl加载的Javascript可以访问其他任何的源，
   也就是说，它包括其他的文件和http,https等其他的源（同源跨域访问）

   ws.setAllowUniversalAccessFromFileURLs(false);

 }

