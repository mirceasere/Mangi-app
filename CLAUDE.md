# CLAUDE.md - AI Assistant Guide for Mangi-app

> **Last Updated**: 2025-11-23
> **Repository**: mirceasere/Mangi-app
> **Status**: Initial Setup

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Testing Guidelines](#testing-guidelines)
6. [Deployment Process](#deployment-process)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)

---

## 🎯 Project Overview

### Purpose
Mangi-app is currently in its initial setup phase. This document will evolve as the project grows.

### Tech Stack
*To be documented as project develops*

### Architecture
*To be documented as project develops*

---

## 📁 Codebase Structure

```
Mangi-app/
├── .git/                 # Git version control
└── CLAUDE.md            # This file
```

### Directory Organization (Template)

As the project develops, the structure may include:

```
Mangi-app/
├── src/                 # Source code
│   ├── components/      # Reusable components
│   ├── services/        # Business logic and API services
│   ├── utils/           # Utility functions
│   ├── types/           # TypeScript type definitions
│   └── config/          # Configuration files
├── tests/               # Test files
├── docs/                # Documentation
├── public/              # Static assets
├── scripts/             # Build and deployment scripts
└── config/              # Configuration files
```

### Key Files to Know

*To be updated as the project develops. Typically includes:*
- Configuration files (package.json, tsconfig.json, etc.)
- Entry points (main.ts, index.ts, App.tsx, etc.)
- Environment configuration (.env, .env.example)
- Build configuration (vite.config.ts, webpack.config.js, etc.)

---

## 🔄 Development Workflows

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd Mangi-app

# Install dependencies (once project is set up)
# npm install
# or
# yarn install

# Start development server
# npm run dev
# or
# yarn dev
```

### Git Workflow

#### Branch Naming Convention
```
feature/<description>    # New features
bugfix/<description>     # Bug fixes
hotfix/<description>     # Urgent production fixes
refactor/<description>   # Code refactoring
docs/<description>       # Documentation updates
test/<description>       # Test additions/updates
```

#### Current Development Branch
- **Feature Branch**: `claude/claude-md-mibx0lo0afbsww82-01DSgQWvgJDRWkELFo4H5PqK`
- Always develop on designated feature branches
- Commit frequently with clear messages
- Push to the specified branch when changes are complete

#### Commit Message Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**: feat, fix, docs, style, refactor, test, chore

**Example**:
```
feat(auth): add user login functionality

- Implement JWT authentication
- Add login form validation
- Create auth service

Closes #123
```

### Code Review Process

1. **Self-review**: Review your own changes before committing
2. **Automated checks**: Ensure all tests and lints pass
3. **Documentation**: Update relevant documentation
4. **PR description**: Clearly describe what and why

---

## 📝 Key Conventions

### Code Style

#### General Principles
- **DRY (Don't Repeat Yourself)**: Avoid code duplication
- **KISS (Keep It Simple, Stupid)**: Prefer simple solutions
- **YAGNI (You Aren't Gonna Need It)**: Don't add features prematurely
- **Single Responsibility**: Each function/class should do one thing well

#### Naming Conventions
```typescript
// Variables and functions: camelCase
const userName = 'John';
function getUserData() {}

// Classes and interfaces: PascalCase
class UserService {}
interface UserData {}

// Constants: UPPER_SNAKE_CASE
const MAX_RETRY_COUNT = 3;
const API_BASE_URL = 'https://api.example.com';

// Files: kebab-case or PascalCase (depending on content)
// Components: UserProfile.tsx
// Utilities: api-client.ts
// Services: user-service.ts
```

#### File Organization
- One main export per file
- Group related functionality together
- Keep files focused and under 300 lines when possible
- Use index files for clean imports

### Error Handling

```typescript
// Prefer specific error types
class ValidationError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'ValidationError';
  }
}

// Always handle errors appropriately
try {
  await riskyOperation();
} catch (error) {
  if (error instanceof ValidationError) {
    // Handle validation error
  } else {
    // Handle unexpected error
    logger.error('Unexpected error:', error);
    throw error;
  }
}
```

### Comments and Documentation

```typescript
/**
 * Fetches user data from the API
 * @param userId - The unique identifier for the user
 * @param options - Optional fetch configuration
 * @returns Promise resolving to user data
 * @throws {ApiError} When the API request fails
 */
async function fetchUser(
  userId: string,
  options?: FetchOptions
): Promise<UserData> {
  // Implementation
}

// Use inline comments only when the logic isn't self-evident
// Avoid obvious comments like: const x = 5; // Set x to 5
```

### Security Best Practices

- **Never commit secrets**: Use environment variables
- **Validate input**: Always validate and sanitize user input
- **SQL Injection**: Use parameterized queries
- **XSS Protection**: Sanitize output, use frameworks' built-in protections
- **CSRF Protection**: Implement CSRF tokens for state-changing operations
- **Authentication**: Use secure, established libraries
- **Dependencies**: Regularly update and audit dependencies

---

## 🧪 Testing Guidelines

### Test Structure

```typescript
describe('UserService', () => {
  describe('getUser', () => {
    it('should return user data when user exists', async () => {
      // Arrange
      const userId = '123';
      const expectedUser = { id: '123', name: 'John' };

      // Act
      const result = await userService.getUser(userId);

      // Assert
      expect(result).toEqual(expectedUser);
    });

    it('should throw error when user does not exist', async () => {
      // Test error case
    });
  });
});
```

### Test Coverage Goals
- **Unit Tests**: 80%+ coverage for business logic
- **Integration Tests**: Critical user flows
- **E2E Tests**: Main user journeys

### Running Tests

```bash
# Run all tests
# npm test

