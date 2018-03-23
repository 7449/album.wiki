# 图片选择器

      选择图片，裁剪，拍照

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


    compile 'com.ydevelop:album:0.0.3'
    // 如果项目中 依赖了 design 高版本包，那么可以不用单独依赖 RecyclerView
    // 因为 高版本的 design 已经包含了 RecyclerView
    compile "com.android.support:design:$designVersion"
    or
    compile "com.android.support:recyclerview-v7:$supportLibraryVersion"

    // 这两个必须依赖，如果想使用 Glide 4.x  ，请自行实现 AlbumImageLoader
    compile "com.github.yalantis:ucrop:$ucropVersion"
    compile "com.github.bumptech.glide:glide:$glideVersion"
  
  
#### 示例

        Album
                .getInstance()
                .setAlbumModels(new ArrayList<AlbumModel>())
                .setOptions(new UCrop.Options())
                .setAlbumImageLoader(new SimpleAlbumImageLoader())
                .setConfig(new AlbumConfig())
                .setAlbumListener(new SimpleAlbumListener())
                .start(this);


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


