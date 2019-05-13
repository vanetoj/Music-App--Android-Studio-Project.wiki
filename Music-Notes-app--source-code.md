Opening page for the first activity which is the welcome page. It has a button called "show me notes" that will lead to the second page where the actual app is.

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <ImageView
        android:src="@drawable/play"
        android:layout_width="wrap_content"
        android:layout_height="300dp"
        android:scaleType="centerCrop" />

    <TextView
        android:text="Learn  the music alphabet."
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textColor="@android:color/white"
        android:textSize="40sp"
        android:background="#800000" />
    <TextView
        android:text="You can go practice your notes now !"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textColor="@android:color/white"
        android:textSize="34sp"
        android:background="#800000" />
    <Button
        android:id="@+id/play"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="START NOW"
        android:layout_below="@id/play"
        android:background="#7CFC00"
        />

</LinearLayout>

package com.example.musicapp;

import android.content.Intent;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;

public class MainActivity extends AppCompatActivity {

    private Button ShowButton;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Button mShowButton = (Button) findViewById(R.id.show_button);
        mShowButton.setOnClickListener(new View.OnClickListener(){
            @Override
            public void onClick(View v){
                Intent intent=new Intent(MainActivity.this,Main2Activity.class);
                startActivity(intent);
            }


        });

    }
}

Second activity- here is where the music notes learning is really happening. It shows you random note each time you click the "show me notes" button and the toast shows if it is correct or not.  

<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="wrap_content"
        android:layout_height="300dp"
        android:scaleType="centerCrop" />


    <Button
        android:id="@+id/button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="SHOW MUSIC NOTES"
        />
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:padding="24dp"
        android:text="@string/question_text"
        android:textSize="35sp"
        android:textColor="#191970"
        android:background="#ADFF2F"
        android:textStyle="bold"/>

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <Button
            android:id="@+id/A_button"
            android:shape="oval"
            android:color="@android:color/holo_green_light"
            android:radius="10dp"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/A_button"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/B_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/B_button"
            android:background="@color/colorPrimary"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/C_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/C_button"
            android:background="@color/colorPrimaryDark"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/D_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/D_button"
            android:background="@color/colorPrimary"
            android:textStyle="bold"/>
    </LinearLayout>

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical">
        <Button
            android:id="@+id/E_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/E_button"
            android:background="@color/colorAccent"
            android:textStyle="bold"/>


        <Button
            android:id="@+id/F_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/F_button"
            android:background="@color/colorPrimaryDark"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/G_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/G_button"
            android:background="@color/colorPrimary"
            android:textStyle="bold"/>


    </LinearLayout>


</LinearLayout>

<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="wrap_content"
        android:layout_height="300dp"
        android:scaleType="centerCrop" />


    <Button
        android:id="@+id/button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="SHOW MUSIC NOTES"
        />
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:padding="24dp"
        android:text="@string/question_text"
        android:textSize="35sp"
        android:textColor="#191970"
        android:background="#ADFF2F"
        android:textStyle="bold"/>

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <Button
            android:id="@+id/A_button"
            android:shape="oval"
            android:color="@android:color/holo_green_light"
            android:radius="10dp"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/A_button"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/B_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/B_button"
            android:background="@color/colorPrimary"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/C_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/C_button"
            android:background="@color/colorPrimaryDark"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/D_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/D_button"
            android:background="@color/colorPrimary"
            android:textStyle="bold"/>
    </LinearLayout>

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical">
        <Button
            android:id="@+id/E_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/E_button"
            android:background="@color/colorAccent"
            android:textStyle="bold"/>


        <Button
            android:id="@+id/F_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/F_button"
            android:background="@color/colorPrimaryDark"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/G_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/G_button"
            android:background="@color/colorPrimary"
            android:textStyle="bold"/>


    </LinearLayout>


</LinearLayout><LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="wrap_content"
        android:layout_height="300dp"
        android:scaleType="centerCrop" />


    <Button
        android:id="@+id/button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="SHOW MUSIC NOTES"
        />
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:padding="24dp"
        android:text="@string/question_text"
        android:textSize="35sp"
        android:textColor="#191970"
        android:background="#ADFF2F"
        android:textStyle="bold"/>

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <Button
            android:id="@+id/A_button"
            android:shape="oval"
            android:color="@android:color/holo_green_light"
            android:radius="10dp"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/A_button"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/B_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/B_button"
            android:background="@color/colorPrimary"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/C_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/C_button"
            android:background="@color/colorPrimaryDark"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/D_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/D_button"
            android:background="@color/colorPrimary"
            android:textStyle="bold"/>
    </LinearLayout>

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical">
        <Button
            android:id="@+id/E_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/E_button"
            android:background="@color/colorAccent"
            android:textStyle="bold"/>


        <Button
            android:id="@+id/F_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/F_button"
            android:background="@color/colorPrimaryDark"
            android:textStyle="bold"/>

        <Button
            android:id="@+id/G_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/G_button"
            android:background="@color/colorPrimary"
            android:textStyle="bold"/>


    </LinearLayout>


</LinearLayout>


package com.example.musicapp;
        import android.content.Intent;
        import android.support.v7.app.AppCompatActivity;
        import android.os.Bundle;
        import android.view.View;
        import android.widget.Button;
        import android.widget.ImageView;

        import java.util.Random;

public class first_activity  extends AppCompatActivity {

    ImageView imageView;
    Button button;
    Random r;
    Integer[] images={
            R.drawable.a,
            R.drawable.b,
            R.drawable.c2,
            R.drawable.d,
            R.drawable.e,
            R.drawable.f,
            R.drawable.g
    };
    int pickedImage=0;
    int lastPicked=0;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        imageView = (ImageView) findViewById(R.id.imageView);
        button = (Button) findViewById(R.id.button);
        r = new Random();
        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

            }             do{
                    pickedImage=r.nextInt(images.length);

                }
                while (pickedImage==lastPicked);
                lastPicked=pickedImage;
                imageView.setImageResource(images[pickedImage]);

            }
        });
    }

