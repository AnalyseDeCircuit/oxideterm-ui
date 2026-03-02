# Contributing to OxideTerm UI

Thank you for your interest in contributing to OxideTerm UI! This document provides guidelines for contributing to the project.

## 🚫 Important Note

OxideTerm UI is extracted from the main [OxideTerm](https://github.com/AnalyseDeCircuit/oxideterm) project. This repository serves as a distribution point for the UI component library.

**All contributions should be made to the main OxideTerm repository**, not directly to this library.

## 🐛 Reporting Bugs

If you find a bug in any of the UI components:

1. Check if the issue already exists in the [OxideTerm issues](https://github.com/AnalyseDeCircuit/oxideterm/issues)
2. If not, create a new issue with:
   - Clear description of the bug
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots if applicable
   - Your environment (OS, browser, React version)

## 💡 Feature Requests

For new component features or improvements:

1. Open an issue in the [OxideTerm repository](https://github.com/AnalyseDeCircuit/oxideterm/issues)
2. Describe the feature and its use case
3. Explain why it would be valuable for the component library

## 🔧 Development Workflow

If you want to work on OxideTerm UI components:

1. **Clone the main OxideTerm repository**
   ```bash
   git clone https://github.com/AnalyseDeCircuit/oxideterm.git
   cd oxideterm
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Make your changes**
   - Components are in `src/components/ui/`
   - Styles are in `src/styles.css`
   - Follow existing code style and patterns

4. **Test your changes**
   ```bash
   pnpm tauri dev
   ```

5. **Submit a pull request**
   - Create a PR in the OxideTerm repository
   - Describe your changes clearly
   - Reference any related issues

## 📋 Code Style

### TypeScript/React
- Use functional components with hooks
- Use `type` instead of `interface` for props
- Forward refs for all components
- Use `React.memo` for performance optimization
- Follow existing naming conventions

### CSS
- Use Tailwind utility classes
- Use CSS variables for theming
- Follow BEM naming for custom classes
- Maintain responsive design

### Accessibility
- All components must be keyboard accessible
- Include proper ARIA attributes
- Support screen readers
- Test with keyboard navigation

## 🧪 Testing

Currently, OxideTerm does not have a formal test suite. When contributing:

- Manually test all component states
- Test keyboard navigation
- Test with screen readers if possible
- Test in both light and dark modes
- Test all UI density modes

## 📝 Documentation

When adding or modifying components:

- Update component JSDoc comments
- Update README.md if adding new components
- Update STRUCTURE.md if changing architecture
- Include usage examples

## 🎨 Design Principles

OxideTerm UI follows these principles:

1. **Accessibility First** - All components must be accessible
2. **Performance** - Optimize for minimal re-renders
3. **Flexibility** - Support customization via props and CSS
4. **Consistency** - Follow established patterns
5. **Simplicity** - Keep APIs simple and intuitive

## 📄 License

By contributing, you agree that your contributions will be licensed under the PolyForm Noncommercial 1.0.0 license.

## 🤝 Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Focus on the code, not the person
- Help others learn and grow

## 📞 Questions?

If you have questions about contributing:

- Open a discussion in the OxideTerm repository
- Check existing issues and pull requests
- Read the documentation thoroughly

Thank you for contributing to OxideTerm UI! 🎉
