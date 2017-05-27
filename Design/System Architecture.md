The central part of the project is the World class, which extends on the physical state of the b2World instance by the graphical representations of its objects.
Since [LiquidFun] does not provide any rendering capabilities and [SFML] does not provide any physics simulation capabilities, the main focus of this project is to neatly provide a bridge across these two libraries and implement functionality for creating entities which are both physical and can be rendered.
The approach chosen for this project was to utilize the existing, optimized data allocation capabilities of Box2D, on top of which [LiquidFun] is built, for storing all the entities, including their graphical representation.
The graphical representation of each entity is allocated on the heap and released manually when the World class is destroyed.
Before more sophisticated game logic with more interaction can be implemented, it might be desirable to further generalize the way entities are modeled.


