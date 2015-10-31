# Questions:

1) How is state communicated?  Will the opposing player be alerted with the commands of the other player?  Or is it all using command 'P' and command 'W'?  Can we call command 'P' and 'W' at any time (not count as a turn)?  I'm a bit concerned because our state needs some concept of when the walls were built to know in how many turns the next wall will be built.  Perhaps before each turn you could send location and wall info to both prey and hunter?

2) Can a hunter build a wall and delete a wall in the same move?  If so, would that be two calls to the server, or just stuff it all in one JSON blob?

