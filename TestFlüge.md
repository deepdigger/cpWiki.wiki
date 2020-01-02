# Testflüge

2019.01.01:
- Tested velocity-commands in Land-Mode: Result: Not doesn't affect the landing process
- Tested precision-landing commands in Land-mode Result: doesn't affect the landing process, but actually should. Further investigation needed
-16:00 Added altitude in landing-command.
However: Copter won't start in guided mode because of "bad EKF"(->velocity_horiz=off and pos_horiz_abs=off) and "GPS Glitches". 