# Coding Standards

## Formatting
- No formatting conventions.

## Naming Conventions
- **File names:** camelCase  
- **Directory names:** snake_case  
- **Functions & variables:** camelCase  
- **Constant variables:** ALL_CAPS  

## Braces and Parentheses
- The first brace of the function is placed at the end of the function signature.
- The closing brace is on its own line.  

**Example:**
```javascript
signUp() {
  // logic
}
```

## Comments
- Comments are only added to code lines that may be ambiguous.

## Error Handling
- Implement proper error handling with logs detailing what went wrong
- All exceptions are caught and handled appropriately 
- Server errors are descriptive and use correct status codes

## Repository File Structure
```plaintext
Hands-Up
|__ ai_model
		|__ data
|__ backend
	|__ api
		|__ controllers
			|__ node_modules

		|__ database
|__ frontend
	|__public
	|__src
		|__ components
			|__ context
		|__ hooks
			|__ pages
			|__ utils
	|__node modules
|__ tests
	|__unit
		|__ api
			|__ ui 
```