# ADDition-using-Andriod
# Ex.No: Addition Application in Android

## AIM
To create and design an Android application that performs addition of two numbers using Android Studio.

---

## EQUIPMENTS REQUIRED
- Android Studio (Latest Version)
- Java
- Android SDK

---

## ALGORITHM

Step 1: Open Android Studio and click on File → New → New Project.  
Step 2: Enter Application name as “AdditionApp” and click Next.  
Step 3: Select Minimum SDK and click Next.  
Step 4: Choose Empty Activity and click Finish.  
Step 5: Design UI in `activity_main.xml`.  
Step 6: Write logic in `MainActivity.java` to perform addition.  
Step 7: Run the application on emulator or physical device.

---

## PROGRAM

### Developed by:
Muthulakshmi D

### Register Number:
212223040122

---

## activity_main.xml
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="24dp"
    android:gravity="center"
    android:background="#D9F3F4">

    <!-- App Title -->
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="ADDITION APPLICATION"
        android:textSize="30sp"
        android:textStyle="bold"
        android:textColor="#005F73"
        android:layout_marginBottom="35dp"/>

    <!-- First Number -->
    <EditText
        android:id="@+id/num1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter First Number"
        android:inputType="numberDecimal"
        android:textSize="20sp"
        android:textColor="#001219"
        android:textColorHint="#5C6B73"
        android:padding="14dp"
        android:backgroundTint="#0A9396"
        android:layout_marginBottom="20dp"/>

    <!-- Second Number -->
    <EditText
        android:id="@+id/num2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Second Number"
        android:inputType="numberDecimal"
        android:textSize="20sp"
        android:textColor="#001219"
        android:textColorHint="#5C6B73"
        android:padding="14dp"
        android:backgroundTint="#0A9396"
        android:layout_marginBottom="30dp"/>

    <!-- Add Button -->
    <Button
        android:id="@+id/addButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="ADD NUMBERS"
        android:textSize="20sp"
        android:textStyle="bold"
        android:textColor="#FFFFFF"
        android:backgroundTint="#005F73"
        android:padding="15dp"/>

    <!-- Result Box -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:background="#FFFFFF"
        android:padding="20dp"
        android:layout_marginTop="35dp"
        android:elevation="4dp">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="SUM RESULT"
            android:textSize="18sp"
            android:textStyle="bold"
            android:textColor="#0A9396"/>

        <TextView
            android:id="@+id/resultText"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="0"
            android:textSize="38sp"
            android:textStyle="bold"
            android:textColor="#005F73"
            android:layout_marginTop="10dp"/>
    </LinearLayout>

    <!-- Footer -->
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="212223040122"
        android:textSize="18sp"
        android:textStyle="bold"
        android:textColor="#005F73"
        android:layout_marginTop="40dp"/>

</LinearLayout>
```
 MainActivity.java
 ```
package com.example.workshop1;


import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText num1, num2;
    Button addButton;
    TextView resultText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);

        addButton = findViewById(R.id.addButton);

        resultText = findViewById(R.id.resultText);

        addButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                String value1 = num1.getText().toString();
                String value2 = num2.getText().toString();

                if (!value1.isEmpty() && !value2.isEmpty()) {

                    double number1 = Double.parseDouble(value1);
                    double number2 = Double.parseDouble(value2);

                    double sum = number1 + number2;

                    resultText.setText("Result : " + sum);
                }
                else {

                    resultText.setText("Enter Both Numbers");
                }
            }
        });
    }
}
```
### OUTPUT :
<img width="1899" height="1031" alt="image" src="https://github.com/user-attachments/assets/c9dde1f3-c748-46e4-b832-db5eb41388ec" />


### RESULT :
 Thus, an Android application to perform addition of two numbers is successfully created and executed.
