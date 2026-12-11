---
type: regex
pattern: '(?:^|\n)\s*(?:[-*]|\d+\.)\s[^\n]*(?:\n+\s*(?:[-*]|\d+\.)\s[^\n]*){5}'
match: not_contains
target: last_message
---
