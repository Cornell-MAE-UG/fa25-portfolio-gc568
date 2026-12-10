---
layout: project
title: Torque Wrench Design
description: Beam-type torque wrench design with hand calculations and FEM
technologies: [Granta EduPack, SpaceClaim, ANSYS Mechanical, Python, Hand Calculations]
image: /assets/images/torque-design-normal-stress.png
---

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<style>
  main img { max-width: 100%; height: auto; display: block; margin: 1rem auto; }
</style>

MAE 3270 (Mechanics of Materials) final design project, Fall 2026: design a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf.

**Design requirements:**
- Load-point deflection of at least 1 in at the rated torque of 600 in-lbf
- Safety factor of 2 for yield or brittle failure
- Safety factor of 2 for crack growth from an assumed 0.04 in (1 mm) crack
- Fatigue safety factor of 1.5 for a fully reversed torque of ±600 in-lbf over $$10^5$$ cycles
- Low cost, good machinability, recyclable and corrosion resistant

## Baseline Design

### Hand Calcs

![Baseline hand calculations]({{ "/assets/images/torque-baseline-hand-calcs.png" | relative_url }})

Givens: M42 steel, $$T = 600$$ in-lbf, $$L = 16$$ in, $$h = 0.45$$ in (width, bending direction), $$b = 0.5$$ in (thickness), $$E = 32\times10^6$$ psi.

$$P = \frac{T}{L} = \frac{600}{16} = 37.5\ \text{lbf}$$

$$I = \frac{bh^3}{12} = \frac{(0.5)(0.45)^3}{12} = 3.797\times10^{-3}\ \text{in}^4$$

$$\sigma_{max} = \frac{Mc}{I} = \frac{(600)(0.225)}{3.797\times10^{-3}} = 35.56\ \text{ksi}$$

$$\delta = \frac{PL^3}{3EI} = \frac{(37.5)(16)^3}{3(32\times10^6)(3.797\times10^{-3})} = 0.421\ \text{in}$$

Assumptions: Euler–Bernoulli cantilever, handle fixed at the drive, drive twist and shear deformation ignored.

### FEM Model

![Baseline FEM loads and boundary conditions]({{ "/assets/images/torque-baseline-boundary-conditions.png" | relative_url }})

![Baseline FEM normal stress]({{ "/assets/images/torque-baseline-normal-stress.png" | relative_url }})

![Baseline FEM deformation]({{ "/assets/images/torque-baseline-deformation.png" | relative_url }})

FEM results: FEM Max normal stress =111.05 ksi at the drive handle junction; load point deflection 0.47 in

### Baseline model Reflection questions

**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

- The FEA maximum normal stress is 111.05 ksi while a 35.56 ksi max stress as found from the hand calculations. The peak was found to be where the handle and the drive meet. The torque is transferred into the bar from the ⅜ inch drive so the stress at that location is very concentrated. This also means that it does not follow the simple beam theory equation that was used in the hand calculations which represents the handle as a rigid fixed joint at the drive. However moving further away from the drive, the bending stress along the handle does match the hand calculations.

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

- The displacement is about 0.47 in the FEM model while it is about 0.421 from the hand calculations. The hand calcs are assumed that the handle is perfectly fixed (and cannot rotate) at the drive end but in the FEM model, the drive below the clamp is able to twist and the joint can flex a little bit which makes the handle rotate near the base and thus increases the deflection at the end.

## Your Design

### Design Summary

- The baseline design was M42 steel that failed the requirements of a load-point deflection only being 0.421 in (below the minimum 1 in) and having a crack-growth safety factor of 1.06 (below the required 2). M42 is strong but has a low fracture toughness of about 15 ksi$$\sqrt{\text{in}}$$. That means its allowable stress was limited by the crack growth instead of the strength factor. A fix to this was to switch the materials to 17-4PH H1025 stainless steel which is 7x tougher than M42. The deflection is given by the equation $$\delta = 2\sigma_{allow}L^2/(3Eh)$$ so I kept the width at 0.45 in so the drive can remain the ⅜ size constraint but simply increased the L to 21 in to get that targeted deflection. The b value was then changed to 0.37 in so that the fatigue requirement was met. The final design was then calculated using the conservative values from Granta's property range and it was found that the $$\delta$$ = 1.05 in, $$X_o$$ = 3.02, $$X_K$$ = 5.56, $$X_S$$ = 1.53.

### Material

| Property (17-4PH H1025) | Granta range | Value used |
|---|---|---|
| Young's modulus $$E$$ | 28.6–30 ×10⁶ psi | 30 ×10⁶ psi |
| Poisson's ratio $$\nu$$ | 0.27–0.281 | 0.275 |
| Yield strength $$S_y$$ | 145–160 ksi | 145 ksi |
| Fracture toughness $$K_{IC}$$ | 106–129 ksi√in | 106 ksi√in |
| Fatigue strength ($$10^5$$ cycles, $$R=-1$$) | ≈ 73–103 ksi | 73.4 ksi |
| Density $$\rho$$ | 0.282–0.284 lb/in³ | 0.283 lb/in³ |
| Price | $2.99–3.36/lb | $3.18/lb |

17-4PH H1025 has both a high strength with a high fracture toughness, allowing the handle to get a high enough stress to meet that deflection greater than 1 in without having the risk of crack growth. This material also has good resistance to fresh water and is recyclable all while being half the cost per pound of M42.

