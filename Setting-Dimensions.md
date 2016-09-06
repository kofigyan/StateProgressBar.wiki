You can change the dimension of the state , state number , state line and state description  


##  State Size : 
   
### XML  
   * spb_stateSize

   Example :
     
  ```
   <com.kofigyan.stateprogressbar.StateProgressBar
       android:layout_width="wrap_content"
       android:layout_height="wrap_content"
       app:spb_stateSize="40dp"/> 
  ```  

### JAVA
   * setStateSize(float)

   Example :
 ```
 ........................... 
 ...........................

 StateProgressBar stateProgressBar = (StateProgressBar) findViewById(R.id.your_state_progress_bar_id);
 stateProgressBar.setStateSize(40f);

 ```


##  State Number(Text) Size : 
   
### XML  
   * spb_stateTextSize

   Example :
     
  ```
   <com.kofigyan.stateprogressbar.StateProgressBar
       android:layout_width="wrap_content"
       android:layout_height="wrap_content"
       app:spb_stateTextSize="15sp"/> 
  ```  

### JAVA
   * setStateNumberTextSize(float)

   Example :
 ```
 ........................... 
 ...........................

 StateProgressBar stateProgressBar = (StateProgressBar) findViewById(R.id.your_state_progress_bar_id);
 stateProgressBar.setStateNumberTextSize(20f);

 ```

