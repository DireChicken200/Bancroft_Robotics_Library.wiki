This is the documentation page for the Module class in the Bancroft Library

-Default Constructor-  
Module(); 
 
-Motor Constructor-  
Module(vex::motor* m, std::string name);  

-Motor_Group Constructor-  
Module(vex::motor_group* m_g, std::string name);  

-Setters-  
void setGearset(vex::gearSetting gear);
void setContinue(bool can) { mailboxEmpty = can; }     

-Getters-   
vex::gearSetting getGearset();  
float getMaxRPM() { return MAX_RPM; }  
std::string getName();
bool canContinue();    

-Movement Methods-  
void startAllMotors();  
void stopAllMotors();  
void runBackwardAt(float speed);  
void runForwardAt(float speed);  
void runUntil(float speed, float revolutions);  