---
'@radix-ui/react-announce': patch
'radix-ui': patch
---

Fixed a bug where `Announce` threw a `SyntaxError` when `aria-relevant` had more than one value, such as `additions text`.
