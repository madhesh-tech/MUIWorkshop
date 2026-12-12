# MUIWorkshop

## WORKSHOP:01:Develop a program to create an application for Addition of Two Numbers using Android Studio.

## Aim:
To create and design an Android application for the addition of two numbers using Android Studio.

## EQUIPMENTS REQUIRED:
Android Studio (Latest Version)

## ALGORITHM:
Step 1: Open Android Studio and then click on File -> New -> New Project.

Step 2: Type the Application name as `workshop01`, choose **Java** as the language, and click Next.

Step 3: Select the Minimum SDK (API 24) and click Next.

Step 4: Select Empty Views Activity and click Next. Finally click Finish.

Step 5: Design the layout with two `EditText` fields, an `Add` `Button`, and a `TextView` for the result in `activity_main.xml`.

Step 6: Implement the addition logic and input validation in `MainActivity.java`.

Step 7: Save and run the application on an Android emulator or physical device.

## PROGRAM:
Program to create and design an Android application for the addition of two numbers.
### Developed by: MADHESH I
### Registration Number :212224220055

## AndroidManifest.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/Theme.Workshop01">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

## activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="24dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:paddingBottom="24dp"
        android:text="@string/title_addition"
        android:textSize="22sp"
        android:textStyle="bold" />

    <EditText
        android:id="@+id/etNum1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="@string/hint_num1"
        android:importantForAutofill="no"
        android:inputType="numberDecimal|numberSigned"
        android:minHeight="48dp" />

    <EditText
        android:id="@+id/etNum2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="12dp"
        android:hint="@string/hint_num2"
        android:importantForAutofill="no"
        android:inputType="numberDecimal|numberSigned"
        android:minHeight="48dp" />

    <Button
        android:id="@+id/btnAdd"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="20dp"
        android:text="@string/btn_add" />

    <TextView
        android:id="@+id/tvResult"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:text="@string/result_default"
        android:textSize="20sp"
        android:textStyle="bold" />

</LinearLayout>
```

## MainActivity.java
```java
package com.example.workshop01;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private EditText etNum1;
    private EditText etNum2;
    private Button btnAdd;
    private TextView tvResult;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etNum1 = findViewById(R.id.etNum1);
        etNum2 = findViewById(R.id.etNum2);
        btnAdd = findViewById(R.id.btnAdd);
        tvResult = findViewById(R.id.tvResult);

        btnAdd.setOnClickListener(v -> addNumbers());
    }

    private void addNumbers() {
        String s1 = etNum1.getText().toString().trim();
        String s2 = etNum2.getText().toString().trim();

        if (s1.isEmpty() || s2.isEmpty()) {
            Toast.makeText(this, "Please enter both numbers", Toast.LENGTH_SHORT).show();
            return;
        }

        try {
            double num1 = Double.parseDouble(s1);
            double num2 = Double.parseDouble(s2);
            double sum = num1 + num2;

            String formatted = (sum == (long) sum)
                    ? String.valueOf((long) sum)
                    : String.valueOf(sum);

            tvResult.setText("Result: " + formatted);
        } catch (NumberFormatException e) {
            Toast.makeText(this, "Invalid number entered", Toast.LENGTH_SHORT).show();
        }
    }
}
```

## themes.xml
```xml
<resources>
    <style name="Theme.Workshop01" parent="Theme.MaterialComponents.DayNight.DarkActionBar">
        <item name="colorPrimary">@color/purple_500</item>
        <item name="colorPrimaryVariant">@color/purple_700</item>
        <item name="colorOnPrimary">@color/white</item>
        <item name="colorSecondary">@color/teal_200</item>
    </style>
</resources>
```

### strings.xml
```xml
<resources>
    <string name="app_name">Workshop 01 - Addition</string>
    <string name="title_addition">Addition of Two Numbers</string>
    <string name="hint_num1">Enter First Number</string>
    <string name="hint_num2">Enter Second Number</string>
    <string name="btn_add">Add</string>
    <string name="result_default">Result: </string>
</resources>
```

### output

<img width="360" alt="Input Screen" src="workshop01/screenshots/output1.png" />

<img width="360" alt="Addition Result Screen" src="workshop01/screenshots/output2.png" />

## RESULT
Thus a Simple Android Application for the addition of two numbers using Android Studio is developed and executed successfully.
