# Claude Code Instructions for flatpickr

## Project Overview

flatpickr is a lightweight, powerful JavaScript datetime picker. The codebase is written in TypeScript and compiled to JavaScript.

## Development Commands

```bash
npm install          # Install dependencies
npm run build        # Build the project
npm test             # Run all tests (typecheck + unit tests)
npm run test:unit    # Run Jest unit tests only
npm run test:typecheck  # Run TypeScript type checking only
npm run fmt          # Format code with Prettier
npm start            # Start dev server with hot reload
```

## Project Structure

- `src/` - Source TypeScript files
- `__tests__/` - Jest test files
- `config/` - Build and test configuration
- `dist/` - Built output (generated)

## Test Writing Guidelines

When writing tests for this project, follow these principles:

### DO: Test Behavior, Not Implementation

- Test what the code **does**, not how it looks
- Verify inputs produce expected outputs
- Test user interactions and their effects
- Test edge cases and error conditions

### DON'T: Write Superficial Tests

Never write tests that only check:
- Whether code/markup exists in the DOM
- Whether a class or function is defined
- Whether a file contains certain text
- Whether elements have specific attributes without testing their effect

### Good Test Examples

```typescript
// GOOD: Tests actual date parsing behavior
it("should parse ISO8601 dates correctly", () => {
  createInstance({ defaultDate: "2007-03-04T21:08:12" });
  expect(fp.selectedDates[0].getFullYear()).toEqual(2007);
  expect(fp.selectedDates[0].getMonth()).toEqual(2);
});

// GOOD: Tests user interaction produces expected result
it("should select date when clicked", () => {
  createInstance();
  fp.open();
  simulate("click", fp.days.childNodes[15], { which: 1 }, MouseEvent);
  expect(fp.selectedDates.length).toBe(1);
});

// GOOD: Tests API method works correctly
it("should clear selected dates", () => {
  createInstance({ defaultDate: "2016-01-20" });
  expect(fp.selectedDates.length).toBe(1);
  fp.clear();
  expect(fp.selectedDates.length).toBe(0);
});
```

### Bad Test Examples

```typescript
// BAD: Only checks if element exists, doesn't test behavior
it("should render calendar", () => {
  createInstance();
  expect(fp.calendarContainer).toBeTruthy();
});

// BAD: Only checks DOM structure, not functionality
it("should have day elements", () => {
  createInstance();
  expect(fp.days.childNodes.length).toBeGreaterThan(0);
});

// BAD: Checks attribute without testing its effect
it("should have correct class", () => {
  createInstance({ static: true });
  expect(fp.calendarContainer.classList.contains("static")).toBe(true);
});
```

### Test Structure

Tests should follow this pattern:
1. **Arrange**: Set up the test conditions (create instance with specific config)
2. **Act**: Perform the action being tested (user interaction, API call, etc.)
3. **Assert**: Verify the expected outcome (state changes, output values, etc.)

### When to Write Tests

Write tests when:
- Adding new features or options
- Fixing bugs (add a test that would have caught the bug)
- Modifying existing behavior

Don't write tests that:
- Duplicate existing test coverage
- Test trivial getters/setters
- Only verify that code was rendered without testing its function
