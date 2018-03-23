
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

    //分页加载时一次加载多少张图片
    int count = 200;

    //如果sd卡根目录有图片的话扫描到的是0，这个可以设置sd卡根目录的显示名称
    String sdName = "根目录";

    //有可能会存在损坏的图片,是否过滤掉损坏的图片，默认不过滤
    boolean filterImg = false;

    // 图片页 Activity 的 Toolbar 一些设置
    int albumStatusBarColor = R.color.colorAlbumStatusBarColorDay;
    int albumToolbarBackground = R.color.colorAlbumToolbarBackgroundDay;
    int albumToolbarIcon = R.drawable.ic_action_back_day;
    int albumToolbarIconColor = R.color.colorAlbumToolbarIconColorDay;
    int albumToolbarTextColor = R.color.colorAlbumToolbarTextColorDay;
    int albumToolbarText = R.string.album_name;
    float albumToolbarElevation = 6f;
    
    // 图片页 Activity 底部的 View 一些设置
    private int albumBottomViewBackground = R.color.colorAlbumBottomViewBackgroundDay;
    private int albumBottomFinderTextSize = 16;
    private int albumBottomFinderTextBackground = -1;
    private int albumBottomFinderTextColor = R.color.colorAlbumBottomFinderTextColorDay;
    private int albumBottomFinderTextCompoundDrawable = R.drawable.ic_action_album_finder_day;
    private int albumBottomFinderTextDrawableColor = R.color.colorAlbumBottomFinderTextDrawableColorDay;
    private int albumBottomPreViewText = R.string.album_preview;
    private int albumBottomPreViewTextSize = 16;
    private int albumBottomPreViewTextColor = R.color.colorAlbumBottomPreViewTextColorDay;
    private int albumBottomPreviewTextBackground = -1;
    private int albumBottomSelectText = R.string.album_select;
    private int albumBottomSelectTextSize = 16;
    private int albumBottomSelectTextColor = R.color.colorAlbumBottomSelectTextColorDay;
    private int albumBottomSelectTextBackground = -1;

    // 图片页 Activity 文件夹目录的 一些设置
    int albumListPopupWidth = 600;
    int albumListPopupHorizontalOffset = 0;
    int albumListPopupVerticalOffset = 0;
    int albumListPopupItemBackground = R.color.colorAlbumListPopupItemBackgroundDay;
    int albumListPopupItemTextColor = R.color.colorAlbumListPopupItemTextColorDay;
    
    // 图片Fragment
    private int spanCount = 3;
    private int dividerWidth = 10;
    private int albumContentViewCameraTips = R.string.album_image_camera_tv_tips;
    private int albumContentViewCameraTipsSize = 18;
    private int albumContentViewCameraTipsColor = R.color.colorAlbumContentViewTipsColorDay;
    private int albumContentViewCameraBackgroundColor = R.color.colorAlbumContentViewBackgroundColorColorDay;
    private int albumContentViewBackground = R.color.colorAlbumContentViewBackgroundDay;
    private int albumContentViewCameraDrawable = R.drawable.ic_camera_alt_black_24dp;
    private int albumContentViewCameraDrawableColor = R.color.colorAlbumContentViewCameraDrawableColorDay;
    private int albumContentItemCheckBoxDrawable = R.drawable.selector_album_item_check;
    private int albumContentEmptyDrawable = R.drawable.ic_camera_alt_black_24dp;
    private int albumContentEmptyDrawableColor = R.color.colorAlbumContentEmptyDrawableColorDay;

    //预览页 一些设置
    private int albumPreviewTitle = R.string.preview_title;
    private int albumPreviewBackground = R.color.colorAlbumPreviewBackgroundDay;
    private int albumPreviewBottomViewBackground = R.color.colorAlbumPreviewBottomViewBackgroundDay;
    private int albumPreviewBottomOkText = R.string.preview_select;
    private int albumPreviewBottomOkTextColor = R.color.colorAlbumPreviewBottomViewOkColorDay;
    private int albumPreviewBottomCountTextColor = R.color.colorAlbumPreviewBottomViewCountColorDay;
    private int albumPreviewBottomOkTextSize = 16;
    private int albumPreviewBottomCountTextSize = 16;