# Run tests in watch mode
# npm test -- --watch

# Run tests with coverage
# npm test -- --coverage

# Run specific test file
# npm test -- path/to/test.spec.ts
```

---

## 🚀 Deployment Process

### Environment Setup

```bash
# Development
# npm run dev

# Production build
# npm run build

# Preview production build
# npm run preview
```

### Environment Variables

Create `.env` files for different environments:
- `.env.local` - Local development
- `.env.development` - Development environment
- `.env.staging` - Staging environment
- `.env.production` - Production environment

**Never commit `.env` files with actual secrets!**

### Pre-deployment Checklist
- [ ] All tests passing
- [ ] Linting passes
- [ ] No console.log or debug code
- [ ] Dependencies updated and audited
- [ ] Documentation updated
- [ ] Environment variables configured
- [ ] Database migrations ready (if applicable)

---

## ⚙️ Common Tasks

### Adding a New Feature

1. **Create feature branch**
   ```bash
   git checkout -b feature/new-feature-name
   ```

2. **Implement the feature**
   - Write tests first (TDD approach recommended)
   - Implement functionality
   - Update documentation

3. **Commit and push**
   ```bash
   git add .
   git commit -m "feat: add new feature description"
   git push -u origin feature/new-feature-name
   ```

### Fixing a Bug

1. **Reproduce the bug**
   - Write a failing test that demonstrates the bug

2. **Fix the issue**
   - Implement the fix
   - Verify the test now passes

3. **Document the fix**
   - Add comments if the fix isn't obvious
   - Update relevant documentation

### Refactoring Code

1. **Ensure tests exist**
   - Add tests if coverage is lacking

2. **Make incremental changes**
   - Small, focused refactoring steps
   - Run tests after each change

3. **Document significant changes**
   - Update architecture docs if structure changes

### Updating Dependencies

```bash
# Check for outdated dependencies
# npm outdated

# Update dependencies
# npm update

# Update to latest major versions (carefully!)
# npm install package@latest

# Audit for security issues
# npm audit
# npm audit fix
```

---

## 🔧 Troubleshooting

### Common Issues and Solutions

#### Build Failures
1. Clear cache: `rm -rf node_modules package-lock.json && npm install`
2. Check Node version matches project requirements
3. Verify environment variables are set correctly

#### Test Failures
1. Run single test to isolate issue
2. Check for test interdependencies
3. Verify test data and mocks are correct
4. Clear test cache if applicable

#### Git Issues
1. **Merge conflicts**: Carefully resolve, test thoroughly
2. **Detached HEAD**: `git checkout <branch-name>`
3. **Push failures**: Check branch permissions and network

#### Performance Issues
1. Profile the application
2. Check for memory leaks
3. Optimize database queries
4. Review bundle size

---

## 🤖 AI Assistant Guidelines

### When Working on This Project

1. **Always read before modifying**: Never propose changes to code you haven't read
2. **Use the TodoWrite tool**: Track complex multi-step tasks
3. **Follow conventions**: Adhere to the established patterns in the codebase
4. **Avoid over-engineering**: Only make requested changes, keep solutions simple
5. **Security first**: Watch for vulnerabilities (XSS, SQL injection, etc.)
6. **Test your changes**: Ensure tests pass before committing
7. **Document significant changes**: Update this file and relevant docs

### Commit Workflow for AI

1. Check git status and diff
2. Review recent commits for message style
3. Stage relevant files
4. Create focused, descriptive commit message
5. Verify commit success with git status
6. Push to the designated branch with: `git push -u origin <branch-name>`

### Best Practices

- **Parallel operations**: When possible, run independent operations in parallel
- **Incremental commits**: Commit logical units of work
- **Clear communication**: Explain changes and reasoning
- **Ask when unclear**: If requirements are ambiguous, ask for clarification
- **Respect conventions**: Follow established patterns consistently

---

## 📚 Additional Resources

### Documentation
- Project Wiki: *To be added*
- API Documentation: *To be added*
- Architecture Decision Records: *To be added*

### External References
- [Clean Code Principles](https://github.com/ryanmcdermott/clean-code-javascript)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)

---

## 🔄 Changelog

### 2025-11-23
- Initial CLAUDE.md creation
- Established project structure template
- Defined development workflows and conventions

---

## 📞 Support

For questions or issues:
1. Check this documentation first
2. Review existing issues and PRs
3. Consult team members or project maintainers

---

**Note**: This document should be updated regularly as the project evolves. All team members and AI assistants should keep this file current with project changes.
