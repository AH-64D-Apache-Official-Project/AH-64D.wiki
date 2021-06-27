SFM+ is an experiment aimed at improving the stock ARMA Simple Flight Model (SFM) by applying forces that are only available in the current RotorLib Advanced Flight Model (AFM). SFM+ is also a complete overhaul of the mods existing engine and fuel page and presents an accurate depiction of helicopter performance limits and fuel flow as detailed in the Public Intelligence AH-64D Operator's Manual.

Currently the only force generator in SFM+ is a fully dynamic stabilator. _**The stabilator can be toggled off in the CBA Settings for the mod and is defaulted on.**_ The function of the stabilator was developed using ["First Article Preproduction Tests of the AH-64A Helicopter"](https://apps.dtic.mil/dtic/tr/fulltext/u2/a170594.pdf) and operates just as it does in the actual helicopter. The values are custom to the mod, but present accurate behaviors based on control input and airspeed. The chart below shows the stabilator schedule developed for the mod. Along the vertical axis is stabilator position, where a negative value means the stabilator is scheduled trailing edge down and positive value indicates the stabalator is scheduled trailing edge up. 

|Stabilator Schedule|Collective (Throttle) Example|
|:--:|:--:|
|![Stabilator Schedule](images/sfmplus/stabilatorSchedule.PNG)|![Collective Example](images/sfmplus/throttleExample.PNG)

There are 5 unique schedules based on collective input. 0% collective means the collective (or throttle) is fully down (or back). 100% collective means the collective (or throttle) is fully up (or forward). This is ONLY with regards to the physical position of your input device and has NOTHING to do with the TQ in the aircraft. The general logic is this: A reduction in collective implies a desire to decelerate this will cause the stabilator to schedule up and result in the nose pitching up, the pilot has to apply forward cyclic to manage this pitch rate. Conversely, an increase in collective implies a desire to accelerate, this will cause the stabilator to schedule down and result in the nose pitching down, the pilot has to apply aft cyclic to manage this pitch rate. 

This is expected and normal behavior.

On the topic of the engine page overhaul: All torques displayed are accurate as are fuel flows. The engine page also replicates the effects of ground effect and airspeed on torque. As the aircraft ascends out of ground effect, the required hover torque will increase up to an altitude of 50 feet. Gross weight is also dynamic with SFM+. The baseline configuration for the aircraft (8 hellfires, 38 rockets, 1200rds of 30mm and 2517lbs of fuel) requires an IGE hover torque of ~83% TQ and OGE ~103% TQ dual engine. You are limited to a maximum TQ dual engine of 100% continously and between 101 to 115% TQ for 6 seconds. Exceeding this time limit or 115% will cause damage to the aircraft. You will have to make a decision: Do you take fewer weapons or less fuel? As the aircraft burns fuel and you fire weapons, the aircraft weight will update dynamically thus reducing your current power requirements.

The aircraft is trimmed via the stabilator for the following airspeeds: 
* 70kts at ~52% TQ depending on gross weight
* 90kts at ~57% TQ depending on gross weight
* 120kts at ~97% TQ depending on gross weight

Without the stabilator, the aircraft will maintian straight and level flight at 55kts with 56% TQ applied.

More additions will be made in the future, for now this is a limited feature test being used to lay the ground work for a replacement for the AFM.