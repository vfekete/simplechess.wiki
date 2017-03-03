### SimpleChess

A friend of mine asked me, whether I could write a simple chess in Java. I'm not a big java fan nor active programmer in Java, so I looked at it as a challenge. Game did not need to contain any AI, just a player against player.

Implemented things:
* Main screen, game screen
* Load/Save of a game (custom format)
* Play 1 vs 1 (time unlimited)
 * no en passant
 * no check whether king was in check before castling
 * when peasant reaches the end, you cannot change it to different figure
 * no test for check/checkmate/stalemate/gardez (e.g. opponent can move with any figure)
 * few bugs for sure

<div>
<img src="http://nova.dnp.fmph.uniba.sk/~fekete/simplechess_main.png" width="250px" align="left"/>
<img src="http://nova.dnp.fmph.uniba.sk/~fekete/simple_chess_game.png" width="250px" align="left"/>
</div>

