  You can check each completed state or check all states for all completed states.
  
 
  
##  Check State Completed : 
   
### XML  
   * spb_checkStateCompleted

   Example :
     
  ```
   <com.kofigyan.stateprogressbar.StateProgressBar                                                                    
       android:layout_width="wrap_content"                                                                                 
       android:layout_height="wrap_content"                                                                                
       app:spb_checkStateCompleted="true"/>
  ```  

  ### Related Method
   * checkStateCompleted(boolean)

   Example :
 ```
 ........................... 
 ...........................

 StateProgressBar stateProgressBar = (StateProgressBar) findViewById(R.id.your_state_progress_bar_id);
 stateProgressBar.checkStateCompleted(true);

 ```


  ## Enable All States Completed : 
      
  ### XML  
   * spb_enableAllStatesCompleted

     Example :
   ```  
     <com.kofigyan.stateprogressbar.StateProgressBar
       android:layout_width="wrap_content"
       android:layout_height="wrap_content"
       app:spb_enableAllStatesCompleted="true"/>  
   ```

  ### Related Method
   * setAllStatesCompleted(boolean)

   Example :

   ```
     ........................... 
     ...........................

     StateProgressBar stateProgressBar = (StateProgressBar) findViewById(R.id.your_state_progress_bar_id);
     stateProgressBar.setAllStatesCompleted(true);
  
  ```
