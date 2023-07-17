#### 1. android:configChanges

避免 Android 系统默认会销毁当前活动并重新创建它。通过使用 `android:configChanges` 属性，通知系统在发生指定配置更改时不要销毁活动，而是调用活动的` onConfigurationChanged()`方法。在该方法中，可以根据需要执行任何必要的操作，以适应新的配置，例如重新加载资源、更新界面布局等。

#### 2. webView 跨 Activity 等待结果的影响

像覆写 `onJsPrompt` 这种操作，在 Webview 内部执行响应方法时，必须要有 `result?.confirm` 的执行，否则 Webview 就会一直在等待，而新开一个 Activity 时，旧的 Acitivity 并没有 finish()，此时这两个 Activity 中的 WebView 会产生一些奇怪的影响。

新开一个 Activity 的 onCreate 事件是在上一个 Activity 的 onPause 事件后执行的，所以如果不写上面的 result，同样可以在 旧的 Activity 的 onPause 处对 webView 实例进行销毁实现： `webView.destroy()`。