           The diagram below represent the architecture overview of StateProgressBar.

![alt tag](https://raw.githubusercontent.com/kofigyan/StateProgressBar/master/screenshots/spb_architectural_design.png)
 
### 1. State Background Color  
 Should be a color value. Possible forms are "#rgb", "#argb", "#rrggbb", or "#aarrggbb".  
  
 * XML Attribute - _app:spb_stateBackgroundColor_   
 * Related method - _setBackgroundColor(int)_  
 [Learn More](https://github.com/kofigyan/StateProgressBar/wiki/Setting-Colors)

### 2. State Foreground Color  
Should be a color value. Possible forms are "#rgb", "#argb", "#rrggbb", or "#aarrggbb".  
  
* XML Attribute -  _app:spb_stateForegroundColor_   
* Related method - _setForegroundColor(int)_   
[Learn More](https://github.com/kofigyan/StateProgressBar/wiki/Setting-Colors)

### 3. Check State Completed  
Must be a boolean value,either "true" or "false".  
  
* XML Attribute -  _app:spb_checkStateCompleted_   
* Related method - _checkStateCompleted(boolean)_   
[Learn More](https://github.com/kofigyan/StateProgressBar/wiki/Setting-Check-State)

### 4. State Number Background Color  
Should be a color value. Possible forms are "#rgb", "#argb", "#rrggbb", or "#aarrggbb".
  
  
* XML Attribute -  _app:spb_stateNumberBackgroundColor_   
* Related method - _setStateNumberBackgroundColor(int)_   
[Learn More](https://github.com/kofigyan/StateProgressBar/wiki/Setting-Colors)

### 5. State Line Thickness  
Must be a dimension value with preferrable unit of dp eg. 10dp

  
  
* XML Attribute -  _app:spb_stateLineThickness_   
* Related method - _setStateLineThickness(float)_   
[Learn More](https://github.com/kofigyan/StateProgressBar/wiki/Setting-Dimensions)

### 6. Current State  
Must be one of the following constant values : one , two , three , four .

* XML Attribute -  _app:spb_currentStateNumber_   
* Related method - _setCurrentStateNumber(StateNumber)_   
[Learn More](https://github.com/kofigyan/StateProgressBar/wiki/Setting-State-Number)

### 7. Maximum State  
Must be one of the following constant values : one , two , three , four .

* XML Attribute -  _app:spb_maxStateNumber_   
* Related method - _setMaxStateNumber(StateNumber)_   
[Learn More](https://github.com/kofigyan/StateProgressBar/wiki/Setting-State-Number)

### 8. State Description  
Provide array of values to set state description data.
For state description color, possible forms are "#rgb", "#argb", "#rrggbb", or "#aarrggbb".

* XML Attribute -  _spb_stateDescriptionColor_   
* Related method - _setStateDescriptionColor(int)_   
[Learn More About State Description Color](https://github.com/kofigyan/StateProgressBar/wiki/Setting-Colors)  
[Learn More About State Description Data](https://github.com/kofigyan/StateProgressBar/wiki/Setting-Description-Data)

### 9. Current State Description  
 Should be a color value. Possible forms are "#rgb", "#argb", "#rrggbb", or "#aarrggbb".  
  
 * XML Attribute - _spb_currentStateDescriptionColor_   
 * Related method - _setCurrentStateDescriptionColor(int)_  
 [Learn More](https://github.com/kofigyan/StateProgressBar/wiki/Setting-Colors)

### 10. Description Top Space  
Must be a dimension value with preferrable unit of dp eg. 10dp

  
* XML Attribute -  _spb_descriptionTopSpaceIncrementer_   
* Related method - _setDescriptionTopSpaceIncrementer(float)_  
* XML Attribute -  _spb_descriptionTopSpaceDecrementer_   
* Related method - _setDescriptionTopSpaceDecrementer(float)_   
[Learn More](https://github.com/kofigyan/StateProgressBar/wiki/State-Description-Top-Spacing)

### 11. State Number Foreground Color  
Should be a color value. Possible forms are "#rgb", "#argb", "#rrggbb", or "#aarrggbb".
  
  
* XML Attribute -  _app:spb_stateNumberForegroundColor_   
* Related method - _setStateNumberForegroundColor(int)_   
[Learn More](https://github.com/kofigyan/StateProgressBar/wiki/Setting-Colors)
