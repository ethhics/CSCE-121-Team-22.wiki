# TileUID (static int)
A unique identifier for individual tiles. Prevents two tiles of the same type from being confused. Because it is static, changes to TileUID will not show up when creating tiles.

# TileType (enum)
Defines all types of tiles and their corresponding character

ZERO = '0', ONE = '1', PLUS = '+', LPAREN = '(', RPAREN = ')', etc.

# Tile (class)
Defines a tile as having a type and value (from tiletype)
## Constructors
### Tile(TileType t)
Constructs a Tile with the given TileType. UID is assigned from the current TileUID value.
## Methods
### TileType getType()
Returns the Tile's TileType.
### char getValue()
Returns the character associated with the Tile's TileType.
### int getUID()
Returns the UID of the Tile.

# Tileset (class)
Defines a group of Tiles. Its value can be calculated using the calculator code.
## Constructors
### Tileset(int n)
Constructs a random group of *n* Tiles, following specific rules for playability.
## Methods
### vector<Tile\*> getTiles()
Returns the internal Tile pointer vector.
### void swap_tiles(Tile&amp; t1, Tile&amp; t2)
Swaps the two Tiles specified, assuming they are located in the Tileset..
### string getValueString()
Returns the string value of the Tileset by concatenating all Tiles in their current order.
### double getValueDouble()
Inputs getValueString() for the Tileset into the calculator. Assuming the Tiles are arranged in a correct expression, its result will be returned. Otherwise, 0 will be returned.