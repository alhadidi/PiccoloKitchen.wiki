Back cabinet mechanism _ V01 

**Introduction**
This chapter explains the mechanism that allows the back cabinet to drop-down and lift-up when a button is pressed. This cabinet has 3 end positions: top, middle and low. The desired behavior and working principle, components that are used to build the mechanism, how it is built and programmed, and the results are explained in this chapter. 

**Working principle**
The innovation of this kitchen prototype, apart from its size and transform-ability, lays in the third (back) layer of storage space that moves vertically. 

Figure 43. Back cabinets: drop down movement.

Figure 44. Back cabinets: lift-up movement.
The first idea worth testing is using a leadscrew linear actuator to achieve this movement. This makes it a simple mechanism, since the three important elements to be considered when designing a linearly moving element (actuation, railing and position sensing) are provided by the actuator itself. This is explained in further depth when the selected components are described. 
As for the aesthetics, the back cabinet has three levels. These are referred to as top, middle and bottom positions.  Two of these levels are hidden, while the user is able to access only one of them at a time. Having three positions instead of two (as in the front cabinet mechanism, which is explained in the next chapter) makes the control slightly more complex.
As for the operation, it is wished that the cabinet moves from one position to another as fast as possible, which can cause high acceleration and deceleration in the starting and finishing moments, which may generate noise. Therefore, a trapezoidal acceleration profile is used for the movement to be as smooth as possible. 

Figure 45. Trapezoidal acceleration profile.

In addition, in terms of safety, there must be a system that detects if there is anything that is not correctly placed inside the cabinet and lays slightly out, since the cabinet moves vertically in a small compartment and the items could get guillotined. 
The weight of the cabinet plus its content do not exceed 80kg. The movement stroke is 90 cm, according to the Piccolo Kitchen concept plans. 

Electric/electronic hardware
The electric and electronic hardware that is used in this mechanism is the following.
Leadscrew linear actuators
As it has been said earlier, the motion of this mechanism is provided by a leadscrew linear actuator. This consists of a stepper motor coupled together with a leadscrew. 
A stepper motor is an electric motor that moves step by step: the 360 degrees of one revolution are divided in a definite number of steps, for example, 720. This means a step equals 0.5º. When the stepper motor receives the signal to move, it moves one step, 0.5º in this example. Depending on the resolution of the stepper motor (number of steps per revolution) and the frequency of the signal (speed at which it receives the input to move one step), the motor moves faster or slower. 
A leadscrew, on the other hand, is a long bolt with a nut. When the bolt rotates the nut is not allowed to do so. This creates a linear movement in the nut, consequently.
Therefore, it makes sense that a stepper motor coupled with a leadscrew is a very precise way of creating a linear movement.

Figure 46. Example of a leadscrew linear actuator.

The leadscrew that is selected is Chinese company Fuyu Automation’s model FSL80E100010C7. Its specifications are shown in the following table.
Series
FSL80
Profile Width (mm)
80
Drive Type
Ballscrew
Screw Lead
10mm
Bearing Type
Single Square Rail
Motor Type
2-Phase Nema24 Stepper Motor
Effective Travel Length L (mm)
1000
Effective Travel Length (inch)
36
Max. Speed (mm/s)
200
Max. Speed (inch/s)
7.87
Normal Load Capacity (kgs)
80
Normal Load Capacity (lbs)
176
Axial Load Capacity (kgs)
40
Axial Load Capacity (lbs)
88
Table 2. Fuyu's FSL80E100010C7 specifications.

Note that, since two actuators are placed in parallel, the full system is able to lift twice each actuator’s axial load capacity. This exactly matches the design requirement of 80 kg. Considering mechanical component manufacturers take big safety coefficients when doing the capacity calculations, it is concluded that this actuator is a good fit this application.
The complete handbook and plans of this actuator can be found in Annex I. 
This annex includes the speed range for the FSL80E100010C7 actuators to avoid resonance: 25cm/s is the maximum limit when the actuator is unloaded. This cabinet aims to move at an up-to- 6 cm/s speed, which falls under the limit.

Stepper motor driver
The actuators’ Nema 24 stepper motors require specific controllers. For this purpose, Fuyu’s FMDD50D40NOM model is selected. This driver is originally designed to drive Nema 23 motors, but it is compatible with Nema 24 motors.

