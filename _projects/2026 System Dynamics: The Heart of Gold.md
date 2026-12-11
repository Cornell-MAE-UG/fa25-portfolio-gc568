---
layout: project
title: "System Dynamics: The Heart of Gold"
description: Control inputs for an artificial heart (MAE 3260 final group project)
technologies: [State-Space Modeling, Block Diagrams, Closed-Loop Control, Windkessel Model]
image: /assets/images/Figure2_Block_Diagram.png
imagestyle: "max-width: 650px; display: block; margin: 0 auto;"
imagealt: Closed-loop block diagram with LVAD pump speed as the control input
---

## Project Overview

For the MAE 3260 (System Dynamics) final group project, our team modeled the human heart as a control system and designed a controller to regulate blood flow in an artificial heart. My role was researching the **control inputs**: the medications and devices that can help regulate blood flow when the heart fails.


## Why the Heart Needs a Control Input

The body controls blood pressure with the baroreflex, a feedback loop. Baroreceptors in the arteries act as the sensor, the brain is the controller, and the heart and blood vessels are the actuators. In heart failure, the controller still works, but the weakened heart can't deliver the flow the brain asks for, so an external control input is needed.

## Modeling the Circulation

I used the two-element Windkessel model, which works like an RC circuit: blood pressure acts as voltage, blood flow as current, the stretchy arteries as a capacitor C, and the small vessels as a resistor R.

<img src="{{ "/assets/images/Figure1_Windkessel_RC.png" | relative_url }}" alt="Windkessel model as an RC circuit" style="width: 100%; max-width: 550px; height: auto; display: block; margin: 1em auto;">

Conservation of volume gives C dP/dt = Q_in − P/R, a first-order system with time constant RC and steady-state pressure P = R·Q_in. This shows pressure can be controlled by changing either R or Q_in.

## Control Inputs

| Treatment | Effect in the model |
|---|---|
| Vasodilator | Relaxes blood vessels, lowering R |
| Inotrope | Strengthens heart contractions, raising Q_in |
| Pacemaker | Controls the heartbeat, raising Q_in through heart rate |
| LVAD pump | Adds Q_in directly, based on pump speed |

The LVAD pump was chosen as the group's control input because its speed directly sets blood flow and can be adjusted quickly by a feedback controller. The block diagram at the top of this page shows the closed loop the group built around it.

## Key Takeaway

Heart failure treatments can be viewed as control inputs to a simple RC-circuit model of the circulation. The LVAD pump is the best input for feedback control because it acts directly and quickly on blood flow. One limitation is that real patients often use several treatments at once, which this simple model does not capture.

## Full Group Report

<iframe src="{{ "/assets/MAE3260_Heart_Group_Report.pdf" | relative_url }}" width="100%" height="800px" style="border: none;"></iframe>

If the report doesn't display, [open the PDF here]({{ "/assets/MAE3260_Heart_Group_Report.pdf" | relative_url }}).
