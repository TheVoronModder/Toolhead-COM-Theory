# Toolhead-COM-Theory
Theorizing collected data on Klipper Input Shaper and Toolhead Data.

Does Center of Mass Matter More on a Heavy Toolhead?
Synopsis
How much does center of mass affect ringing on a heavy toolhead? Does moving it make as much difference on a lightweight head? I built a Fusion 360 calculator to track toolhead mass and center of mass (COM) so I could test those questions. Density Mass Calculator

I printed the Scarecrow toolhead parts in ASA-CF, following Scarecrow’s print recommendations. Fusion 360 calculated 56.986 g, or about 57 g, for the printed parts alone. I calculated COM separately using the Fusion assembly with the Sherpa Mini, LDO pancake motor, and CHC XL hotend included. In that model, the COM sits farther from the center of the MGN carriage mounting face than I expected.

Here’s what makes the comparison interesting. The Dreadnaught is known for producing impressive input-shaper graphs, and in my StealthBurner work I’ve seen heavy heads produce cleaner graphs after moving their COM closer to the carriage. Can a lighter head tolerate a larger COM offset, and how much does that offset matter as the head gets heavier?
Theory
An accelerating toolhead can put torque on its mount. The relationship I’m testing starts with:
\[
\tau = m\,a\,d_\perp
\]
Here, \(m\) is the complete moving toolhead mass, \(a\) is the acceleration, and \(d_\perp\) is the perpendicular distance from the carriage reference point to the line of acceleration through the COM. I’m using the center of the MGN carriage mounting face as a consistent reference and checking the offset for X and Y separately.

At the same acceleration, moving the COM outward by \(\Delta d_\perp\) changes that torque by:
\[
\Delta\tau = m\,a\,\Delta d_\perp
\]
For example, at 10,000 mm/s², a 10 mm increase in offset adds 0.010 N·m to a 100 g head and 0.020 N·m to a 200 g head. My hypothesis is that the extra torque excites a toolhead or carriage resonance more strongly, making the heavier head more sensitive to the same COM shift.

The other question is how closely Klipper’s graphs match the print. Sensor placement and mounting can change the measured response, so I’ll keep those fixed and compare three things: the measured resonance peak, Klipper’s shaper recommendation, and the ringing I can see on the printed part.
Test Route
1. Set the baseline. Weigh the complete moving head and record its modeled COM relative to the carriage face. Run three X and Y sweeps with the same accelerometer mount, test position, and hose routing.
2. Test four configurations. Use movable ballast to test a light and a heavy setup, each with COM near the carriage and farther out. Within each mass level, move the same ballast to shift COM. Verify in Fusion that the change in COM offset is the same for both mass levels.
3. Measure how much the COM shift changes ringing. For each axis, track the height \(R\) of the same resonance peak across the four setups. Compare how much the peak changes when the COM moves outward:
   \[
   \text{Interaction} =
   (R_{\text{heavy, far}} - R_{\text{heavy, near}})
   -
   (R_{\text{light, far}} - R_{\text{light, near}})
   \]
   A positive result larger than the variation between repeat sweeps supports the hypothesis. It means the same COM shift increased that peak more on the heavy setup.
4. Check it in a print. Run the same ringing tower for all four setups at 5 mm/s SCV with pressure advance off. Record where ringing or corner rounding first becomes unacceptable. Then tune pressure advance for the chosen layout and test higher SCV separately.
The torque equation explains why mass and offset can work together. The sweeps show whether that relationship appears on this carriage, and the prints show whether it matters at the nozzle.
