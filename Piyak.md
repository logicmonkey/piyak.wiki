# Background

The Lawler Kayak Ergo is a piece of gym/physical training equipment comprised of a flywheel with a kayak paddle shaft attached. You can paddle it like you would a kayak and the feeling is remarkably similar to paddling a K1 race boat on flat water. The trainer pre-dates sophisticated telemetry and data acquisition.

Trainers with data acquisition are available, but they are expensive and it seemed a good idea to retro fit affordable electronics to legacy machines such as the Lawler Ergo.

The initial Piyak software runs on a Raspberry Pi using Python and the Kivy GUI library. The model used is naively simple. Flywheel revs are timed and counted. From this a distance and speed is calculated based upon subjective feelings of perceived effort and level of fatigue when performing on the water. It's pretty much as simple as 1 km takes me 5'30" on the water, and 750 rpm on the ergo feels like a similar intensity of effort.

This model is adequate provided the same machine is used regularly by the same athlete. Training progress can be monitored over time and the level of performance/effort during a session can be gauged from the numbers on screen.

That said we have physics, maths and a computer at our disposal, so a better model can be developed.

***
# A Better Model

As an electronics engineer, the energy being put into a flywheel though a periodic source feels very much like a signal being applied to the very simplest of circuits - a two terminal RC circuit:

[[images/rc_circuit.png]]

The switch closes to apply a voltage to the capacitor C through a resistance R. Current through a resistor is directly proportional to the voltage across it (Ohm's Law), but the current into a capacitor is proportional to the rate of change of the voltage - i.e. the first derivative. So we have a first order linear differential equation to solve. Luckily this amounts to solving just y'+y=0 (the natural response or homogeneous equation) and y'+y=V (the forced response or particular equation). Any undergraduate text will show you this is an exponential.

The voltage across the capacitor rises exponentially and then slows down as the target voltage is approached.

This is analogous to the ergo's flywheel accelerating from rest to some top speed dictated by the torque applied through pulling the rope attached to its axle.

Now what if rather than one long strong pull on the rope, we apply a sequence of pulls with short duration? The flywheel will never achieve its full speed before we stop pulling and wait until we can apply the next pull. During that stop time, the flywheel decelerates. This is effectively what we are doing when paddling a kayak - there is a gap between pulls on either side.

Back in the electronic analogy, we're applying short pulses to our RC circuit. If we only apply the voltage 50% of the time, we only achieve an average output voltage which is 50% of our input. This is the steady-state response.

rc.py tries to demonstrate graphically what I've described above.

[[images/rc_response.png]]

With an input amplitude of 1.0, the blue trace averages out at 0.5 because the input is pulsed high and low on alternate time units right up to time=90. The pulses stop and the output value decays back to zero.

The green trace shows a 1.0 input at time 0 and held there until time=50 after which it is removed and the output decays back to zero.

Notice the similarity with the captured results from a short play on the ergo:

[[images/captured.png]]

With some tweaks to equations and damping coefficients it should be possible to arrive a better model for the ergo.