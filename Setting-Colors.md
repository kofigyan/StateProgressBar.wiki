  Set colors for state background , state foreground , state number background , state number foreground , state decription color , current state description color.
  
 * ## State Background Color : 
      
    ### XML  
    * spb_stateBackgroundColor

     Example :
     
     ```
      <com.kofigyan.stateprogressbar.StateProgressBar                                                                    
       android:layout_width="wrap_content"                                                                                 
       android:layout_height="wrap_content"                                                                                
       app:spb_stateBackgroundColor="#BDBDBD"/>
     ```  

    ### JAVA
   * setBackgroundColor(int)

   Example :
 ```
 ........................... 
 ...........................

 StateProgressBar stateProgressBar = (StateProgressBar) findViewById(R.id.your_state_progress_bar_id);
 stateProgressBar.setBackgroundColor(ContextCompat.getColor(this, android.R.color.darker_gray));

 ```


 * ## State Foreground Color : 
      
   ### XML  
    * spb_stateForegroundColor

     Example :
   ```  
     <com.kofigyan.stateprogressbar.StateProgressBar
       android:layout_width="wrap_content"
       android:layout_height="wrap_content"
       app:spb_stateForegroundColor="#009688"/>  
   ```

   ### JAVA
   * setForegroundColor(int)

   Example :

   ```
     ........................... 
     ...........................

     StateProgressBar stateProgressBar = (StateProgressBar) findViewById(R.id.your_state_progress_bar_id);
     stateProgressBar.setForegroundColor(ContextCompat.getColor(this, R.color.demo_state_foreground_color));
  
  ```