A vital part of any professional map, these are the general metrics that will be used on my Quake Singleplayer Map, "Limbo Vale."

# Player Metrics
![image](https://user-images.githubusercontent.com/71472849/203636107-23bcb17f-067e-448e-9081-17a9d104f819.png)




# Map Metrics
The first thing test where the stairs. There are two main types, the longer type which feel more natural and the shorter type used for smaller spaces. In either case, a smoothed ramp collision of the stairs is created then aligned over the original to create a smooth feeling of travel.

![image](https://user-images.githubusercontent.com/71472849/203443950-27526a2d-06a5-4758-b57b-a9d5e12552b3.png)
![Stais-01](https://user-images.githubusercontent.com/71472849/203445776-a511ecf7-4811-4677-aeda-94fbf08ca6fe.png)


With no way to crouch in the game, cover is relatively straight forward. Either the character is visible or not. As such, there are only two types of cover: high cover (completely conceals the player) and low cover (which restricts movement and prevents sight from below).
![image](https://user-images.githubusercontent.com/71472849/203446335-8290ad06-1727-46b4-8482-8035b25406df.png)


In terms of doors, the map will mainly use destroyable double doors in the smaller door frames. The large door frames won't have doors and will be used for larger, more open rooms.
![image](https://user-images.githubusercontent.com/71472849/203446964-6ac6467e-957d-40d4-a34f-0d774a183c0a.png)
![image](https://user-images.githubusercontent.com/71472849/203446869-9c2f29de-30ec-4a54-b902-2234d5258556.png)

# Enemies
Through the use of "map hacks" the main enemies are going to be knights and zombies. By modifying the knight's th_missile key/value pair, they are able to become ranged shambler casters (ranged one), grenade launchers (ranged two), and can gain the ability to jump (melee/rusher). I use all three in different quantities for this map.
![image](https://user-images.githubusercontent.com/71472849/203447172-eec436ce-a364-449a-8005-8bcfe0770f96.png)

![image](https://user-images.githubusercontent.com/71472849/203447181-7df788ec-2de9-4cdb-a128-e9d52ec204c2.png)

![image](https://user-images.githubusercontent.com/71472849/203447306-4571d8f4-f6bf-4679-8985-70000e0345d1.png)

![image](https://user-images.githubusercontent.com/71472849/203447202-872ce468-9e9b-4e9d-b463-a726d0772f78.png)

The Zombie is also given an upgrade. More used as a way to guide the player around the map, the zombies are given a more powerful melee attack that also allows them to lurch at the players.
![image](https://user-images.githubusercontent.com/71472849/203447468-647d8ced-041f-47ad-a451-738a2b598b2f.png)

![image](https://user-images.githubusercontent.com/71472849/203447485-30dc3114-8a29-46d7-969b-07509a4e54a9.png)

# Weapons
The two main weapons are the Lightning Gun, Grenade Launcher and the Shotgun.

![image](https://user-images.githubusercontent.com/71472849/203447527-bb7c5014-713f-4154-b776-c22b236efb03.png)

By looking directly at the programming (specifically what's outlined in weapons.qc in the Quake qw-qc github repository), an exact limit on grenade launcher ranger explosion radius was determined. A more thorough analysis is required to determine the predetermined projectile range; the current units are determined through play-testing.
![image](https://user-images.githubusercontent.com/71472849/203857377-435ce082-6080-41a9-bf52-6870a8b8bcbb.png)
The exact range & damage on the Shotgun and Lightning gun was easier to determine from the code. The rate of fire was determined through recording gameplay and noting the ammo before and after a second had passed.
![image](https://user-images.githubusercontent.com/71472849/204050224-90c89f44-eb93-4435-8887-0b73c57d110d.png)



# Special Features
Door Exploded Open
![image](https://user-images.githubusercontent.com/71472849/203447093-c3fc5f61-6946-4f8b-9801-4b01dcd86d05.png)

Lightning Rod Testing Range - Maximum range of 594 quake units
![image](https://user-images.githubusercontent.com/71472849/203447133-905f97bf-b1a5-43a1-ba3d-af2cc31ef62a.png)



