### BannerPager 常用API

- **[BannerPager](https://jitpack.io/com/github/joker-fu/BannerPager/0.0.8/javadoc/com/joker/pager/BannerPager.html)**
    - startTurning 开始轮播
    - stopTurning() 停止轮播
    - setPages(java.util.List<T> data, ViewHolderCreator creator) 设置 page data
    - setPagerOptions(PagerOptions options) 设置 PagerOptions
    - setOnPageChangeListener(OnPageChangeListener listener) 设置 page 改变监听
    - setOnItemClickListener(OnItemClickListener listener) 设置 Item点击监听

- **[PagerOptions.Builder](https://jitpack.io/com/github/joker-fu/BannerPager/0.0.8/javadoc/com/joker/pager/PagerOptions.Builder.html)**
    - 	openDebug(boolean debug) 开启 debug
    - 	setIndicatorAlign(int align) 设置指示器位置
    -   setIndicatorColor(int unSelected, int selected) 设置指示器
    -   setIndicatorDrawable(int unSelected, int selected) 设置指示器
    -   setIndicatorDistance(int distance) 设置指示器间距
    -   setIndicatorMarginBottom(int marginBottom) 设置指示器距离底部间距
    -   setIndicatorSize(int size) 设置指示器
    -   setIndicatorVisibility(int visibility) 设置Indicator 是否可见
    -   setLoopEnable(boolean loop) 设置可否循环
    -   setPagePadding(int px) 设置每个 page 之间间隔
    -   setPageTransformer(PageTransformer transformer) 设置轮播切换效果
    -   setPrePagerWidth(int px) 左右两侧预显示宽度
    -   setScrollDuration(int duration) 设置ViewPager的滚动速度
    -   setTurnDuration(int duration) 设置切换时间

### BannerPager 5切换效果
- AccordionTransformer 手风琴效果
- CubeOutTransformer 立方体效果
- DepthCardTransformer 卡片效果
- ScaleTransformer 缩放效果


[点击查看JavaDoc](https://jitpack.io/com/github/joker-fu/BannerPager/0.1.0/javadoc/)