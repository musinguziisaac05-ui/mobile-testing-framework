# Contributing to Mobile Testing Framework

Thank you for your interest in contributing to our mobile testing framework! This document provides guidelines and information for contributors.

## 🚀 Getting Started

### Prerequisites

Before contributing, ensure you have:

- **Node.js** 16+ installed
- **Git** for version control
- **Java** 11+ (for Android testing)
- **Xcode** 13+ (for iOS testing on macOS)
- **Android Studio** with SDK tools
- Basic knowledge of JavaScript/TypeScript and mobile testing concepts

### Development Setup

1. **Fork and Clone**
   ```bash
   git clone https://github.com/your-username/mobile-testing-framework.git
   cd mobile-testing-framework
   ```

2. **Install Dependencies**
   ```bash
   npm install
   npm run setup
   ```

3. **Environment Configuration**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Verify Setup**
   ```bash
   npm run doctor
   ```

## 📋 How to Contribute

### Types of Contributions

We welcome various types of contributions:

- 🐛 **Bug fixes**
- ✨ **New features**
- 📚 **Documentation improvements**
- 🧪 **Test cases**
- 🔧 **Performance optimizations**
- 🎨 **UI/UX improvements**

### Contribution Workflow

1. **Create an Issue**
   - Check existing issues first
   - Use our issue templates
   - Provide detailed description
   - Add appropriate labels

2. **Fork and Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bug-fix
   ```

3. **Make Changes**
   - Follow our coding standards
   - Write/update tests
   - Update documentation
   - Ensure all tests pass

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: add new mobile testing capability"
   ```

5. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   # Create pull request on GitHub
   ```

## 🎯 Coding Standards

### JavaScript/TypeScript Style

We use ESLint and Prettier for code formatting:

```bash
# Check linting
npm run lint

# Fix linting issues
npm run lint:fix

# Format code
npm run format
```

### Code Style Guidelines

1. **Naming Conventions**
   ```javascript
   // Classes: PascalCase
   class LoginPage { }
   
   // Functions/Variables: camelCase
   const getUserData = () => { }
   let isLoggedIn = false;
   
   // Constants: UPPER_SNAKE_CASE
   const MAX_RETRY_COUNT = 3;
   
   // Files: kebab-case
   user-profile-page.js
   ```

2. **Function Documentation**
   ```javascript
   /**
    * Perform login with credentials
    * @param {string} username - User email or username
    * @param {string} password - User password
    * @param {boolean} rememberMe - Remember login state
    * @returns {Promise<boolean>} Login success status
    */
   async login(username, password, rememberMe = false) {
     // Implementation
   }
   ```

3. **Error Handling**
   ```javascript
   try {
     await this.performAction();
     console.log('✅ Action completed successfully');
   } catch (error) {
     console.error('❌ Action failed:', error.message);
     await this.takeScreenshot('action-failure');
     throw error;
   }
   ```

### Page Object Guidelines

1. **Structure**
   ```javascript
   class PageName extends BasePage {
     constructor(driver) {
       super(driver);
       this.selectors = {
         element: 'selector'
       };
     }
     
     // Getters
     get elementName() {
       return this.driver.$(this.selectors.element);
     }
     
     // Actions
     async performAction() {
       // Implementation
     }
     
     // Validations
     async isPageDisplayed() {
       // Implementation
     }
   }
   ```

2. **Selector Strategy**
   ```javascript
   // Preferred order:
   // 1. Accessibility ID (iOS: ~id, Android: content-desc)
   '~login-button'
   
   // 2. Resource ID (Android)
   'id:com.app:id/login_button'
   
   // 3. XPath (last resort)
   '//android.widget.Button[@text="Login"]'
   ```

### Test Writing Guidelines

1. **Test Structure**
   ```javascript
   describe('Feature Name', () => {
     let driver;
     let page;
     
     beforeEach(async () => {
       // Setup
     });
     
     afterEach(async () => {
       // Cleanup
     });
     
     it('should do something specific', async () => {
       // Arrange
       // Act
       // Assert
     });
   });
   ```

2. **Assertions**
   ```javascript
   // Use descriptive assertions
   expect(await loginPage.isDisplayed()).toBe(true);
   expect(await loginPage.getErrorMessage()).toContain('Invalid credentials');
   
   // Take screenshots on important validations
   await page.takeScreenshot('validation-point');
   ```

## 🧪 Testing Guidelines

### Writing Tests

1. **Test Categories**
   - **Unit Tests**: Test individual functions/methods
   - **Integration Tests**: Test component interactions
   - **E2E Tests**: Test complete user flows
   - **Visual Tests**: Test UI consistency
   - **Performance Tests**: Test app performance

2. **Test Naming**
   ```javascript
   // Good
   it('should display error message when login fails with invalid credentials')
   
   // Bad
   it('login test')
   ```

3. **Test Data Management**
   ```javascript
   // Use test data from config
   const testData = config.testData.users.valid;
   await loginPage.login(testData.username, testData.password);
   
   // Don't hardcode in tests
   await loginPage.login('test@example.com', 'password123');
   ```

### Running Tests

```bash
# Run all tests
npm test

