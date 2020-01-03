# Testflüge

2019.01.01:
- Tested velocity-commands in Land-Mode: Result: Not doesn't affect the landing process
- Tested precision-landing commands in Land-mode Result: doesn't affect the landing process, but actually should. Further investigation needed
-16:00 Added altitude in landing-command.
However: Copter won't start in guided mode because of "bad EKF"(->velocity_horiz=off and pos_horiz_abs=off) and "GPS Glitches". 

2019.01.02:

11:00
- Herr Groß meinte, dass das GPS erstmal Daten bekommen muss, um zu wissen wo es ist. Deshalb haben wir es für ca. 1,5h auf das Dach des SFZ gestellt (15-16 aktive Satelliten).
Ergebnis:-> beim Flug (13:00 Uhr) danach (mit verdeckter Sicht durch Gebäude) stetig 9-12 Satelliten. Muss nochmal verifiziert werden, jedoch manchmal "WRN PreArm: GPS and AHRS differ by 10m". Could be an bug of Ardupilot v3.5.7 (look [here](https://discuss.ardupilot.org/t/arm-prevented-by-gps-and-ahrs-differ-by-x-xx-m-error-message/29531/3).
Changed "EK2_Alt_Source" to 2 (GPS) from 0 (Baro). Needs to be evaluated.
- 1. Tested Precision-Loiter mit Switch -> works. Altitude needed in message. 

- 2. Tested velocity commands in Land-mode: no effect