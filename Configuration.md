There are various different ways to modify the capabilities of the Locator Map.

# Structure Key
`structure_key` is used to define which structure you would like to locate. If it is a vanilla minecraft structure, it's name should start with `minecraft:`. Structures from other datapacks or mods can also be located, with the condition that the proper namespace is specified (e.g. in order to locate the "Invertedtower" structure from Cobblecore, it should be created with the following command:
`/give @s locatormaps:locator_map[locatormaps:structure_key="cobblecore:invertedtower"]`
The provided map should function as intended:
![2025-05-14_20 48 02](https://github.com/user-attachments/assets/ade45a8a-865a-400d-afe2-11d176e82f0b)
![2025-05-14_20 49 07](https://github.com/user-attachments/assets/f48424d1-4b94-4bb9-971a-5a80638ea341)

**Please note** that in the case of structures existing in another dimension, the map will obviously **not function**. Here in this image, I am attempting to locate a Desert Pyramid, but since I am in the Nether, it is not working:
![image](https://github.com/user-attachments/assets/9bfc9dde-3e08-414e-af10-401b9694400f)

# Locator Range
Fairly self explanatory. Specifies how many chunks around the player the map may search before failing. The default is a radius of **20,000** chunks, if undefined. You may specify it like so:

`/give @s locatormaps:locator_map[locatormaps:locator_range={range}]`

Again, note that if the Structure Key is not specified, the map will not function.

# Map Show Coordinates
This specifies if the map should display the coordinates of the structure. If enabled, it will display in the description of the map the X and Z coordinates of the located structure. If disabled, the coordinates will not be shown. Coordinates are shown by default. This can be set like so:

`/give @s locatormaps:locator_map[locatormaps:map_show_coords={true/false}]`

# Allow Duplicate Finds
Controls whether or not this Locator Map can create a map to a structure that has already been located. By default, this is false, as it allows any subsequent locator maps to find new structures, to prevent the same structure from being mapped more than once. If enabled, any Locator Map used will always point to the same structure if it is the closest one. It can be set like so:

`/give @s locatormaps:locator_map[locatormaps:allow_duplicate_finds={true/false}]`

By default if you use a map in the same location with allow duplicate finds set to false, each map will point to a different structure:

***

![Screenshot 2025-05-14 203429](https://github.com/user-attachments/assets/df2aa459-3a90-4ee1-b925-174689cd5877)
![Screenshot 2025-05-14 203524](https://github.com/user-attachments/assets/d57bda45-a17f-4490-9113-0b9d57510d37)
![Screenshot 2025-05-14 203530](https://github.com/user-attachments/assets/6b43f944-54ac-4082-a2ba-a84d27c44911)



