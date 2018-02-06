BannerPager使用流程

**1. 布局使用BannerPager**
```xml
    <com.joker.pager.BannerPager
        android:id="@+id/banner_pager0"
        android:layout_width="match_parent"
        android:layout_height="180dp"
        android:layout_marginBottom="20dp"
        android:layout_marginTop="20dp" />
```

**2. 代码配置BannerPager**
```java
    bannerPager0 = findViewById(R.id.banner_pager0);

    final List<String> data = new ArrayList<>();

    data.add("http://7xi8d6.com1.z0.glb.clouddn.com/20180109085038_4A7atU_rakukoo_9_1_2018_8_50_25_276.jpeg");
    data.add("http://7xi8d6.com1.z0.glb.clouddn.com/20180102083655_3t4ytm_Screenshot.jpeg");
    data.add("http://7xi8d6.com1.z0.glb.clouddn.com/20171228085004_5yEHju_Screenshot.jpeg");

    //设置PagerOptions
    final PagerOptions pagerOptions0 = new PagerOptions.Builder(this)
            .setTurnDuration(2000)
            .setIndicatorSize(20)
            .setIndicatorVisibility(View.GONE)
            .setLoopEnable(false)
            .setPageTransformer(new ScaleTransformer())
            .setIndicatorMarginBottom(40)
            .build();

    //设置BannerPager
    bannerPager0
            .setPagerOptions(pagerOptions0)
            .setPages(data, new ViewHolderCreator<BannerPagerHolder>() {
                @Override
                public BannerPagerHolder createViewHolder() {
                    final View view = LayoutInflater.from(ScaleBannerActivity.this).inflate(R.layout.item_image_banner, null);
                    return new BannerPagerHolder(view);
                }
            });
```

**3. 适合地方开启停止/轮播**
```
    @Override
    protected void onResume() {
        super.onResume();
        bannerPager0.startTurning();
    }

    @Override
    protected void onStop() {
        super.onStop();
        bannerPager0.stopTurning();
    }
```
