
# First ideas

How is that example a Model of a chessboard?

Because it has 2 dimensions, so we have 8 arrays with 8 values each for a total of 64 values in the board. Each piece has 2 values, 2 dimensions,first for vertical position in the board and second for horizontal position in the board.

What are the representations of the pieces?

The first letter of the name of each piece. R for rook (torre), N for Knight(caballo), B for bishop (alfil), Q for queen (reina), K for king (rey) and P for pawn (peon).
Those are the values of the arrays.

What attributes of the pieces are represented?
The name of the pieces K, Q, N, etc.

What attributes of the board are represented?
They should be the arrays in the board.

How are moves recorded on the board?
What should happen when a piece is captured?


````
var board = [ 
  ['R','N','B','Q','K','B','N','R'],
  ['P','P','P','P','P','P','P','P'],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  ['p','p','p','p','p','p','p','p'],
  ['r','n','b','q','k','b','n','r'] ];

console.log(board.join('\n') + '\n\n');

// Move King's Pawn forward 2
board[4][4] = board[6][4];
board[6][4] = ' ';
console.log(board.join('\n'));
Here is the output:

R,N,B,Q,K,B,N,R
P,P,P,P,P,P,P,P
 , , , , , , , 
 , , , , , , , 
 , , , , , , , 
 , , , , , , , 
p,p,p,p,p,p,p,p
r,n,b,q,k,b,n,r

R,N,B,Q,K,B,N,R
P,P,P,P,P,P,P,P
 , , , , , , , 
 , , , , , , , 
 , , , ,p, , , 
 , , , , , , , 
p,p,p,p, ,p,p,p
r,n,b,q,k,b,n,r
````