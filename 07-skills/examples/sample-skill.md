# Code Review Checklist

Before approving any code change, verify:

## Security
- No SQL injection or XSS vulnerabilities
- No hardcoded secrets or credentials in source code
- Proper authentication and authorization checks on all endpoints
- Input validation on all user-supplied data
- CSRF protection on state-changing requests

## Quality
- Code follows project style guide and conventions
- Functions are concise (under 30 lines where possible)
- No magic numbers — use named constants
- Error handling is comprehensive (no swallowed exceptions)
- No commented-out code without explanation

## Testing
- New functionality has corresponding unit tests
- Edge cases are tested (empty input, large input, invalid input)
- No skipped tests without a justification comment
- Integration tests for API endpoints

## Performance
- No N+1 database queries
- Appropriate data structures used
- No unnecessary synchronous operations where async would work

## Documentation
- Public APIs are documented
- Complex logic has inline comments
- README updated if behavior changed