Figure 47. FMDD50D40NOM stepper motor driver.

The motor is controlled by adjusting the following features of the driver:
Switches: The driver contains 8 switches in the right side (shown in blue in the previous figure). There are numbered 1 to 8. Switches 1-4 are aimed to control the current that the driver puts into de stepper motor. The torque is proportional to this current.
Switches 5-8 are aimed to control to subdivision of the stepper motor. The number of steps in which one revolution of the motor is divided ranges from 200 to 40,000. This parameter is adjusted with the switches. For this application, the number of steps per revolution is set to 1,600.
The position for each of the switches for a certain current-steps configuration is printed in the driver’s case and shown in Figure 48.
Pulse: This is the signal that tells the stepper driver when the motor must move one step. The pulse is controlled using two pins, represented as PU+ and PU-. PU+ pin is connected to the positive signal ranged 5 to 24V DC. PU- pin, however, is connected to the signal and is activated at the falling edge of the signal. This means that every time signal goes from high to low the stepper motor moves one step. Low signal ranges 0-0.5V while high signal is above 4V. 
The location of the PU+ and PU- pins is represented in Figure 48.
Direction: The direction of the motor’s rotation is controlled using the DR+ and DR- pins. In an analogous way, DR+ pin needs to be connected to a 5-24V positive input. DR- pin is the one that controls the direction of rotation, depending if it is high (above 4V) or low (0-0.5V) level.
The location of the DR+ and DR- pins is also represented in Figure 48.
Free motor mode: The motor can also be set free, so that it can be moved by hand. This mode can be configured by connecting the MF+ pin to a 5-24V positive input and the MF- pin to a low (0-0.5V input). In the kitchen prototype, the MF+ pin is connected to 5V and MF- has an open-end wire, that can be manually connected to ground (GND) to activate the free motor mode. 
The location of the MF+ and MF- pins is also represented in Figure 48.
Additional pins: The V+ and V- pins in the stepper motor must be connected to 24V DC input. The A+, A-, B+ and B- pins are aimed to be connected to the stepper motor itself.

Figure 48. FMDD50D40NOM driver plans and pin locations.

Since the prototype contains two actuators, two drivers are needed. 
The datasheet and pin configuration on the FMDD50D40NOM stepper motor driver can be found in Annex II.

24V DC power supply
The actuators run on 24V DC. This power is provided by the LRS-350-24 power supply which is produced by Fuyu, the same manufacturer for the leadscrews and the drivers. The motivation to use this power supply was to minimize the risk of incompatibility by using components manufactured by the same company. 

Figure 49. LRS-350-24 DC power supply.

The following table shows the input and output voltage ranges for the LRS-350-24.
AC input
115VAC/6.8A
230VAC/3.4A
DC output
24 V 14.6A
Triple output
Table 3. LRS-350-24 input/output voltage range.

Note that it has triple output, which is suitable for this purpose since one output is needed per leadscrew driver. Therefore, two outputs are used. 
Also, the DC power supply can be connected to 230 VAC OR 115 VAC signals, but it must be told which signal it is connected to. For that purpose, it has a switch in one of its sides, whose location is indicated by the yellow sticker shown in the following figure. 

Figure 50. Detail of the input voltage switch location.
Since the power supply is connected to a 115 VAC signal in the kitchen prototype, the switch is in the corresponding position.
In order to be able to connect the power supply to an outlet, a plug is required. 

Arduino Uno
This mechanism is governed by an Arduino Uno microcontroller board. The Rev3 version (latest) is used. This version provides enough processing power and I/O pins for the purpose of this mechanism. 
The most important specs of Arduino Uno are shown in chapter Arduino UNO7.3.3.
A 7-12V DC power supply is required to feed the Arduino. 

24-inch-long force sensitive resistor (FSR) and 1kΩ resistor
A force sensitive resistor or FSR is a resistor that varies its resistance depending on how much pressure is being applied to the sensing area. The harder the force, the lower the resistance.
The force sensitive resistor is used in the prototype to detect if there is anything coming out of the cabinet and applying pressure on the fixed edge of the compartment there the cabinet moves. Since the cabinet is around 1m wide, a long and narrow FSR is required. 
The following figure shows the selected model, which has a 2-feet-long (around 60 cm) sensing area.

