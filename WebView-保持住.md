#### 1. android:configChanges

避免 Android 系统默认会销毁当前活动并重新创建它。通过使用 `android:configChanges` 属性，通知系统在发生指定配置更改时不要销毁活动，而是调用活动的` onConfigurationChanged()`方法。在该方法中，可以根据需要执行任何必要的操作，以适应新的配置，例如重新加载资源、更新界面布局等。
