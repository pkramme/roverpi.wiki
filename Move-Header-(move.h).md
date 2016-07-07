# Move Header
## move.h
Activates or deactivates forward, backward, left and right pins. Also contains variables containing the status of these pins.

***
### Functions:
- _`int`_ `forward_set(int)` - Sets forward pin to High (1), Low (0) or switches it (2) | Returns 0
- _`int`_ `forward_status(void)` - Returns forward pins status | Returns 0 if Low, 1 if High
- _`int`_ `backward_set` - Sets backward pin to High (1), Low (0) or switches it (2) | Returns 0
- _`int`_ `backward_status`
- _`int`_ `left_set` - Sets left pin to High (1), Low (0) or switches it (2) | Returns 0
- _`int`_ `left_status`
- _`int`_ `right_set` - Sets right pin to High (1), Low (0) or switches it (2) | Returns 0
- _`int`_ `right_status` 

### Variables:
- `forward_state`
- `forward_init`
- `backward_state`
- `backward_init`
- `left_state`
- `left_init`
- `right_state`
- `right_init`