Figure 51. Sparkfun's 24” FSR.

The force sensitive resistor is connected in a voltage divider circuit, with the 1kΩ resistor. An Arduino analog pin is placed between the two resistors, to detect the voltage in this point. 

Figure 52. FSR circuit schematics.

From this figure, it can be deduced that when nothing is putting pressure on the FSR and its resistance is high, the analog pin will read a high value. On the other side, when something is putting pressure on the FSR and its resistance falls, the analog pin will read a lower value.  
The following figure shows the force-resistance curve of the selected FSR.

Figure 53. Force-Resistance curve of a force sensitive resistor.
	
In the code that runs on the Arduino, it is said that the cabinet will not move if the analog pin reads a value below 600, which is the same as a rough 60% of the input voltage (5V), which equals 3V.  Knowing that the current in the circuit is:
I=5V1k+RFSR

and that the voltage in the analog pin is:
Vanalog=5V-I*1kΩ=3V
it is calculated that:
 I=2mA
RFSR=1.5 k

From the previous figure, it is known that a 1.5kΩ FSR resistance mean 0.6 kgf on the force sensitive resistor. Therefore, this will be the threshold of this safety system. This value can be modified by adjusting the threshold value in the code.  
The purpose of the FSR is that, if it detects a 0.6 kgf or bigger force, the actuators stop and move back 1 cm. 

Buttons
Since there are 3 positions, three push buttons are needed. Each of them moves the cabinet to one of the positions. 
Breadboard-friendly 6x6x8mm buttons are used, instead of the typical 6x6x6 ones. They are soldered to a permanent breadboard creating a three-button pad.

Figure 54. Three-buttoned pad for the back cabinet mechanism control.

Power outlets
In order to make it possible that the back cabinet contains small electric appliances such as a coffee machine or a blender, the back cabinet has 6 power strips, two per level. They will be mounted on rectangular holes on the sides of the cabinet. 
The following figure shows the selected power strip model. 

Figure 55. Power strip.

Therefore, when the cabinet is in a certain position, four power outlets and 4 addition USB outlets are available to de user. 
The plugs of the 6 power strips will be connected to a general power strip which is located on top of the moving cabinet, and it will be plugged to an external outlet.

Non-electronic hardware
The non-electric/ electronic hardware that is used in this mechanism is the following.
Cabinet
The cabinet that the actuators move is custom made in plywood by a cabinet maker for this specific purpose. 

Figure 56. Back cabinet.
The cabinet is formed by 3 levels of two compartments each. On the sides, there is a 3x2 hole grid so that the cabinet can be attached to the actuators’ moving parts. Also, each compartment has a rectangular socket on the side where the power strip socket can be placed. 
The complete plans of this cabinet can be found in annex III.

Actuator-1515 profile joint
Each the actuators contains two rails with six M6 nuts in the back part. This allows to attach it to the T-slotted profile structure using these 12 nuts. 
The solution that has been designed employs 6 joints per actuator.

Figure 57. Actuator-1515 profile joint.

 The detailed plans of this part can be found in annex IV.
The top and bottom holes are aimed to connect to the vertical 4ft 1515-ULS profile on the sides, while the side holes are connected to the linear actuator with M5-20 bolts.
Since there will be two actuators, each set of 6 joints must be able to support half of the cabinets weight plus one actuator’s weight, considering a 1.5 safety factor. The resistance of this part is simulated using Solidworks, using PET as an approximation to PLA since this material is not available in the Solidworks libraries. 
Considering the cabinet’s total weight as 80kg and the actuator’s weight as 12kg, each part must be able to support: 
p=Pcab2+Pact*γ*1Nparts=40+12*1.5*16=13 kgf

This force is introduced into the simulation by splitting it in halves. The support condition for the part is set as fixed in the surface of the holes that attach it to the structure. 

Figure 58. Solidworks simulation for the Actuator-1515 profile joint.

The results for the simulation are the following: maximum Von Mises stress is 1.18 MN/m2, maximum displacement is 0.0119 mm and the maximum unitary strain is 0.0003134. These results are considered good.  
The following figures show the results of the load simulation.

