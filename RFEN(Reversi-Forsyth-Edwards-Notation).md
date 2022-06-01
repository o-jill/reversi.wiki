RFEN describes stones on the board.  
c.f. FEN in chess(https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation)

format:  
"rank1/rank2/rank3/rank4/rank5/rank6/rank7/rank8 turn"

- rank: count number of stones(or blanks) in a rank.
- numbers: Number of consecutive blank cells.  
  1 means 1 blank cell. 8 means all 8 cells in a rank are blank.
- A ~ H: Number of consecutive black stones.  
  A means 1 black stone. H means 8 consecutive black stones.
- a ~ h: Number of consecutive white stones.  
  a means 1 white stone. h means 8 consecutive white stones.
- turn: b for black's turn, w for white's turn or f for finished(no more moves).

ex. initial position is "8/8/8/3Aa3/3aA3/8/8/8 b".  
black's turn.  
|1|2|3|4|5|6|7|8| |
|-|-|-|-|-|-|-|-|-|
| | | | | | | | |1|
| | | | | | | | |2|
| | | | | | | | |3|
| | | |b|w| | | |4|
| | | |w|b| | | |5|
| | | | | | | | |6|
| | | | | | | | |7|
| | | | | | | | |8|

ex. "H/h/G1/1g/A2B2A/1b2b1/cD1/Ce w"  
white's turn.  
|1|2|3|4|5|6|7|8| |
|-|-|-|-|-|-|-|-|-|
|b|b|b|b|b|b|b|b|1|
|w|w|w|w|w|w|w|w|2|
|b|b|b|b|b|b|b| |3|
| |w|w|w|w|w|w|w|4|
|b| | |b|b| | |b|5|
| |w|w| | |w|w| |6|
|w|w|w|b|b|b|b| |7|
|b|b|b|w|w|w|w|w|8|

