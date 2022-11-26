Finding metrics that feel comfortable to a player can only take a designer so far. To truly understand what Quake is capable of, I felt the need to look closer at the source code.

(This wiki page will be based off the official QuakeWorld QuakeC code available on this GitHub link: https://github.com/id-Software/Quake)


# Stairs
This section will heavily reference the code in _pmove.c_, _pmove.h_, and _mathlib.c_ located in Quake/QW/client.

Step height is defined as 18 quake units:

![image](https://user-images.githubusercontent.com/71472849/203652414-c1c12b11-ae5e-4151-9642-913903079642.png)

This is the code that determines the upward movement of a player on stairs:

![image](https://user-images.githubusercontent.com/71472849/203652473-31e99b91-5b0f-467e-90c3-f1bcdd99fa35.png)

Based on this line of code, the only parameter for being able to move upward is that step size does not exceed 18 quake units. That means there is no steepness that is tested for. Theoretically, it would allow for a 1x18 unit stairs:

![image](https://user-images.githubusercontent.com/71472849/203660023-d7be2bab-950f-4190-beaa-7e416502f08e.png)

![alt text](https://github.com/Xylorific/Limbo-Vale/blob/main/Stairs.gif)

Or in essences, a ladder:

![image](https://user-images.githubusercontent.com/71472849/203672833-96a10019-2e0a-41ab-9fde-76a06e68ff54.png)
 
***NOTE:** the best use for this technique is to put a clip texture over the climbable surface, then place another brush behind the climbable one. This allows any surface to appear climbable.