Figure 59. Result of Actuator-1515 profile Joint simulation. Von Mises stress.

Figure 60. Result of Actuator-1515 profile Joint simulation. Displacement.


Figure 61. Result of Actuator-1515 profile Joint simulation. Unitary Strain.

This part is 3D-printed using an Original Prusa i3 MK3 printer. It employs 1.75mm diameter PLA filament.
The following figures show how the 1515 profile, the joint, the actuator and the back cabinet are assembled together.





Figure 63.1515-ULS, Joint and actuator assembly.

Wiring
The following figure shows how the different components that have been introduced earlier have are wired.


Figure 64. Complete circuit of the leadscrew mechanism


Starting with the actuators, each of them has 4 cables. These are connected to the drivers, in the following way:
Actuator’s red cable 🡪 Driver’s A+ pin
Actuator’s green cable 🡪 Driver’s A- pin
Actuator’s yellow cable 🡪 Driver’s B+ pin
Actuator’s blue cable 🡪 Driver’s B+ pin
Next, the drivers is connected to the power source. This is done by connecting the drivers’ V+ and V- pins to the power supply’s homonymous pins. These connections are represented in black. 
The blue cables in the figure show the connections for the drivers’ top set of pins (PU, DR and MF). The pins with the same names must be connected between both drivers. Then, the positive ones are connected to the Arduinos 5V pins. PU- is connected to digital pin 3 and DR- is connected to digital pin 12. MF- is left free. These connections are based on the driver’s pin layout and operation that has been explained earlier. 
The three push buttons have one pin connected to ground and the other one connected to digital pins 2,7 and 8. These connections are drawn in green. No pull-up resistors are required as the pins will be configured in “input pull-up” mode.
The FSR is connected in a voltage divider circuit to a 1kΩ resistor, with its pins connected to ground and analog pin 0. These wires are shown in orange.
Finally, the 24 VDC power supply is plugged to an outlet and the Arduino is connected to a 7-12V power supply.

Code
Annex V shows the code that the Arduino runs to govern this mechanism. For an explanation of the code, check the comments placed along the .ino file. This file can be found in the project’s Github repository.

Pictures
   
Figure 65. Full sequence of back cabinet movement.
Conclusion
This chapter has dealt with the design and construction of the first electromechanical systems that is tested in this project. It moves the back cabinet among its three possible positions, and it is built using two linear actuators.
The mechanical design of this mechanism is fairly simple: only the Joints have been designed and 3D printed. The rest of the components have been installed out-of-the-box. However, the coding of the microprocessor has been more complex, specially the implementation of the trapezoid acceleration curves.
A negative aspect of this mechanism is its noise: the actuators vibrate and, since all the joints are rigid, the vibration is transferred to the cabinet and the aluminum structure. 
Another key aspect of this mechanism is that, it is unsafe to load it with over 80kgf, since that is the limit for the actuators that are used.
Finally, there is an accessibility consideration about the back layer: considering an average arm length of 0.7m, it can hardly be reached by hand. The suggested solution to this problem is to set in-and-out sliding trays on the back cabinet. 

Figure 66. Hand accessibility drawing in Piccolo Kitchen.


Annex I: Linear actuator handbook
This annex includes the linear actuator’s datasheet. The selected model is Fuyu’s FSL80E100010C7, with a 80mm width and a 1000mm stroke.


Pg1/7

Pg2/7

Pg3/7
Pg4/7

Pg5/7

Pg6/7

Pg7/7

Annex II: Stepper motor driver datasheet
This annex includes the datasheet of the stepper motor driver. The selected model is Fuyu’s FMDD50D40NOM, which is compatible with the linear actuators that have been used.
Pg1/1
Annex III: Back cabinet plans
This annex includes the plans of the back cabinet.
Pg1/1
Annex IV: Actuator-1515 profile joint plans
This annex includes the plans of the actuator-1515 profile joint.
Pg1/1
Annex V: Back cabinet mechanism Arduino code
//Configure pins
int pulsepin=3;
int highpin=2;
int medpin=7;
int lowpin=8;
int reversepin=12;
int fsr1pin=0;

