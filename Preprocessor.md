To support mods that may not want to depend on the extender but want to take advantages of its features when available, two "preprocessor" constructs are provided that allow conditional compilation of code when the extender is present / not present.
To make use of this feature, enable the `PreprocessStory` variable in [your extension config](extension-setup).

The first construct allows defining code that only runs when the extender is loaded. To achieve this, the block comment `/* ... */` is tagged so the extender can uncomment the code during compilation if it is present.
Syntax:
```c
/* [OSITOOLS_ONLY]
// Code in this block is normally commented out; however,
// the leading and trailing comment tags are removed if
// the extender is present.
IF
Whatever()
THEN
DB_NOOP(1);
*/
```

The second construct is the opposite, i.e. it only removes code when the extender is loaded.
Syntax:
```c
// [BEGIN_NO_OSITOOLS]
// This code is executed if the extender is not loaded.
// With the extender, the code between "// [BEGIN..." and "// [END..." is removed entirely.
IF
Whatever()
THEN
DB_NOOP(1);
// [END_NO_OSITOOLS]
```

Example usage:
```c
IF
TextEventSet("preprocessor")
THEN
/* [OSITOOLS_ONLY]
DebugBreak("This code only runs if OsiTools is loaded");
*/
DebugBreak("This always runs");
// [BEGIN_NO_OSITOOLS]
DebugBreak("This only runs if OsiTools is *NOT* loaded");
// [END_NO_OSITOOLS]
```