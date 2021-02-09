For each line inside the card a line permission can be set. The permission is coded to the end of a command KeyWord and is surrounded by {}. It contains KEYWORDS and OPERATORS.

- *Please NOTE that Line Permissions are the same as Button Permissions and allow full usage for most nPose notecard KEYWORDS.  We can call this Line Permissions when used inside notecards.*

## OPERATORS (listed in order of their precedence)

| Operator | Description         |
| -------- | ------------------- |
| `!`      | means a logical NOT |
| `&`      | means a logical AND |
| `~`      | means a logical OR  |

Operators may be surrounded by spaces

## KEYWORDS (case insensitive)

| Keyword                           | Description                                                  |
| --------------------------------- | ------------------------------------------------------------ |
| `owner`                           | returns TRUE if the avatar is the object owner                       |
| `group`                           | returns TRUE if the active group of the avatar is equal to the group of the object |
| `seated`                          | returns TRUE if the menu user is seated                                 |
| any integer                       | any integer counts as a seatNumber: returns TRUE if menu user sits on the seat with the number seatNumber |
| any integer                       | any integer followed by ".empty" counts as a seatNumber: returns TRUE if the seat is not occupied with an avatar |
| any string that begins with a "@" | is a macro, which gets recursivly parsed                     |
| any other string                  | counts as a permission registered by a plugin, see [[User Defined Permission]] |

## Examples:

`XANIM{1}|1|npose-storyteller|<0.044, -1.089, 0.983>|<0, 0, 0>`  
The line will only run if the menu user is seated in seat number 1

`XANIM{1 & UDPxyz}|1|npose-storyteller|<0.044, -1.089, 0.983>|<0, 0, 0>`  
The line will only run if the menu user is seated in seat number 1 and UDPxyz evaluates TRUE

`XANIM{1 & !UDPxyz}|1|npose-storyteller|<0.044, -1.089, 0.983>|<0, 0, 0>`  
The line will only run if the menu user is seated in seat number 1 and NOT UDPxyz evaluates TRUE

