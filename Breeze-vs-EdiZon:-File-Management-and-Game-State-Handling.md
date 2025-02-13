Here is the only significantly different aspect (aside from Breeze offering many more features):

EdiZon uses a single file for all actions. Whether you dump to a file or perform a diff operation, the same file is overwritten each time, meaning previous data is lost.

Breeze, on the other hand, creates a separate file for each search. For example:

    Dump to file 1
    Diff from file 1 to file 1(00)
    Diff from file 1(00) to file 1(01), and so on.

To simplify things, Breeze automatically names the first file 1 if one does not already exist. Subsequent search files are automatically named with (00) or (??+1) to maintain an organized sequence.

Both tools store address-value pairs in their files. The value represents what was in memory at the time of the search. However, for memory dump diffs, there's a key difference: instead of storing the current memory value, Breeze records the value from the dump itself.

Another important difference is in the way Breeze handles game states (A, B, C). Each search corresponds to a specific game state:

    State A is the initial state, where you dump the game’s memory.
    State B represents the game after making some changes (e.g., moving to a different level or altering a variable), and you perform a diff from State A to State B.
    State C captures the game after further changes, and you perform a diff from State B to State C.

One extra search is needed when you start with a dump:

    EdiZon: Dump (play game) → Diff (play game) → Diff
    Breeze: Dump (play game) → Diff → Diff (play game) → Diff"


Breeze store a screen shot of the game state which you can see as the background if you turn on the option

    Dump to file 1 (this file has Picture A, the initial game state)
    Play game and the memory now change
    Diff from file 1 to file 1(00) (this file has Picture A, the game state before changes) the file has the address that changed and the data from A
    Diff from file 1(00) to file 1(01) (this file has Picture B, the game state after changes) the file has the address that changed and data from B