//Leadscrew mechanical config
int pos[]={0, 360, 820}; //Bottom, middle and top positions in mm
int resolution=1600; //steps per revolution
int prevpos = pos[0]; //Arduino will consider the starting position is the lowest: be carefull at reboot
int lead=10; //mm per revolution

//Trapezoid aceleration profile config
int accelgaps=25; //Gaps between speed 0 and speed max
int acceltime=1000; //The accelgaps will be distributed along 1000ms in "slots"
float slottime=acceltime/accelgaps;
float vmax=60; //Max speed is 60mm/s
int realaccelgaps; //Not always will do all of them, if the path is shorter
float realvmax; //If not all accelgaps are done, real vmax will not be vmax
float freq;

//Error correction config
int errorreversedist=10; //if an error is found, it will go back 10mm
int errorreverseconst=10; // speed when reversed will be vmax/k until 10mm are covered

//Other calculations: conversion constants
float mmtostep=resolution/lead;
float maxfreq=vmax*mmtostep;

void setup() {
  //Configure button pins
  pinMode(highpin, INPUT_PULLUP);
  pinMode(medpin, INPUT_PULLUP);
  pinMode(lowpin, INPUT_PULLUP);

  //Configure FSR pin
  pinMode(fsr1pin,INPUT);

  //Configure driver outputs
  pinMode(pulsepin, OUTPUT);
  pinMode(reversepin, OUTPUT);

  //Start Serial monitor communications
  Serial.begin(9600); 
}

void loop() {
  Serial.print("prevpos: "); Serial.println(prevpos);

  // When a button is pressed it is checked if there is an error (custom function) and if the previous position is the one we are aiming for:
  //If it is not, the cabinet moves (another sample function)
  if (digitalRead(highpin)==0 and checkerror()==false){
    if (prevpos!=pos[2]){prevpos=movecabinet(prevpos,pos[2]);}
  }
  else if (digitalRead(medpin)==0 and checkerror()==false){
    if (prevpos!=pos[1]){prevpos=movecabinet(prevpos,pos[1]);}
  }
  else if (digitalRead(lowpin)==0 and checkerror()==false){
    if (prevpos!=pos[0]){ prevpos=movecabinet(prevpos,pos[0]);}
  }

  //Delay 100ms
  delay(100);
}

