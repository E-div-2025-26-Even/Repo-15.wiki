# 7.1 TORQUE CALCULATION

## Drive Motor Torque Calculation

Mass of one BO motor = 65 g

Number of BO motors = 4

Total mass of BO motors = 65 × 4 = 260 g

Mass of chassis = 500 g

Mass of ESP32, L298N, Relay and Sensors = 250 g

Mass of Water Pump = 150 g

Mass of Rack and Pinion Mechanism = 200 g

Mass of Adapter and Wiring = 300 g

Total Mass of Robot

= 260 + 500 + 250 + 150 + 200 + 300

= 1660 g

= 1.66 kg

Force Required

F = m × g

= 1.66 × 9.81

= 16.28 N

Wheel Radius = 0.03 m

Torque Required

T = F × r

= 16.28 × 0.03

= 0.488 N-m

Including Factor of Safety (F.O.S = 1.5)

Total Torque Required

= 0.488 × 1.5

= 0.732 N-m

Therefore, the minimum torque required for robot movement is 0.732 N-m.

Rack and Pinion Motor Torque Calculation

Mass of Rack Mechanism = 0.2 kg

Force Required

F = 0.2 × 9.81

= 1.962 N

Pinion Radius = 0.01 m

Torque Required

T = F × r

= 1.962 × 0.01

= 0.0196 N-m

Including Factor of Safety (1.5)

Total Torque Required

= 0.0196 × 1.5

= 0.0294 N-m

Therefore, the minimum torque required for rack and pinion operation is 0.0294 N-m.


# 7.2 MOTOR SELECTION CALCULATION

## Drive Motor Selection

Required Torque = 0.732 N-m

Selected Motor = 12V BO Geared Motor

Available Torque ≈ 1 N-m

Current Rating ≈ 500 mA

Since the available torque is greater than the required torque, the selected BO geared motor is suitable for robot movement.

##  Rack and Pinion Motor Selection

Required Torque = 0.0294 N-m

Selected Motor = 12V DC Geared Motor (60 RPM)

Available Torque > 0.0294 N-m

Current Rating ≈ 500 mA

Therefore, the selected 12V DC geared motor is suitable for operating the rack and pinion mechanism.

## Water Pump Selection

Selected Pump = 12V DC Water Pump

Voltage Rating = 12V

Current Rating = 1.5A

Power Consumption

P = V × I

= 12 × 1.5

= 18 W

Therefore, the selected water pump is suitable for water spraying applications.


# 7.3 ADAPTER SELECTION CALCULATION


Current Required by 4 BO Motors = 2A

Current Required by Water Pump = 1.5A

Current Required by Rack Motor = 0.5A

Current Required by ESP32, Sensors and Relay = 0.5A

Total Current Required

= 2 + 1.5 + 0.5 + 0.5

= 4.5A

Required Voltage = 12V

Power Required

P = V × I

= 12 × 4.5

= 54W

Selected Adapter = 12V 5A DC Adapter

Power Available

= 12 × 5

= 60W

Since 60W > 54W, the selected 12V 5A adapter is suitable for powering the complete fire-fighting robot system.

# 7.4 EMBODIED ENERGY CALCULATION

Total Embodied Energy

= 0.267 + 0.00036 + 0.00075 + 0.006 + 0.012816

= 0.286926 MJ

≈ 0.287 MJ

Reduction Using Alternative Materials

≈ 35%

Alternative Materials Used:

Recycled Plastic instead of Acrylic
Aluminum instead of Steel Components

Therefore, the total embodied energy of the fire-fighting robot is approximately 0.287 MJ and can be reduced by approximately 35% using alternative materials.
