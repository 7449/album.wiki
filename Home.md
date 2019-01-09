# 图片选择器

      选择图片，裁剪，拍照

# 关于`ImageLoader`的`destroyLoader`使用问题

`ImageLoader`的源码很简单,主要实现在`ImageLoaderImpl`里面,可以看到使用了`ViewModel`和`LiveData`掌控生命周期,但是有个问题就是
`onActive`和`onInactive`调用的时机,不管是息屏或者按`home`回到桌面,再次进入的时候都会调用`startLoading`和`stopLoading`,
其实扫描成功之后除非主动调用(例如滑动到底部或者拍照返回成功之后)是不需要再`startLoading`,所以这里处理的方法是在扫描成功之后立马
调用`destroyLoader`，避免重复调用造成的`bug`,如果是`0.0.4`则没有这个问题,因为以前的版本是自己获取`Cursor`,则不存在这个问题

# 简单使用

#### Manifests.xml 添加

        <activity
            android:name="com.yalantis.ucrop.UCropActivity"
            android:screenOrientation="portrait"
            android:theme="@style/Theme.AppCompat.Light.NoActionBar" />
        <activity
            android:name="com.album.ui.activity.AlbumActivity"
            android:theme="@style/Theme.AppCompat.Light.NoActionBar" />
        <activity
            android:name="com.album.ui.activity.PreviewActivity"
            android:theme="@style/Theme.AppCompat.Light.NoActionBar" />
            
#### gradle添加


    compile 'com.ydevelop:album:0.0.5'
    // 如果项目中 依赖了 design 高版本包，那么可以不用单独依赖 RecyclerView
    // 因为 高版本的 design 已经包含了 RecyclerView
    compile "com.android.support:design:$designVersion"
    or
    compile "com.android.support:recyclerview-v7:$supportLibraryVersion"

    compile "com.github.yalantis:ucrop:$ucropVersion"
    compile "com.github.bumptech.glide:glide:$glideVersion"
  
  
#### 示例

    Album
            .instance
            .apply {
            // album config
            }.start(this,uiClass)


# 测试过的机型

* onePlus3T           7.1.1
* huawei ale-cl00        4.4.4
* meizu mx5         5.1
* galaxy S8+         7.0
* hanzhong       5.1
* xiaomi note        6.0.1
* redmi note4 6.0
* oppo R7c      4.4.4
* Lenovo K30-T  4.4.4

# 混淆

    -dontwarn com.album.**
    -keep class  com.album.** { *;}
    -keep interface  com.album.** { *;}
    // ucrop
    -dontwarn com.yalantis.ucrop**
    -keep class com.yalantis.ucrop** { *; }
    -keep interface com.yalantis.ucrop** { *; }
    
# 感谢

[TouchImageView](https://github.com/MikeOrtiz/TouchImageView)
    
    
# 关于`MediaScannerConnection`的内存泄露问题

 * https://issuetracker.google.com/issues/37046656
 * https://github.com/square/leakcanary/issues/26


# 协议

    Mozilla Public License 2.0


