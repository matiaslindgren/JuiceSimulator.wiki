The majority of the instances allocated during runtime are stored via the factory functions of the Box2D World instance, which utilizes the custom [Small Object Allocator](http://google.github.io/liquidfun/Programmers-Guide/html/md__chapter03__common.html#mm) which comes with Box2D.
The state of each graphical entity is stored within a GameItem instance, which is dynamically allocated and owned by a Box2D b2Fixture instance.
The dynamically allocated instances are removed from the b2Fixture instances in the World destructor, prior to the destruction of b2Fixtures in the b2World instance.
The GameItem instances store the initial vertices of the graphical shape in an STL vector and a second set of vertices as an SFML VertexArray (which internally also is an STL vector), on which 2D transformations are applied on.
It could be investigated if both of the vertex arrays actually need to be stored or if one of them could be eliminated.
The dispensing behaviour of the dispensers is implemented using the RadialEmitter class found in the LiquidFun Testbed application.
All dispenser entities are stored in an STL vector owned by the World instance.


