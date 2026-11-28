# Principles

1. One bright element per screen; quiet chrome around it.
2. Tokens only. A folder's brand is its tokens.
3. Accessible by default: WCAG 2.2 AA is the floor.
4. Thumbs first on mobile.
5. Forms respect people.
6. Shared state lives in the URL.
7. Motion explains, never decorates.
8. If a screen could belong to any product, it is not done.
9. Tokens use shadcn/ui's names (`background`, `foreground`, `primary`, `muted-foreground`, …), so registry components drop in unchanged. A folder's brand changes the values, never the names.
10. Language by audience. Code, comments, commits and dev docs are in English. Everything a user reads lives in locale message files, never in components, and the user can choose the language. The default is the user's market language (PT-BR for Brazil folders), picked from the browser when it is clear.
11. Theme follows the device by default. Light and dark are both first-class, and the user can override the theme.