# Run platform-specific tests
npm run test:ios
npm run test:android

# Run test suites
npm run test:smoke
npm run test:regression

# Run tests in watch mode
npm run test:watch

# Run with specific device
npm test -- --device "iPhone 14"
```

## 📝 Documentation

### README Updates

When adding features, update:
- Feature list
- Installation instructions
- Usage examples
- Configuration options

### Code Comments

```javascript
// Single line for simple explanations
const result = await performComplexOperation();

/**
 * Multi-line for complex functions
 * Explain the why, not just the what
 */
async function complexFunction() {
  // Implementation
}
```

### Wiki Contributions

For major features, add to the [project wiki](https://github.com/username/mobile-testing-framework/wiki):
- Architecture decisions
- Troubleshooting guides
- Best practices
- Integration examples

## 🐛 Bug Reports

### Before Reporting

1. Check existing issues
2. Try latest version
3. Verify it's not a configuration issue

### Bug Report Template

```markdown
**Bug Description**
Clear description of the bug

**Steps to Reproduce**
1. Step one
2. Step two
3. Step three

**Expected Behavior**
What should happen

**Actual Behavior**
What actually happens

**Environment**
- OS: [e.g., macOS 13.1]
- Node.js: [e.g., 18.12.0]
- Platform: [iOS/Android]
- Device: [e.g., iPhone 14, Pixel 6]
- App Version: [e.g., 1.2.3]

**Screenshots/Logs**
Add any relevant screenshots or error logs
```

## ✨ Feature Requests

### Feature Request Template

```markdown
**Feature Description**
Clear description of the proposed feature

**Use Case**
Why is this feature needed?

**Proposed Solution**
How should this feature work?

**Alternatives Considered**
Other solutions you've considered

**Additional Context**
Any other relevant information
```

## 🔍 Code Review Process

### For Contributors

1. **Self Review**
   - Test your changes thoroughly
   - Check code quality
   - Update documentation
   - Ensure CI passes

2. **PR Description**
   - Clear title and description
   - Link related issues
   - List changes made
   - Add testing notes

### For Reviewers

1. **Review Criteria**
   - Functionality correctness
   - Code quality and style
   - Test coverage
   - Documentation updates
   - Performance impact

2. **Review Etiquette**
   - Be constructive and respectful
   - Explain reasoning for suggestions
   - Approve when ready
   - Request changes if needed

## 🏷️ Release Process

### Version Management

We follow [Semantic Versioning](https://semver.org/):
- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

### Release Schedule

- **Patch releases**: As needed for critical fixes
- **Minor releases**: Monthly for new features
- **Major releases**: Quarterly for significant changes

## 🤝 Community Guidelines

### Code of Conduct

- Be respectful and inclusive
- Welcome newcomers
- Focus on constructive feedback
- Help others learn and grow

### Communication Channels

- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: General questions and ideas
- **Slack**: Real-time chat and collaboration
- **Email**: Private or sensitive matters

## 🎉 Recognition

### Contributors

All contributors are recognized in:
- README.md contributors section
- Release notes
- Annual contributor highlights

### Maintainers

Core maintainers have additional responsibilities:
- Code review and merging
- Release management
- Community moderation
- Architecture decisions

## 📞 Getting Help

### Documentation

- [Wiki](https://github.com/username/mobile-testing-framework/wiki)
- [API Documentation](https://docs.example.com)
- [Troubleshooting Guide](https://github.com/username/mobile-testing-framework/wiki/Troubleshooting)

### Support Channels

- **GitHub Issues**: Technical problems
- **Discussions**: Questions and ideas
- **Slack**: Real-time help
- **Email**: maintainers@example.com

---

Thank you for contributing to the Mobile Testing Framework! Your efforts help make mobile testing better for everyone. 🚀