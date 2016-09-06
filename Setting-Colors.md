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
 _ _ _ _ _ _ _ _ _ _ _ _ _ _    
 _ _ _ _ _ _ _ _ _ _ _ _ _ _

 StateProgressBar stateProgressBar = (StateProgressBar) findViewById(R.id.your_state_progress_bar_id);
 stateProgressBar.setBackgroundColor(ContextCompat.getColor(this, android.R.color.darker_gray));

```