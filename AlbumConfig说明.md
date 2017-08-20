    //是否隐藏相机，默认不隐藏
    boolean hideCamera = false;
    
    //是否单选 ，默认多选
    boolean isRadio = false;
    
    //单选点击是否开启裁剪，默认开启，不开启直接返回当前点击的图片路径
    boolean isCrop = true;
    
    // 拍照之后是否直接裁剪，默认不裁剪
    boolean cameraCrop = false;
    
    //预览页多选数据变动，使用者点击 Toolbar 的 返回键 返回时 是否刷新多选数据，默认不刷新
    boolean previewFinishRefresh = false;
    
    //预览页多选数据变动，使用者点击 Back 的 返回键 返回时 是否刷新多选数据，默认不刷新
    boolean previewBackRefresh = false;
    
    //权限被拒绝时是否直接 finish 掉 图片选择库 的 Activity， 默认不 finish
    boolean isPermissionsDeniedFinish = false;
    
    //是否是使用 Fresco 加载图片，当使用 Fresco 时 必须设置为 true,返回的 ImageView 就是 Fresco 的 SimpleDraweeView
    boolean isFrescoImageLoader = false;
    
    //多选最多可选择几个
    int multipleMaxCount = 9;
    
    //照相路径
    String cameraPath = null;
    
    //裁剪路径
    String uCropPath = null;
    
    // 图片页 Activity 的 Toolbar 一些设置
    int albumStatusBarColor = R.color.colorAlbumStatusBarColorDay;
    int albumToolbarBackground = R.color.colorAlbumToolbarBackgroundDay;
    int albumToolbarIcon = R.drawable.ic_action_back_day;
    int albumToolbarIconColor = R.color.colorAlbumToolbarIconColorDay;
    int albumToolbarTextColor = R.color.colorAlbumToolbarTextColorDay;
    int albumToolbarText = R.string.album_name;
    float albumToolbarElevation = 6f;
    
    // 图片页 Activity 底部的 View 一些设置
    int albumBottomViewBackground = R.color.colorAlbumBottomViewBackgroundDay;
    int albumBottomFinderTextSize = 16;
    int albumBottomFinderTextColor = R.color.colorAlbumBottomFinderTextColorDay;
    int albumBottomFinderTextDrawable = R.drawable.ic_action_album_finder_day;
    int albumBottomFinderTextDrawableColor = R.color.colorAlbumBottomFinderTextDrawableColorDay;
    int albumBottomPreViewText = R.string.album_preview;
    int albumBottomPreViewTextSize = 16;
    int albumBottomPreViewTextColor = R.color.colorAlbumBottomPreViewTextColorDay;
    int albumBottomSelectText = R.string.album_select;
    int albumBottomSelectTextSize = 16;
    int albumBottomSelectTextColor = R.color.colorAlbumBottomSelectTextColorDay;
    
    // 图片页 Activity 文件夹目录的 一些设置
    int albumListPopupWidth = 600;
    int albumListPopupHorizontalOffset = 0;
    int albumListPopupVerticalOffset = 0;
    int albumListPopupItemBackground = R.color.colorAlbumListPopupItemBackgroundDay;
    int albumListPopupItemTextColor = R.color.colorAlbumListPopupItemTextColorDay;
    
    // RecyclerView 一行几个 item
    int spanCount = 3;
    // 图片也 ContentView 的一些设置
    int albumContentViewCameraTips = R.string.album_image_camera_tv_tips;
    int albumContentViewCameraTipsSize = 18;
    int albumContentViewCameraTipsColor = R.color.colorAlbumContentViewTipsColorDay;
    int albumContentViewCameraBackgroundColor = R.color.colorAlbumContentViewBackgroundColorColorDay;
    int albumContentViewBackground = R.color.colorAlbumContentViewBackgroundDay;
    int albumContentViewCameraDrawable = R.drawable.ic_camera_alt_black_24dp;
    int albumContentViewCameraDrawableColor = R.color.colorAlbumContentViewCameraDrawableColorDay;
    int albumContentItemCheckBoxDrawable = R.drawable.selector_album_item_check;
    
    //预览页 一些设置
    int albumPreviewTitle = R.string.preview_title;
    int albumPreviewBackground = R.color.colorAlbumPreviewBackgroundDay;
    int albumPreviewBottomViewBackground = R.color.colorAlbumPreviewBottomViewBackgroundDay;
    int albumPreviewBottomOkText = R.string.preview_select;
    int albumPreviewBottomOkTextColor = R.color.colorAlbumPreviewBottomViewOkColorDay;
    int albumPreviewBottomOkTextSize = 16;