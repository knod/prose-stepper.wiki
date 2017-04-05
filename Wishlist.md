# Wishlist
_Improvements brainstorms_

## Development Ideas
- Hand in full text instead of parsed arrays
  - Develop another package - a JIT parsing, with caching, module
  - Allow parser plug-and-play for other parsers
- Allow changing of text/arrays during runtime
- Develop a package for stepping through any number of nested arrays
- Add ability to hand in multiple incrementations at a time (sentence and word and fragment)
- Config to loop infinitely - backwards to end or forwards to start
  - Some suggest backwards only available on first call
- Config for no limit on fragment increment at word boundary (right now, moving forward 100 fragments only moves forward one word). Would this lead to unexpected behavior?
- Config for -1 at any parent array level to go back to start of array (if needed) before going to the previous sibling array
- Explicit way to get to start of specific array level if desired
  - Reset nested arrays to first position when sent to the start of a specific array level?
  - Config for creating those jumps automatically in backward navigation (as is now the case for sentences)?

## Questions
- Add further stepping?
  - paragraph
  - page
  - chapter
- Allow -1 at the beginning of a `sentenceArray`/collection to loop around to the end?
- Should [0, 0, 0] mean get the current fragment, or get the first fragment in the current word?
- As for sentences, should a change value of -1 for a word ([0, -1, 0]) first go to the start of the current word (when in the middle of that word), or should it go to the previous word?
- When `state.minSeparatorLength` is changed to null, should this object use the last valid `state.minSeparatorLength` value or its own original default value?
- Allow setting/changing of `state` object after creation?

## Code Improvements
- Refactor `._stepFragment()` so that `.rawWord` isn't changed invisibly
