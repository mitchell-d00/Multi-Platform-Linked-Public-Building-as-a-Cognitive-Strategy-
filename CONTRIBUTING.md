# Contributing

Thank you for your interest in contributing to this project.

## Scope and Attribution

This work is constraint-first, falsifier-first, and non-ontological. Before 
contributing, please read [CITATION_AND_ATTRIBUTION.txt](./CITATION_AND_ATTRIBUTION.txt) 
to understand the scope governance rules and attribution requirements.

## Core Principles for Contributors

1. **Maintain constraint-first discipline**: All extensions should preserve 
   the bounded, falsifiable, and operationally grounded character of the work.

2. **Label extensions clearly**: If you are extending this work into new 
   domains or with new claims, mark those extensions explicitly.

3. **Respect scope boundaries**: Do not present instrumental tools as 
   ontological claims or universal theories.

4. **Document assumptions**: Make visible the assumptions, constraints, and 
   limitation of your contributions.

## Contribution Process

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Ensure new code includes tests with comprehensive coverage
4. Write clear commit messages
5. Push to your branch (`git push origin feature/your-feature`)
6. Open a Pull Request with description of changes

## Code Quality Standards

- All code should include unit tests (minimum 80% coverage)
- Tests should be organized by component and functionality
- Use clear, descriptive test names following patterns: `test_<component>_<behavior>`
- Include markers for test organization: `@pytest.mark.unit`, `@pytest.mark.integration`
- Follow Python PEP 8 style guidelines

## Test Organization

- **Unit tests** (`@pytest.mark.unit`): Fast, isolated component tests
- **Integration tests** (`@pytest.mark.integration`): Cross-component workflows
- **Slow tests** (`@pytest.mark.slow`): Computationally intensive tests
- **Edge cases** (`@pytest.mark.edge_case`): Boundary conditions and corner cases

## Documentation

All contributions should include:
- Clear docstrings for functions and classes
- Examples of usage where applicable
- Explanation of assumptions and limitations

## Questions?

Open an issue with the `question` label or start a discussion in the 
repository discussions section.

---

**Remember**: This is bridge language. Walk across, but don't claim to 
define the destination.
