This is the documentation page for the XDrive class in the Bancroft Library, one of the two drive base classes in this library. This class exists for drive bases that are built with four independent groupings of motors for the drive and all wheels tilted at PI/4 radians towards the center of the drive base. This class has multiple multithreaded methods that (should) work quite well.  

-Motor Constructor-  
XDrive(vex::motor* LF, vex::motor* LB, vex::motor* RF, vex::motor* RB);  
-Motor_Group Constructor-  
XDrive(vex::motor_group* LF, vex::motor_group* LB, vex::motor_group* RF, vex::motor_group* RB);  

-Mutithreading-  
void waitUntilComplete();  
bool canContinue();  
void setContinue(bool can) { mailboxEmpty = can; }  

-Modules-  
void addModule(Module* addable);    
Module* getModule(std::string name);  

-Setters-  
void setGearset(vex::gearSetting gear);  
void setExternalGearset(float ratio);  
void setWheelRadius(float r);  
void setPIDValues(float p, float i, float d);  
void setWheelToWheel(float t);  
void setInertial(vex::inertial* newInertial);  

-Getters-  
vex::gearSetting getGearset();  
float getMaxRPM() { return MAX_RPM; }  
void getPIDValues(float &p, float &i, float &d);  

-Non Speed Buffer Clearing Methods-  
void strafeForwardBy(float speed);  
void strafeBackwardBy(float speed);  
void strafeLeftBy(float speed);  
void strafeRightBy(float speed);  
void turnLeftBy(float speed);  
void turnRightBy(float speed);  

-Speed Buffer Clearing Methods-  
void startAllMotors(bool variableMode);  
void stopAllMotors();  
void strafeForwardAt(float speed);  
void strafeBackwardAt(float speed);  
void strafeLeftAt(float speed);  
void strafeRightAt(float speed);  
void turnLeftAt(float speed);  
void turnRightAt(float speed);  

-Distance Movement Methods-  
void driveUntil(float speed, float length);  
void driveUntilPID(float speed, float length);  
void strafeUntil(float speed, float length);  
void strafeUntilPID(float speed, float length);  
void turnUntil(float speed, float theta);  
void turnUntilPID(float speed, float theta);  