# 7.1 MOTOR SIZING CALCULATIONS

## DRIVE MOTOR CALCULATIONS

Mass of one BO motor = 65 g

Total BO motors used = 4

Total mass of BO motors = 65 × 4 = 260 g

Mass of chassis = 500 g

Mass of ESP32 + L298N + Relay + Sensors = 250 g

Mass of water pump = 150 g

Mass of rack and pinion mechanism = 200 g

Mass of battery/adapter setup = 300 g

TOTAL MASS OF ROBOT =

260 + 500 + 250 + 150 + 200 + 300

= 1660 g

= 1.66 kg

TOTAL FORCE = m × g

= 1.66 × 9.81

= 16.28 N

Radius of wheel = 0.03 m

TORQUE REQUIRED = Force × Radius

= 16.28 × 0.03

= 0.4884 N-m

INCLUDING FACTOR OF SAFETY (F.O.S = 1.5)

TOTAL TORQUE REQUIRED =

0.4884 × 1.5

= 0.7326 N-m

THEREFORE:-

THE MOTOR SELECTED IS 12V BO GEAR MOTOR WHICH PRODUCES APPROXIMATELY 1 N-m TORQUE AND HAS CURRENT RATING OF 500mA.

# WATER PUMP MOTOR CALCULATIONS

Voltage required for pump = 12V

Current required for pump = 1.5A

Power of pump = V × I

= 12 × 1.5

= 18W

THEREFORE:-

THE SELECTED 12V DC WATER PUMP IS SUITABLE FOR WATER SPRAYING APPLICATION.

# RACK AND PINION DC MOTOR CALCULATIONS

Mass of nozzle mechanism = 200 g

Force required =

0.2 × 9.81

= 1.962 N

Radius of pinion gear = 0.01 m

TORQUE REQUIRED =

1.962 × 0.01

= 0.01962 N-m

INCLUDING FACTOR OF SAFETY (F.O.S = 1.5)

TOTAL TORQUE REQUIRED =

0.01962 × 1.5

= 0.02943 N-m

THEREFORE:-

THE SELECTED 12V DC MOTOR IS SUITABLE FOR OPERATING THE RACK AND PINION MECHANISM.

# 7.2 ADAPTER CALCULATIONS

Current required by 4 BO motors = 2A

Current required by water pump = 1.5A

Current required by rack motor = 0.5A

Current required by ESP32 + sensors + relay = 0.5A

TOTAL CURRENT REQUIRED =

2 + 1.5 + 0.5 + 0.5

= 4.5A

Required Voltage = 12V

POWER REQUIRED = V × I

= 12 × 4.5

= 54W

THEREFORE:-

THE ADAPTER SELECTED IS 12V 5A DC ADAPTER WHICH IS SUITABLE TO RUN THE COMPLETE FIRE FIGHTING ROBOT SYSTEM.

# 7.3 EMBODIED ENERGY CALCULATIONS

Mass of electronic components = 0.5 kg

Average embodied energy factor = 150 MJ/kg

EMBODIED ENERGY =

0.5 × 150

= 75 MJ

THEREFORE:-

THE TOTAL EMBODIED ENERGY OF THE FIRE FIGHTING ROBOT IS APPROXIMATELY 75 MJ.