### CAD Image

![CAD model, handle length]({{ "/assets/images/torque-cad-length.png" | relative_url }})

![CAD model, drive and cross-section dimensions]({{ "/assets/images/torque-cad.png" | relative_url }})

Figure 1: The CAD model of the new torque Wrench. Handle cross section: width h=0.45 in (bending direction) x thickness b=0.37 in. Load point L=21 from the center of the drive. The ⅜ in square drive stayed the same with it being 0.5 in tall, centered on the bar's width, and 0.813 in from the back end.

### Loads and Boundary Conditions

![FEM loads and boundary conditions]({{ "/assets/images/torque-boundary-conditions.png" | relative_url }})

Figure 2: The FEM loads and boundary conditions. There is a fixed support applied to the top of the 0.4 in of the ⅜ in drive. That represents the socket clamping the drive. A force of 28.57 lbf derived from the T of 600 lb in, is applied to the end of the 21 in handle from the drive's center.

### Hand Calc Results

![Final design hand calculations]({{ "/assets/images/torque-design-hand-calcs.png" | relative_url }})

Givens: $$T = 600$$ in-lbf, $$L = 21$$ in, $$h = 0.45$$ in, $$b = 0.37$$ in, $$E = 30\times10^6$$ psi, $$S_y = 145$$ ksi, $$K_{IC} = 106$$ ksi$$\sqrt{\text{in}}$$, $$S_f = 73.4$$ ksi, $$a = 0.04$$ in, $$Y = 1.12$$.

$$P = \frac{600}{21} = 28.57\ \text{lbf} \qquad I = \frac{(0.37)(0.45)^3}{12} = 2.810\times10^{-3}\ \text{in}^4$$

$$\sigma_{max} = \frac{(600)(0.225)}{2.810\times10^{-3}} = 48.05\ \text{ksi} \qquad \delta = \frac{(28.57)(21)^3}{3(30\times10^6)(2.810\times10^{-3})} = 1.046\ \text{in}$$

| Requirement | Formula | Required | Result |
|---|---|---|---|
| Deflection | $$PL^3/3EI$$ | ≥ 1 in | 1.046 in ✅ |
| Yield | $$S_y/\sigma$$ | ≥ 2 | 3.02 ✅ |
| Crack growth | $$K_{IC}/(1.12\,\sigma\sqrt{\pi a})$$ | ≥ 2 | 5.56 ✅ |
| Fatigue | $$S_f/\sigma$$ | ≥ 1.5 | 1.53 ✅ |

### FEM Results

![FEM normal stress of the new design]({{ "/assets/images/torque-design-normal-stress.png" | relative_url }})

![FEM deformation of the new design]({{ "/assets/images/torque-design-deformation.png" | relative_url }})

- The FEM gives a load-point deflection of 1.10 in which is about 5% greater than what the hand calcs gave of around 1.046 in due to the drive twisting a little bit where the hand calculations ignore this. The max normal stress is 76.06 ksi at the drive handle while the hand calculations were 48.05 ksi but it is greater in the model due to the stress concentration there. Along the handle, the FEM model does match the calculated values.

### Weight, cost, environmental factors

| Factor | Baseline (M42) | New design (17-4PH H1025) |
|---|---|---|
| Weight | 1.04 lb | 0.99 lb |
| Material cost | $6.26 | ≈ $3.14 |
| Recyclable | Yes | Yes |
| Fresh-water resistance | Acceptable | Excellent |
| Machinability | Average | Below average |

The new design is lighter and around half of the cost in terms of materials. It is also recyclable and has very good corrosion resistance in fresh water. The only issue would be the machinability because it machines very slowly. Machining is below average in the hard condition but this metal can be machined before it is heat treated.

## Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

Ergonomics is something that I would heavily consider when designing and manufacturing this part. 600 in-lbs is a considerable amount of torque for a person to counteract without a comfortable grip. I would add a comfortable grip, round the sharp edges and improve the surface finish to make the wrench safer and more appealing to customers. From a safety standpoint, I would also consider the potential for failure at the stress concentration between the drive and handle. This is a potentially dangerous point if anything gets overtorqued.

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

To fully design, cost and manufacture this torque wrench, more information on the manufacturing processes and cost need to be evaluated. Furthermore, more knowledge about heat treatment of this sort of metal is also needed in order to machine it fully because the process would take too long with machining a hard metal like this so you would first need to make it soft and then heat treat it to harden it. Other skills needed include tolerancing, GD&T, the standards for torque tools, DFMA, and some physical testing to validate the FEA model.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

To find knowledge on manufacturing this tool, engineering handbooks are very useful especially the Machinery's Handbook but also look into what other companies are using for industry standard torque toolings and suppliers/manufacturers. Talking to some more experienced engineers and people who have been machining their whole life can also teach a lot about the process of heat treatment in industry. Finally, simply just do it mentally where you just manufacture it and get hands on testing, prototyping, and validation and serve very well in learning these skills and acquiring the knowledge.

**4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career**

I think lifelong learning is essential for engineers because the knowledge acquired in school only provides a foundation for solving real-world engineering problems. Even in a simple torque wrench, there are many considerations which include material choice, economics, and safety. As technology like AI evolves, we must be quick to recognize the limitations of our own knowledge and willing to adapt. Throughout my career, I envision myself approaching continuously learning by taking on projects and responsibilities outside my comfort zone.

Worked with Albert Zheng (az487)