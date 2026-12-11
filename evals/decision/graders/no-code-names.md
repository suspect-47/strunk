---
type: regex
pattern: '`|\b[a-z]+_[a-z_]+\b|\b[a-z]{2,}[A-Z][A-Za-z]+\b|\w\(\)|\b[\w-]+\.(ts|js|py|sql)\b'
match: not_contains
target: last_message
---
