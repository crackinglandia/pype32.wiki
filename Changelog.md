**Changelog**:
----------

 * 24/07/2015: Merged PR by @snemes https://github.com/crackinglandia/pype32/pull/12 Added better error handling for PE directory parsing in order to fix the issue #11 https://github.com/crackinglandia/pype32/issues/11
 * 21/06/2015: Merged PR https://github.com/crackinglandia/pype32/pull/10 Small fixes related to .NET resource handling by @snemes.

 * 15/06/2015: Added CFG (Control Flow Guard) flag parsing. Commit: https://github.com/crackinglandia/pype32/commit/43d0c1acdff93a33207fc91b2af16c3aabac94a8

 * 08/06/2015: Merged PR https://github.com/crackinglandia/pype32/pull/4 Added support for .NET metadata table parsing and .NET manifest resources by @snemes.

 * 28/06/2015: Merged PR https://github.com/crackinglandia/pype32/pull/2 Fix for cases when the .NET streams are not contiguous due to alignment by @snemes.

 * 31/08/2014: Added isNXEnabled(), isASLREnabled() and isSAFESEHEnabled() functions. Parsing IMAGE_LOAD_CONFIG_DIRECTORY.