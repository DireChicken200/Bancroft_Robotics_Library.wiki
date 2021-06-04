This is the documentation page for the Module class in the Bancroft Library, one of the more basic classes in this library. This class mostly exists for the ability to group 'modules' together in order to have them be possessed by the drive base they are a part of. This allows for the multithreading to work properly between each part of the drive base, modules included.  

-Default Constructor-  
Module();
> This is the default constructor for a Module. Using this will result in many nullptr errors, so I would advise against it. Its main purpose in existing is for initialization of important pieces within the library itself. 
 
-Motor Constructor-  
Module(vex::motor* m, std::string name);  
> This is the single motor constructor for the Module. All modules must have some number of motors and a name. Remember the name of the Module and as it is the main way to find the Module when it is possessed by a drive base. This constructor should be used when you only have one motor needed for the module to work.    

-Motor_Group Constructor-  
Module(vex::motor_group* m_g, std::string name);
> This is the motor_group constructor for the Module. It also requires a number of motors (this time grouped in a motor_group) and a name. This constructor should be used when the Module has multiple motors required for proper function.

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