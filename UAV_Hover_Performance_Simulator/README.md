UAV Hover Performance Simulator
Overview
This project is a hover performance simulator for an X500-style quadcopter. It uses an Excel database of component weights and motor thrust/power data to estimate total mass, required hover thrust, motor power draw, flight time, and thrust margin.
The goal of the project is to study how battery choice and payload mass affect UAV hover endurance.
________________________________________
Project Goals
The simulator was built to answer questions such as:
•	How does payload mass affect flight time?
•	How does battery size affect flight time?
•	Does a larger battery always improve flight time?
•	How much thrust margin does the UAV have at different payloads?
•	How different is the ideal model from real-world hover performance?
________________________________________
System Being Modeled
The simulator is based on an X500-style quadcopter using:
•	X500 frame
•	AIR2216II 920KV motors
•	T1045II 10x4.5 propellers
•	BLHeli S 20A ESCs
•	4S LiPo battery options
•	Flight controller
•	Optional payload mass
The model assumes a quadcopter with 4 motors.
________________________________________
Database Structure
The project uses an Excel workbook as a simple database, which is completely editable.
The workbook contains:
Weights_DB
This sheet stores component mass and battery information.
It includes:
•	Component ID
•	Category
•	Quantity
•	Unit weight
•	Total weight
•	Voltage
•	Battery capacity
•	Battery energy in Wh
Thrust_Power_DB
This sheet stores motor test data.
It includes:
•	Throttle percentage
•	Thrust per motor
•	Power per motor
•	Total thrust for 4 motors
•	Total power for 4 motors
The Python simulator reads these sheets and uses them for calculations instead of hardcoding values.
________________________________________
Model Logic
The simulator follows this calculation path:
component database
        ↓
total UAV mass
        ↓
required hover thrust
        ↓
required thrust per motor
        ↓
interpolated motor power draw
        ↓
total hover power
        ↓
estimated flight time
        ↓
thrust margin
The model uses interpolation from the thrust/power table to estimate motor power at the required hover thrust.
________________________________________
Main Equations
Total Mass
total mass = frame + motors + propellers + ESCs + flight controller + battery + payload
Required Hover Thrust
required total hover thrust ≈ total mass × 1000
This gives thrust in grams.
Required Thrust per Motor
required thrust per motor = required total hover thrust / 4
Flight Time
flight time = battery energy / total hover power
Since battery energy is in Wh and power is in W, the result is in hours. The simulator converts the result to minutes.
Thrust Margin
thrust margin = maximum total thrust / required total hover thrust
A thrust margin above 1.0 means the drone can theoretically hover. A higher margin gives more room for control, maneuvering, and safety.
________________________________________
Assumptions
This is a simplified hover endurance model.
It does not model:
•	Forward flight
•	Wind
•	Drag
•	Altitude effects
•	Battery voltage sag
•	Battery usable capacity limits
•	Motor heating
•	ESC losses in detail
•	Aggressive maneuvering
•	Full flight dynamics
The model is useful for comparing configurations, but it should not be treated as a perfect prediction of real flight time.
________________________________________
Baseline Results
The simulator was tested with four baseline cases.
Case	Battery	Payload	Total Mass	Hover Power	Ideal Flight Time	Thrust Margin
1	4S 5000mAh	0.0 kg	1.450 kg	178.1 W	26.95 min	3.67
2	4S 3000mAh	0.0 kg	1.171 kg	138.9 W	20.73 min	4.55
3	4S 5000mAh	0.5 kg	1.950 kg	257.5 W	18.64 min	2.73
4	4S 5000mAh	1.0 kg	2.450 kg	347.9 W	13.80 min	2.17
________________________________________
Result Discussion
The 5000mAh battery gives longer ideal flight time than the 3000mAh battery, even though it is heavier. This happens because the increase in battery energy is larger than the penalty from the added battery mass.
The 3000mAh setup is lighter and has a higher thrust margin, but the lower battery energy reduces the flight time.
Payload has a strong effect on flight time. With the 5000mAh battery, increasing payload from 0 kg to 1.0 kg reduces ideal flight time from 26.95 minutes to 13.80 minutes. The thrust margin also drops from 3.67 to 2.17.
This shows that payload mass affects both flight time and safety margin.
________________________________________
Model Validation
The reference hover time for the 5000mAh no-payload setup is about 18 minutes.
The ideal model predicted 26.95 minutes for the same setup.
This means the real hover time is about 33% lower than the ideal prediction.
This difference is expected because the model does not include real-world losses such as voltage sag, usable battery capacity limits, ESC/motor inefficiency, propeller losses, and non-perfect hover conditions.
A calibration factor of about 1.50 can be used to match the ideal model to the 18-minute reference case.
________________________________________
Calibrated Estimate
Using a calibration factor of about 1.50, the estimated flight times become:
Case	Battery	Payload	Calibrated Flight Time
1	4S 5000mAh	0.0 kg	18.00 min
2	4S 3000mAh	0.0 kg	13.85 min
3	4S 5000mAh	0.5 kg	12.45 min
4	4S 5000mAh	1.0 kg	9.22 min
The calibrated model is more realistic, while the ideal model is still useful for comparing trends.
________________________________________
Graphs
The project includes graphs such as:
•	Flight time vs payload mass
•	Battery comparison over payload
•	Flight time vs total mass
•	Thrust margin vs total mass
•	Power draw vs battery energy
These graphs help show the trade-offs between battery size, payload, endurance, and thrust margin.
________________________________________
What I Learned
Through this project, I learned that:
•	A larger battery does not automatically mean better performance, because battery mass increases required thrust.
•	Payload has a major effect on flight time.
•	Thrust margin is important because a UAV needs extra thrust for control and safety, not just hovering.
•	Real-world validation is necessary because ideal models can overestimate performance.
•	Using a database makes the simulator easier to update with new components.
•	In the ideal model, higher battery energy generally increases flight time, but battery mass also increases thrust demand, so battery choice is a trade-off rather than a simple linear improvement.

________________________________________
Limitations
The current simulator is only a Version 1 hover model.
Main limitations:
•	No full aerodynamics model
•	No forward flight simulation
•	No altitude correction
•	No battery discharge curve
•	No voltage sag model
•	No experimental thrust stand validation yet
•	Only a small number of battery options
•	At this stage, only the battery has multiple real options in the database. Other components are selectable in the dashboard, but more real alternatives need to be added.
________________________________________
Future Improvements
Possible future upgrades:
•	Add more real battery options
•	Add battery voltage sag
•	Add usable battery capacity limits
•	Add motor/ESC efficiency correction
•	Add more motor and propeller combinations
•	Add thrust stand validation data
•	Compare simulated results against physical testing
•	Add control system simulation later
________________________________________
Files
uav-hover-performance-simulator/
│
├── README.md
├── notebook/
│   └── UAV_Hover_Performance_Simulator.ipynb
├── src/
│   └── colab_uav_performance_simulator.py
├── data/
│   └── X500_combined_UAV_databases.xlsx
├── results/
│   ├── baseline_results.csv
│   └── baseline_results.xlsx
└── graphs/
    ├── flight_time_vs_payload.png
    ├── battery_comparison_vs_payload.png
    ├── flight_time_vs_mass.png
    ├── thrust_margin_vs_mass.png
    └── power_draw_vs_battery.png
________________________________________
Status
Version 1 is complete.
The simulator can calculate hover endurance, thrust margin, and power draw for different battery and payload configurations. The next step is to improve validation using more real-world data.
