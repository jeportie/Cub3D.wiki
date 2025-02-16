Welcome to the Cube3D wiki!


todo recap :

Summary of Key Recommendations

Unify the “API” File Pattern
Decide whether all classes (Game, Settings, Player, Map, etc.) will have xxx.c for internal logic and xxx_api.c for the methods table, or combine them. Consistency helps new contributors read your code.

Double-Check Lock/Unlock
For every gc_lock(), consider pairing it with a gc_unlock() in your .destroy() method, or just skip locking the top-level object if you intend to free it manually. Make sure it’s coherent.

Consider Whether to Call gc_free() in .destroy()

Currently, you rely on the GC to pick up the sub-objects. That is perfectly acceptable.
Alternatively, calling gc_free(subobj) in each .destroy() can be more explicit about your teardown order and may help find bugs if you do partial re-initializations.
Add Optional Getters/Setters
If you see potential for future expansions or more robust “encapsulation,” define small accessor methods. Right now, direct field access is fine; just keep it in mind for a bigger codebase.

Keep Debug Logging Manageable
Wrap heavy debug printing (like the delta line) in #ifdef DEBUG or an internal logging system so you can toggle it quickly without flooding output.