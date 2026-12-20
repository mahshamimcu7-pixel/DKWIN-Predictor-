package com.example.dkwinpredictor;

import android.app.Activity;
import android.os.Bundle;
import android.widget.*;

public class MainActivity extends Activity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        LinearLayout layout = new LinearLayout(this);
        layout.setOrientation(1);
        layout.setPadding(30, 50, 30, 30);

        TextView title = new TextView(this);
        title.setText("DKWIN PREDICTOR");
        title.setTextSize(26);

        TextView result = new TextView(this);
        result.setText("30 SECOND DEMO");
        result.setTextSize(22);

        Button button = new Button(this);
        button.setText("GENERATE DEMO");

        button.setOnClickListener(v ->
            result.setText("Demo only - No real prediction")
        );

        layout.addView(title);
        layout.addView(result);
        layout.addView(button);

        setContentView(layout);
    }
}