int movecabinet(int startpos, int finishpos){

  bool error=false;

  //Set movement direction
  setdirection(startpos,finishpos);

  //Calculate total steps to be done and step counter initialization
  long totalsteps=convertmmtostep(finishpos-startpos);
  unsigned long absolutetotalsteps=abs(totalsteps);
  float aggsteps=0;
  float currentsteps=0;

  Serial.print("\n\n*************START!!*************** "); Serial.print(startpos); Serial.print(", "); Serial.print(finishpos); Serial.print(", "); Serial.print(totalsteps); Serial.print(", "); Serial.println(absolutetotalsteps); 

  //Computation to check if all steps will be taken and if realvmax will be vmax
  for (float i=1;i<=accelgaps; i++){
      freq=convertspeedtofreq(vmax,i/accelgaps);
      currentsteps=calculatesteps(freq,slottime);
      aggsteps=aggsteps+currentsteps;  
  }
  int maxaccelsteps=aggsteps;
  if (absolutetotalsteps>2*maxaccelsteps){realaccelgaps=accelgaps; realvmax=vmax; /*Serial.println("Normal")*/;}
  else {
      float count=0;
      float newaccelsteps=0;
      while (newaccelsteps*2<absolutetotalsteps){
          count=count+1;
          freq=convertspeedtofreq(vmax,count/accelgaps);
          currentsteps=calculatesteps(freq,slottime);
          newaccelsteps=newaccelsteps+currentsteps;
      }
      
      realaccelgaps=count-1;
      realvmax=vmax*realaccelgaps/accelgaps;

      //Serial.println("Weird");
  } 

  // Computation done: aggsteps back to 0
  aggsteps=0;

  //Movement starts
  //Movement: Acceleration stage
  for (float i=1;i<=realaccelgaps; i++){
      if (error==false){
          unsigned long rstime=millis();

          freq=convertspeedtofreq(realvmax,i/realaccelgaps);
          tone (pulsepin,freq); //Sets a specific frequency in a pin. Higher freqs=faster movemnt
          
          currentsteps=calculatesteps(freq,slottime); //Calculate steps at this acceleration stage
          aggsteps=aggsteps+currentsteps;
          
          unsigned long timetodelay=slottime+rstime-millis(); //While the slottime passes, it constantly checks is there is any error
          
          while(timetodelay>(millis()-rstime) and error==false){
              error=checkerror();
              if (error!=false){break;}
          }
      }
      else{break;}
  }

  //Serial.print("\tST1: aggsteps: "); Serial.print(aggsteps); Serial.print("; aggmm: "); Serial.println(convertsteptomm(aggsteps));

  //Movement: Constant speed stage
  float constantspeedsteps;
  float constantspeedtime;
  
  if (error==false){
      unsigned long rstime=millis();
      
      constantspeedsteps=absolutetotalsteps-2*aggsteps;
      constantspeedtime=constantspeedsteps/freq*1000; //in milliseconds
    
      //Serial.print("\n\tconstantspeedsteps"); Serial.print(", ");Serial.print(constantspeedsteps); Serial.print("; "); Serial.println(constantspeedtime);
       
      tone (pulsepin, freq); 
      unsigned long tonestart=millis();
      
      while(constantspeedtime>millis()-rstime and error==false){
          error=checkerror();
          if (error!=false){break;}
      }
      
      currentsteps=calculatesteps(freq,millis()-tonestart); //revisar si hay que meter adentro
      aggsteps=aggsteps+currentsteps;
  }
  
  //Serial.print("\tST2: aggsteps: "); Serial.print(aggsteps); Serial.print("; aggmm: "); Serial.println(convertsteptomm(aggsteps));
  
  //Movement: Decceleration stage  
  for (float i=1;i<=realaccelgaps; i++){
      if (error==false){
          unsigned long rstime=millis();

          freq=convertspeedtofreq(realvmax,(realaccelgaps+1-i)/realaccelgaps);
          tone (pulsepin, freq);
          
          currentsteps=calculatesteps(freq,slottime);          
          aggsteps=aggsteps+currentsteps;
    
          unsigned long timetodelay=slottime+rstime-millis();
    
          while(timetodelay>millis()-rstime and error==false){
              error=checkerror();
              if (error!=false){break;}
          }
      }
      else{break;}
  }

  //Serial.print("\tST3: aggsteps: "); Serial.print(aggsteps); Serial.print("; aggmm: "); Serial.println(convertsteptomm(aggsteps));
  
  if (error!=false){
      noTone (pulsepin); //Notone is necesary to stop high low square waves
      delay(100);
      setdirectionreverse(startpos,finishpos);

      float reversefreq=maxfreq/errorreverseconst;
      
      
      tone (pulsepin, reversefreq);
        
      float reversetimetodelay = min (errorreversedist,  convertsteptomm (aggsteps)) *resolution/reversefreq/lead*1000;
      
      delay(reversetimetodelay);
      aggsteps=aggsteps-reversetimetodelay/1000*reversefreq;
      
  }
  //Serial.print("\tST4: aggsteps: "); Serial.print(aggsteps); Serial.print("; aggmm: "); Serial.println(convertsteptomm(aggsteps));

  //Set no tone
  noTone (pulsepin);

  if (finishpos<startpos) {return (startpos-convertsteptomm(aggsteps));}
  else {return (startpos+convertsteptomm(aggsteps)); }
}

bool checkerror(){
  if (analogRead(fsr1pin)<600){return true;}
  else {return false;}
}

void setdirection(int startpos, int finishpos){
  if (finishpos<startpos){ digitalWrite(reversepin, LOW);}
  else {digitalWrite(reversepin, HIGH); } 
}

void setdirectionreverse(int startpos, int finishpos){
  if (finishpos<startpos){ digitalWrite(reversepin, HIGH);}
  else {digitalWrite(reversepin, LOW); } 
}

float convertsteptomm(float stepvalue){
  return (stepvalue/mmtostep);
}

float convertmmtostep(float mmvalue){
  return (mmvalue*mmtostep);
}

float convertspeedtofreq (float vel, float coef){
  return (vel*coef*mmtostep);
}

float calculatesteps(float freq, float tmiliseconds){
  return (freq*tmiliseconds/1000);
}

