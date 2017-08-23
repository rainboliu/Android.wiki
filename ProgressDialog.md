# Customize Loading Progress  
   * 效果图   
![icon_progressdialog](https://github.com/rainboliu/Android/blob/master/images/icon_progressdialog.png)

   * 定义Dialog布局文件(layout/progress_view.xml)  
```xml  
<?xml version="1.0" encoding="utf-8"?>
  <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:background="@android:color/transparent">
    <ImageView
        android:layout_width="100dp"
        android:layout_height="100dp"
        android:src="@drawable/flat_logo_white"
        android:id="@+id/img"/>
</LinearLayout>
```  
   * 定义Animation (anim/loading_progress.xml)  
```xml  
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <rotate
        android:interpolator="@android:anim/linear_interpolator"
        android:fromDegrees="0"
        android:toDegrees="360"
        android:pivotX="50%"
        android:pivotY="50%"
        android:duration="2000"
        android:repeatCount="infinite"
        />
</set>
```  
   * 定义Dialog样式 (values/styles.xml)  
```xml  
    <style name="loading_dialog" parent="android:Theme.Dialog">
        <item name="android:windowFrame" >@null</item>
        <item name="android:windowBackground">@android:color/transparent</item>
        <item name="android:windowNoTitle">true</item>
        <item name="android:windowIsTranslucent">true</item>
        <item name="android:windowIsFloating">true</item>
        <item name="android:windowContentOverlay">@null</item>
        <item name="android:backgroundDimEnabled">false</item>
    </style>
```  
   * 使用  
      - 定义共有方法：  
    ```java  

    public static Dialog createLoadingDialog(Context context) {  
        LayoutInflater inflater = LayoutInflater.from(context);  
        View v = inflater.inflate(R.layout.layout_loading_dialog, null);        // 得到加载view  
        ImageView spaceshipImage = (ImageView) v.findViewById(R.id.img);  
        Animation hyperspaceJumpAnimation = AnimationUtils.loadAnimation(context,R.anim.loading_progress); // 加载动画  
        spaceshipImage.startAnimation(hyperspaceJumpAnimation);             // 使用ImageView显示动画  
        Dialog loadingDialog = new Dialog(context, R.style.loading_dialog); // 创建自定义样式dialog  
          
        //loadingDialog.setCancelable(false);// 不可以用"返回键"取消  
        loadingDialog.setContentView(layout);  
        return loadingDialog;  
    } 
    ```  
    缺点：Animation只能运行一次，Dialog重启之后Animation不再运行  
      - 自定义Dialog子类：  
    ```java  

    class LoadingDialog extends Dialog {
        private ImageView mImageView;
        private Animation mAnimation;
        public LoadingDialog(Context context, int theme) {
            super(context, theme);
            View v = LayoutInflater.from(context).inflate(R.layout.progress_view, null);
            mImageView = (ImageView)v.findViewById(R.id.img);
            mAnimation = AnimationUtils.loadAnimation(context, R.anim.loading_progress);
            setContentView(v);
            setCancelable(false);
        }

        @Override
        public void show() {
            mImageView.startAnimation(mAnimation);
            super.show();
        }
    }

    Dialog dialog = new LoadingDialog(context, R.style.loading_dialog);
    dialog.show();
    dialog.dismiss();
    ```