# Toolhead-COM-Theory
Theorizing collected data on Klipper Input Shaper and Toolhead Data.

# Does Center of Mass Matter More on a Heavy Toolhead?

## Synopsis

How much does center of mass (COM) affect ringing on a heavy toolhead? Does moving it make as much difference on a lightweight head? I built a Fusion 360 calculator to track toolhead mass and COM so I could test those questions. [Density Mass Calculator](https://thevoronmodder.github.io/SB-COM/)

I printed the Scarecrow toolhead parts in **ASA-CF**, following Scarecrow’s print recommendations. Fusion 360 calculated **56.986 g**, or about **57 g**, for the **printed parts alone**. I calculated COM separately using the Fusion assembly with the Sherpa Mini, LDO pancake motor, and CHC XL hotend included. In that model, the COM sits farther from the center of the MGN carriage mounting face than I expected.

The Dreadnaught is known for producing impressive input-shaper graphs. In my StealthBurner work, I’ve seen heavy heads produce cleaner graphs after moving their COM closer to the carriage. **Can a lighter head tolerate a larger COM offset, and how much does that offset matter as the head gets heavier?**

The reason for the above question is people want accessories, multi-color printing which in return adds more parts and weight to the toolhead ecosystem. 

Personally I live in the land of current denial : have your cake and eat it too

## Theory

During acceleration, an offset center of mass creates torque about the carriage reference point.

$$
\tau = m\,a\,d_{\perp}
$$

Here, $\tau$ is the torque magnitude, $m$ is the complete moving toolhead mass, $a$ is the acceleration magnitude, and $d_{\perp}$ is the perpendicular distance from the carriage reference point to the line through the COM parallel to the acceleration. I use the center of the MGN carriage mounting face as the reference and calculate the offset separately for X and Y.

At the same acceleration, moving the COM farther out by $\Delta d_{\perp}$ changes the torque by:

$$
\Delta\tau = m\,a\,\Delta d_{\perp}
$$

At **10,000 mm/s²**, a **10 mm** increase in offset adds **0.010 N·m** to a **100 g** head and **0.020 N·m** to a **200 g** head. My hypothesis is that the extra torque excites a toolhead or carriage resonance more strongly, making the heavier head more sensitive to the same COM shift.

I also want to see how closely Klipper’s graphs match the print. Sensor placement and mounting can change the measured response, so I’ll keep those fixed and compare the measured resonance peak, Klipper’s shaper recommendation, and the ringing on the printed part.

## Test Route

1. **Set the baseline.** Weigh the complete moving head and record its modeled COM relative to the carriage face. Run three X and Y sweeps with the same accelerometer mount, test position, and hose routing.
2. **Test four configurations.** Use movable ballast to test light and heavy setups, each with COM near the carriage and farther out. Within each mass level, move the same ballast to shift COM. Use Fusion to verify that the COM shift is the same for both mass levels on the axis being tested.
3. **Measure how much the COM shift changes the peak.** For each axis, track the height $R$ of the same resonance peak across the four setups. Use the equation below to compare the two changes.
4. **Check it in a print.** Run the same ringing tower for all four setups at **5 mm/s SCV** with pressure advance off. Record where ringing or corner rounding first becomes unacceptable. Then tune pressure advance for the chosen layout and test higher SCV separately.

$$
\Delta R_{\mathrm{interaction}} =
\left(R_{\mathrm{heavy,far}} - R_{\mathrm{heavy,near}}\right)
-
\left(R_{\mathrm{light,far}} - R_{\mathrm{light,near}}\right)
$$

A positive result larger than the variation between repeat sweeps supports the hypothesis that the same COM shift strengthens that peak more on the heavy setup. The prints show whether that difference matters at the nozzle.
