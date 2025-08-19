## Coding Standards

### Formatting
- No specific formatting conventions are enforced.

### Naming Conventions
- **File names**: `camelCase`
- **Directory names**: `snake_case`
- **Functions and variables**: `camelCase` and `snake_case`
- **Constant variables**: `ALL_CAPS`

### Braces and Parentheses
- The first brace of a function is placed at the end of the function signature, and the closing brace is on a new, separate line.
- Example:

```javascript
signIn() {
  // logic
}
```
### Comments
- Comments are only added to code lines that may be ambiguous.

### Error Handling
- Implement proper error handling with logs that detail what went wrong.

- All exceptions must be caught and handled appropriately.

- Server errors must be descriptive and use correct HTTP status codes.

### Repository File Structure
The repository should adhere to the following file structure:

```
Hands-Up 
├── ai_model 
│ ├── jz_model
│ ├── llm
│ ├── models
│ ├── pre_processing
│ ├── processed_data
│ └── words
├── backend
│ ├── api
│ │ ├── controllers
│ │ ├── models
│ │ ├── routes
│ │ └── utils
│ └── database
│ └── sql
├── cypress
│ ├── fixtures
│ ├── integration
│ ├── screenshots
│ └── support
├── diagrams
├── frontend
│ ├── build
│ ├── public
│ └── src
│   ├── components
│   ├── context
│   ├── hooks
│   ├── images
│   ├── media
│   ├── pages
│   ├── utils
│   └── videos
└── tests
  ├── coverage
  ├── mocks
  └── unit
    ├── api
    │ ├── auth
    │ ├── learn
    │ └── user
    └── ui
```