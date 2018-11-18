The Frischen project is dealing with German railway signal engineering principles, but the software is written with variables and other values named in English. Since the railway signalling and interlocking principles differ (sometimes significantly) between Germany and English-speaking countries, this glossary has been set up to translate terms and explain their meaning in the German system in English.  Where appropriate, links to Wikipedia or other sources are given.


# Glossary

## Begriff see Signalbegriff

## Fahrstraße – Route

Within a station, turnouts are locked by setting a route in the signal tower. In mechanical signal towers, the mechanical interlocking locks the turnout levers when the route lever (Fahrstraßenhebel) is engaged. The signal lever can not be pulled before the appropriate route lever has been set.


## Felderblock – Segment Block Apparatus

Up until the 1870ies, railways in Germany used timetable and train order operation to ensure safety. With increasing traffic, it became clear that a technical system would be needed to allow running trains with higher frequencies while still ensuring safety. [Carl Ludwig Frischen](https://de.wikipedia.org/wiki/Carl_Ludwig_Frischen) was an accomplished telegraph engineer, when [Siemens & Halske](https://en.wikipedia.org/wiki/Siemens_%26_Halske) hired him to help develop railroad signalling and safety equipment. He invented the segmented block apparatus in 1871, and perfected the system over the next twenty years.

In a regular setting, two block apparatus, one at each end of the line, work together to coordinate the state of a permission to proceed or similar between two signal towers.

The block apparatus contains an operating lever on top, a lever bar that is pushed down by the lever, a locking bar that is pushed down by the lever bar, a lock, and an AC electric motor connected to an indicator disk and the lock. By pushing the lever and turning the crank inductor, the AC motor is turned, the indicator disk rotates, and the lock engages the locking bar, holding it in the down position, while the lever bar moves back up again when the lever is released. The motor is connected to a second block apparatus at the far end of the line, and as the crank is turned, both motors operate in unison. When locking the local block apparatus as described, the remote apparatus turns the opposite direction, unlocking its locking bar and returning it to the upper position.

The main purpose of the locking bar is to mechanically engage interlocking elements elsewhere in the signal tower. Additionally, through contacts linked to both the lever bar and the locking bar, electrical functions can be activated or deactived depending on the state of the block apparatus.

In a typical signal tower, multiple block apparatus are combined into a larger enclosure, the Blockaufsatz. Each block apparatus form a segment in this standardized enclosure, which is available with two, three, six and eight segments (spaces for block apparatus).


## Hilfshandlung – Substitute Procedure

In the course of normal operations, the signal tower ensures that no dangerous situation can arise from operating the signal tower. In case of some technical problem or an operational mistake, this means that the signal tower will not allow a signal to be set to proceed aspect, hindering train operations. In this case, substitute procedures are available to override some of the safety mechanism in the signal tower, to get the train going in spite of these problems. Safety of the train movement now rests solely with the signalman.

To ensure proper accountability, the use of most substitute procedures requires an entry in the tower logbook, stating the time the procedure was employed, as well as the reason for employing it. Levers, buttons, etc. that are involved in these alternate procedures have a seal that must be broken to use the device (in older mechanical signal towers) or a counter that counts each activation. If there is a counter, the number has to be recorded in the logbook as well.

On shift change, the incoming signalman has to verify all seals, and check counters against logbook entries.


## Signalbegriff – Signal Aspect

Germany has had a number of signal aspect systems over the course of its railway history, each defining a set of aspects and other signals. In Frischen, we're concentrating on the system as employed from about 1900, the HV system.

In the [HV system](http://www.stellwerke.de/signal/deutsch/hv.html), these signal aspects are commonly used:

Home signal:
* Hp0: Stop for trains and shunting units (1956 definition)
* Hp1: Proceed with full speed.
* Hp2: Proceed with reduced speed.
* Zs1: Alternate signal. If the home signal cannot be set to Hp1 or Hp2, the signalman can use a substitute procedure to set the alternate signal. This allows the engineer to proceed with reduced speed until the next home signal.

Distant signal:
* Vr0: Expect to stop at home signal (Hp0). If a distant signal is mounted on the same mast as a home signal, and that home signal is showing Hp0, the distant signal is turned off regardless of it's home signal aspect.
* Vr1: Expect to proceed at full speed at home signal (Hp1)
* Vr2: Expect to proceed at reduced speed at home signal (Hp2)

Shunting signal:
* Hp0 or Sh0: Stop for trains and shunting units.
* Sh1: Shunting units can proceed.


## Streckenblock – Line Block

In the German line [block system](https://en.wikipedia.org/wiki/Signalling_block_system), two signal towers are using a block interlocking apparatus (Felderblock) to ensure that there always is at least one signal showing a danger aspect in between two trains, and that a signal can only be changed to a proceed aspect if the line up to the next signal is not occupied by another train.


## Streckentastensperre – Line Clearance Lock

In the German Streckenblock line interlocking system, a clearance lock stops the signalman from clearing the line block at the block end apparatus (Blockendfeld) before a train has passed.


## Weiche – Turnout

In Frischen, we use [_turnout_](https://en.wikipedia.org/wiki/Railroad_switch) to avoid confusion with the programming language construct `switch`.


## Wiederholungssperre – Repetition Lock

To avoid two train movements on a single permission (such as setting a signal to the proceed aspect twice in a row), a repetition lock engages after the first operation, and prohibits any subsequent operation until reset. 


## Zugschluß – End-of-Train Device

To verify that a train is complete and has not been split accidentially, the last vehicle is marked with an end-of-train device. In Germany, this is one or two red lights, or one or two red-white signs Zg2.


## Zugschlußstelle – End-of-Train Observation Point

The point from which a signalman is able to observe the end-of-train marking of a train. Typically this is the signal tower, but might be located elsewhere. Observing the last car is required before returning the signal lever to the danger aspects, and before the line block can be cleared.