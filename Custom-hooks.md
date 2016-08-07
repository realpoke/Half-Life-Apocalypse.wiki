#Custom hooks

- RoundStart

This hook runs when the game state is zero and players have voted to start by hitting `F4`.

- RoundEnd

To check if the player successfully completed the mission, the mapper has to put a trigger that runs a `lua_run` with the code `hook.call("RoundEnd", 2)`.

This is run when the round ends, it has one argument.

This argument returns a integer as `1`, `2` or `3`.
   1. Is mission failed.
   2. Is mission successfully completed.
   3. Is if the players rtv'ed.