---
layout: post
title: "Does the motor disturb the magnetic bearings? Toward prototyping a motorized AMB spindle"
date: 2026-11-25
description: A short follow-up to our JMST 2025 paper. Following the motor field around one full rotor revolution.
thumbnail: assets/img/posts/motor-amb-coupling/thumb_motor_arrows.gif
thumbnail_pad: true
related_posts: false
---

The motorized active magnetic bearing (AMB) spindle in our 2025 JMST paper [1] enclosed a slotless permanent magnet motor in an axial AMB. This compact topology was proposed by Lee [2] at TU Braunschweig, and later adapted by Kimman [3] and Borisavljevic [4] at TU Delft. Here I explore the challenges towards the design iterations and possible prototyping of the machine.

**Prerequisite reading:** Our JMST paper [1], read online [here](https://rdcu.be/c8XixtWvdaja).

<figure class="text-center my-4">
  <img src="{{ '/assets/img/posts/motor-amb-coupling/fig_spindle_2panel.png' | relative_url }}" alt="Cutaway render of the motorized AMB spindle (left) and labelled half-section with flux paths (right)" class="img-fluid rounded" style="width: 100%;" data-zoomable>
  <figcaption class="caption"><em>Fig. 1. Left: COMSOL rendering of a cutaway view of the motorized AMB spindle. Right: half-section view with the bias and control flux paths, reproduced from [1], © The Korean Society of Mechanical Engineers and Springer-Verlag GmbH Germany, part of Springer Nature 2025.</em></figcaption>
</figure>

## Setup

The 3D finite element model of the spindle constructed in JMST paper [1] was utilized for this study. Being a synchronous motor, the motor field rotates with the rotor at 207,000 rpm (3450 Hz).

- **Rotation:** The magnetic field of the motor permanent magnet (PM) was rotated around the axis of rotation covering a full revolution. The three phase currents of motor coils were also moved by the same angle ensuring a 90 degree offset to motor PM field for maximum torque.

- **Static runs:** Static (stationary) simulation runs at every 15 degree of rotation, giving 24 static cases. The axial bearing coils were energized with different currents to estimate axial force per control current.

- **Eddy currents:** To estimate them, I solved the motor's rotating field as a single frequency (time harmonic) study at the rotation frequency.

## Electromagnetic coupling between motor and axial bearing

At rated current, the motor flux enters the axial bearing stator and raises the flux density to about 1 T in the end discs as noticed in Fig. 2. But it flows in the axial stator at right angles to the control flux of this bearing.

With motor turned on, a two-pole flux pattern can be seen in Fig. 3 which rotates with the same frequency as that of rotor.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/posts/motor-amb-coupling/fig_crosssection.png' | relative_url }}" alt="Cross-section through the spindle axis, motor off and at rated current" class="img-fluid rounded" style="width: min(560px, 100%);" data-zoomable>
  <figcaption class="caption"><em>Fig. 2. Flux density norm on a plane through the spindle axis. Top: AMB bias magnets only. Bottom: motor at rated current.</em></figcaption>
</figure>

<figure class="text-center my-4">
  <img src="{{ '/assets/img/posts/motor-amb-coupling/fig_planes.png' | relative_url }}" alt="End-disc plane and motor mid-plane, motor off and at rated current" class="img-fluid rounded" style="width: min(595px, 100%);" data-zoomable>
  <figcaption class="caption"><em>Fig. 3. Flux density norm plotted on cross-sections at the motor mid-plane (top) and the mid of axial bearing end disc (bottom). Motor turned off (left) and motor operated at rated current (right).</em></figcaption>
</figure>

## Result 1: Insignificant couplings

For a full revolution, only the motor PM was turned on initially which led to 0.3% increase in axial bearing force per control current (axial force-current gain). With the motor coils also energized at rated current, a rise of 4.3% was noticed (6.23 to 6.5 N/A). As seen in Fig. 4, the force-current gain stays flat with the rotation angle, which is also an assumption in the linear control model for axial levitation.

Further, with no axial control current, motor operation led to only a few millinewtons of rise in axial force.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/posts/motor-amb-coupling/fig_axial_bearing.png' | relative_url }}" alt="Axial bearing gain over one revolution" class="img-fluid rounded" style="width: min(450px, 100%);" data-zoomable>
  <figcaption class="caption"><em>Fig. 4. Axial force per ampere as function of rotation angle.</em></figcaption>
</figure>

The coupling is weak in the other directions as well:

- **AMB bias PM on the motor:** With AMB PM turned on and coils (radial + axial) stayed off, motor torque reduces by around 0.7% on average over a revolution.
- **Axial bearing on the motor:** With axial bearing coils also turned on, the motor torque changes by about 0.8% per ampere compared to pure motor operation.
- **Motor on the radial bearing:** The radial bearing force per control current (radial force-current gain) changes by 0.1% with the motor on. The axial bearing coils were kept off.

## Result 2: Significant rotating radial force

The motor operation at rated current results in a rotating radial force of 0.92 N on the rotor. This force rotates with the same frequency as the rotor. The force disappears if either the motor or AMB PMs are turned off, proving this a result of motor field acting on the AMB bias field.

Interestingly, this rotating force hardly results from radial bearing. The majority of it acts in the motor air gap (on curved surface of motor PM) and on the flat surfaces of rotor disc and motor PM facing the axial bearing. The magnitudes and contributions to the net force can be seen in Fig. 5.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/posts/motor-amb-coupling/fig_force_zones.png' | relative_url }}" alt="Where the rotating radial force acts" class="img-fluid rounded" style="width: min(640px, 100%);" data-zoomable>
  <figcaption class="caption"><em>Fig. 5. The magnitudes and shares of the rotating radial force by rotor surface.</em></figcaption>
</figure>

**How much is it?**

- **Against rotor unbalance:** Assuming a 45 g rotor balanced to grade G1 and operating at rated speed of 207,000 rpm, an unbalance force of around 1 N will remain. The rotating radial force may add to it or partially cancel it based on the angle between them.
- **Against the cutting force:** It is about three times the 0.3 N dynamic cutting force estimated in the JMST paper.

Similar to unbalance, it rotates with the rotor at 3450 Hz. Due to limited closed-loop bandwidth of control system, the AMB will not actively compensate it. Implication is that the dynamic load capacity at 1x frequency must be kept above this force and unbalance combined.

## Result 3: Axial stator material for 3450 Hz motor operation

AMB stators are conventionally constructed using laminated electrical steel so that eddy current loops are broken by insulation between sheets. However, laminations in the axial bearing become impractical.

This leads to a competing material requirement where axial bearing needs a soft magnetic material yet a high electrical resistivity to avoid significant eddy current losses from 3450 Hz rotating motor field. One feasible material for 3D flux paths at kHz frequencies is soft magnetic composite (SMC). It is developed by coating iron powder particles with insulation layers and compacting them into shape. Since insulation acts in all directions, the eddy currents are suppressed irrespective of flux direction.

SMC grades are available from companies such as [Höganäs (Somaloy)](https://www.hoganas.com/en/powder-technologies/soft-magnetic-composites) and [Fluxtrol](https://www.fluxtrol.com) and have found usage in 3D flux machines such as [YASA axial-flux EV motors](https://yasa.com/) as well as [axial AMB stators in magnetically levitated spindles](https://doi.org/10.3390/act8020037). For research prototypes, machinable prepressed SMC blocks from these companies are a cost-effective solution.

In COMSOL, I evaluated the eddy currents in the axial bearing when two high-frequency Somaloy grades replaced AISI 430F:

- **Somaloy 700HR 5P (relative permeability ~550, resistivity 600 μΩ·m):**
Replacing the full axial stator keeps 96% of the axial bearing gain (5.97 vs. 6.22 N/A at 1 A control current) and axial stator loss (including hysteresis and intra-particle eddy loss) stood at 21 W (about 6.5% of the 322 W rated motor output).

- **Somaloy 130i 5P (relative permeability ~320, resistivity 20,000 μΩ·m):**
Axial stator loss stood at 13 W while retaining 83% of the axial bearing gain (5.18 N/A).

The reduction in gain is due to the limited permeability of SMC.

## Next steps toward prototyping

1. The electromagnetic couplings between motor and axial bearing fields are weak and linear control assumptions made in [1] hold for full revolution.

2. In addition to the already present residual unbalance after rotor balancing, the 0.92 N of rotating radial force at 3450 Hz should be accounted for when sizing the dynamic load capacity.

3. Axial stator can benefit from SMC grades instead of conventionally used magnetic materials to significantly reduce the high eddy current losses due to motor rotating field. The stator can then be supported by non-magnetic housing for increased robustness since SMCs are mechanically brittle.

## References

[1] K. S. Ahmed, G. K. Sendur, B. Bediz, "Integrated design optimization of a motorized active magnetic bearing spindle for micro-milling applications," *Journal of Mechanical Science and Technology*, 39(4), 2015–2027, 2025. [doi:10.1007/s12206-025-0327-x](https://doi.org/10.1007/s12206-025-0327-x)

[2] W. L. Lee, *Aufbau und Regelung homopolarer Magnetlagersysteme*, Ph.D. Thesis, Institut für Regelungstechnik, TU Braunschweig, Germany, 2002.

[3] M. H. Kimman, *Design of a micro milling setup with an active magnetic bearing spindle*, Ph.D. Thesis, TU Delft, Netherlands, 2010.

[4] A. Borisavljevic, *Limits, modeling and design of high-speed permanent magnet machines*, Ph.D. Thesis, TU Delft, Netherlands, 2011.
