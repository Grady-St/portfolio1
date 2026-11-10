# A9 – Pulleys
This report develops a two-pulley, open-belt drive. The assignment specifies 3 in pulley diameters, 4–6 in center distance, 1000–2000 rpm, 4–6 lbf static belt tension, polyurethane belt yield strength of 471 psi, and a minimum safety factor of 3. The assignment does not specify transmitted power/torque, friction coefficient, bearing dimensions, or bearing load ratings. To demonstrate a complete calculation path, the following additional values are explicit design assumptions and must be verified before treating the design as final.

## Objective
Belt design: Design a polyurethane round belt that transfers torque between two parallel shafts, maintains the required static pretension, avoids slipping under the assumed operating condition, and has a factor of safety of at least 3.

Shaft Design: Determine a shaft diameter that transmits the selected 6 lbf·in torque and withstands the belt's radial loading. The assignment specifies 1060 hardened steel but does not specify its exact heat treatment or yield strength. For preliminary sizing only, Sy = 60 ksi is assumed; replace this with the property for the actual specified condition.

Journal Bearing Design: Select a journal bearing material and check projected bearing pressure, surface speed, and PV. Select a 0.250 in shaft journal and a 0.500 in bearing length. For a conservative preliminary check, use the full 10 lbf radial belt load on one bearing. In the final assembly, calculate actual reactions from the complete shaft and bearing arrangement.

Support Frame Design: Design a rigid support that holds the two shaft centerlines 5.00 in apart and maintains pulley alignment. A preliminary frame concept uses two 1.00 in wide × 0.250 in thick aluminum crossmembers, with side plates or spacers maintaining alignment. The simplified calculation below checks one crossmember as a simply supported member with a 10 lbf center load over a 5.00 in span.

## Analyze

<img width="702" height="456" alt="Screenshot 2026-11-10 at 12 25 42 AM" src="https://github.com/user-attachments/assets/738152ac-4046-41e5-bc4e-a9630ca0c319" />

Belt design Conclusion: The preliminary selection is a 1/4 in polyurethane round belt with a theoretical circumference of approximately 19.4 in. The calculated operating tensions are 7.00 lbf tight side and 3.00 lbf loose side. The calculated tensile stress is 142.6 psi and the resulting factor of safety is 3.30. The assumed capstan model predicts no slip. 

<img width="702" height="377" alt="Screenshot 2026-11-10 at 12 26 04 AM" src="https://github.com/user-attachments/assets/a888ab9a-6b21-4d11-9eb7-2ba5181091aa" />

Shaft design Conclusion: Under the stated simplified loading and assumed 60 ksi yield strength, the calculated minimum shaft diameter is approximately 0.148 in. A 0.250 in shaft is selected to match the bearing bore and provide additional margin. The selected material's actual heat treatment and mechanical properties must be confirmed.

<img width="702" height="377" alt="Screenshot 2026-11-10 at 12 26 22 AM" src="https://github.com/user-attachments/assets/e919ba55-6d66-4609-ad2a-96a8aa282dad" />

Journal Bearing design conclusion: The preliminary 0.250 in × 0.500 in journal has a projected pressure of 80.0 psi, a surface velocity of 98.2 ft/min, and a PV value of 7,856 psi·ft/min using a conservative 10 lbf load. Oil-impregnated sintered bronze is the candidate material.

<img width="746" height="190" alt="Screenshot 2026-11-10 at 12 26 47 AM" src="https://github.com/user-attachments/assets/e0b9d907-e44e-41de-96d5-b3e81f013550" />


Frame support Conclusion: The preliminary 1.00 in × 0.250 in aluminum crossmember has a calculated bending stress of 1,200 psi and a center deflection of approximately 0.00200 in under the simplified 10 lbf load. The estimated yield-based factor of safety is 29.2 using the assumed 35 ksi yield strength. 

## Lessons Learned

This design showed how the belt, pulleys, shafts, bearings, and frame must be treated as one connected mechanical system. Changing the belt tension changes the torque that can be transmitted and also changes the radial load applied to the shafts and bearings. The belt calculation required both a strength check and a no-slip check: selecting a belt with sufficient cross-sectional area alone does not establish that friction can transfer the required torque. The shaft design also demonstrated that bending and torsion can act at the same time, so the shaft diameter should be based on a combined-stress criterion rather than a torsion-only equation. The bearing calculation connected shaft diameter and rotational speed to projected pressure, surface velocity, and PV performance. Finally, the frame must preserve shaft alignment while limiting bending and deflection. A major lesson from this assignment is that design assumptions must be identified and verified. 


Time taken- 9 hours
