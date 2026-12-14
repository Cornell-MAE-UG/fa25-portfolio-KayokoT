---
layout: project
title: Blade Design Project
description: Designed and evaluated the power performance of a small-scale wind turbine
technologies: MATLAB, BEM modeling, wind tunnel testing, LabVIEW
image: /assets/images/blade-cad.png
---

## Project Overview

Our four-person team designed the blades for a small three-bladed wind turbine. Our goal was to maximize power at the 5 m/s design wind speed while staying within geometric and equipment limits. Blades could be at most 6 inches long, the rotor could not exceed 3,000 RPM, and the equipment capped torque and power.

## Design Process

We used the full 6-inch blade length and a cambered NACA 4412 airfoil for high lift at low angles of attack. The blade twists along its length so each section meets the wind at its most efficient angle of attack (~5.5 degrees). We chose to linearly taper the blade for ease of manufacturing, though at the expense of power. We targeted a tip speed ratio of 5, an operating speed of about 1,300 RPM. A MATLAB blade element momentum (BEM) model predicted torque, power, and maximum speed, and a bending stress calculation showed the blades had a safety factor of about 56. The blades were 3D printed in Accura 25 resin.

## Testing Summary

We tested the rotor in a wind tunnel at 4.5, 5.0, and 5.5 m/s, gradually increasing the braking torque from a B5Z magnetic brake, from free spinning to stall, while recording wind speed, torque, and rotor speed. From this data we calculated power, power coefficient (Cp), and tip speed ratio. Peak power reached 0.72 W at 5.5 m/s, and Cp ranged from 0.06 to 0.07 across all wind speeds, comparable to a similar reference blade. The rotor peaked at a higher speed than designed, and our model overpredicted power by about four times. We attributed most of this discrepancy to the airfoil lift and drag data used in the model, which was measured at a Reynolds number of 50,000, well above the 13,000–31,000 our blades actually experienced. Future work could focus on refining the model, optimizing taper, and running CFD.

![Predicted vs. measured power at 5 m/s]({{ "/assets/images/power-curve.png" | relative_url }})

## My Contribution

I wrote the MATLAB BEM model used to predict the turbine's performance, helped run the wind tunnel tests and take measurements, and analyzed the data and wrote the discussion comparing our results to the model. I traced the model's inaccuracy mainly to its airfoil lift and drag data. Comparing model results using data at Reynolds numbers of 50,000 and 100,000 showed how sensitive the predictions were to this input. I also found that the ratio of measured to predicted power increased with wind speed, as the blades' Reynolds number moved closer to the 50,000 used in the model.