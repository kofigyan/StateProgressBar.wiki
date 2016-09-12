  Set colors for state background , state foreground , state number background , state number foreground , state decription color , current state description color.
  
 
  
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

  ### JAVA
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

  ### JAVA
   * setAllStatesCompleted(boolean)

   Example :

   ```
     ........................... 
     ...........................

     StateProgressBar stateProgressBar = (StateProgressBar) findViewById(R.id.your_state_progress_bar_id);
     stateProgressBar.setAllStatesCompleted(true);
  
  ```
