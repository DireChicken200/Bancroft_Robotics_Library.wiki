This is the documentation page for the Module class in the Bancroft Library, one of the more basic classes in this library. This class mostly exists for the ability to group 'modules' together in order to have them be possessed by the drive base they are a part of. This allows for the multithreading to work properly between each part of the drive base, modules included.  

-Default Constructor-  
Module();
> This is the default constructor for a Module. Using this will result in many nullptr errors, so I would advise against it. Its main purpose in existing is for initialization of important pieces within the library itself.  
Here is an example use of this constructor:   
Module m;
 
-Motor Constructor-  
Module(vex::motor* m, std::string name);  
> This is the single motor constructor for the Module. All modules must have some number of motors and a name. Remember the name of the Module and as it is the main way to find the Module when it is possessed by a drive base. This constructor should be used when you only have one motor needed for the module to work.  
Here is an example use of this constructor:   
bancroft::Module* m = new bancroft::Module(new vex::motor(PORT1, vex::gearSetting::ratio18_1, false), "Intake");    

-Motor_Group Constructor-  
Module(vex::motor_group* m_g, std::string name);
> This is the motor_group constructor for the Module. It also requires a number of motors (this time grouped in a motor_group) and a name. This constructor should be used when the Module has multiple motors required for proper function. Do note that all motors in a Module will be spun in the same direction when the Module is run. Ensure that you set up the direction the motor will spin by default when constructing the motor.  
Here is an example use of this constructor:   
bancroft::Module* m = new bancroft::Module(new vex::motor_group( *(new vex::motor(PORT1, vex::gearSetting::ratio18_1, false)), *(new vex::motor(PORT2, vex::gearSetting::ratio18_1))), "Intake");

-Setters-  
void setGearset(vex::gearSetting gear);
> This method sets the gearset of a Module, in respect to the cartridge inside the motor itself. This is mainly to determine the MAX_RPM of the motor.      

-Getters-   
vex::gearSetting getGearset();  
> This method returns the current gearset the Module is using
float getMaxRPM() { return MAX_RPM; } 
> This method returns the current maximum rpm of the Module 
std::string getName();
> This method returns the current name the Module is using
bool canContinue();
> This method returns whether or not the Module is currently operating a multithreaded run method. 

-Movement Methods-  
void startAllMotors();
> This method will run all of the motors in a Module at a speed set by the runForward/BackwardAt method
void stopAllMotors(); 
> This method will stop all of the motors in a Module 
void runBackwardAt(float speed); 
> This method will set all of the motors in a Module to run at a specified speed forward, but will only start running the motors when the startAllMotors method is run. 
void runForwardAt(float speed);
> This method will set all of the motors in a Module to run at a specified speed backward, but will only start running the motors when the startAllMotors method is run.   
void runUntil(float speed, float revolutions);
> This method will set all of the motors in a Module to run at a specified speed forward for a certain number of axel revolutions. This is a multithreaded method, and is non-blocking.