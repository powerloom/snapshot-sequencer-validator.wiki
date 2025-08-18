# Contributing to Powerloom Decentralized Sequencer Network

Thank you for your interest in contributing to the Powerloom Decentralized Sequencer Network! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

We are committed to providing a welcoming and inclusive environment. Please be respectful and constructive in all interactions.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- **Clear title and description**
- **Steps to reproduce**
- **Expected behavior**
- **Actual behavior**
- **System information** (OS, Go version, etc.)
- **Relevant logs** (use code blocks for formatting)
- **Network topology** if P2P-related

Example:
```markdown
**Description**: Peers fail to discover each other on topic subscription

**Steps to Reproduce**:
1. Start bootstrap node
2. Start collector with BOOTSTRAP_ADDR set
3. Start listener with same BOOTSTRAP_ADDR
4. Observe peer count remains 0

**Expected**: Peers should discover each other within 30 seconds
**Actual**: Peer count stays at 0, no gossipsub mesh forms

**Environment**:
- OS: Ubuntu 22.04
- Go: 1.23.8
- Bootstrap: 155.174.222.83:9100
```

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, include:

- **Use case**: Explain why this enhancement would be useful
- **Proposed solution**: Describe your ideal solution
- **Alternatives**: Describe alternatives you've considered
- **Additional context**: Add any other context or screenshots

### Pull Requests

1. **Fork the repo** and create your branch from `main`
2. **Follow the coding standards** (see below)
3. **Write tests** if applicable
4. **Update documentation** as needed
5. **Ensure all tests pass**
6. **Submit a pull request**

#### PR Guidelines

- **Title**: Use conventional commits format (e.g., `feat: add BLS signature verification`)
- **Description**: Clearly describe what changes you made and why
- **Testing**: Describe how you tested your changes
- **Screenshots**: Include if UI/output changes are involved

## Coding Standards

### Go Code Style

- Follow standard Go formatting (`go fmt`)
- Use meaningful variable names
- Add comments for exported functions
- Keep functions focused and small
- Handle errors explicitly

```go
// Good
func ProcessSubmission(ctx context.Context, sub *Submission) error {
    if sub == nil {
        return fmt.Errorf("submission cannot be nil")
    }
    // Process submission...
    return nil
}

// Bad
func process(s *Submission) {
    // No error handling, unclear naming
}
```

### Commit Messages

Follow conventional commits specification:

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation only
- `test:` Adding tests
- `refactor:` Code change that neither fixes a bug nor adds a feature
- `perf:` Performance improvement
- `chore:` Changes to build process or auxiliary tools

Examples:
```
feat: add stake-weighted sequencer selection
fix: resolve peer discovery timeout in DHT client mode
docs: update P2P network architecture diagram
test: add integration tests for message propagation
```

### Testing

- Write unit tests for new functionality
- Ensure existing tests pass
- Add integration tests for P2P components
- Test edge cases and error conditions

```go
func TestP2PSubmission_Unmarshal(t *testing.T) {
    tests := []struct {
        name    string
        input   []byte
        want    *P2PSnapshotSubmission
        wantErr bool
    }{
        {
            name:  "valid submission",
            input: []byte(`{"epoch_id":1,"submissions":[]}`),
            want:  &P2PSnapshotSubmission{EpochID: 1},
        },
        {
            name:    "invalid json",
            input:   []byte(`{invalid}`),
            wantErr: true,
        },
    }
    // ... test implementation
}
```

## Community

### Communication Channels

- **[GitHub Issues](https://github.com/powerloom/snapshot-sequencer-validator/issues)**: Technical discussions and bug reports
- **[Discord](https://discord.gg/powerloom)**: Real-time chat and support

## Recognition

Contributors are recognized in:
- Release notes
- Contributors file
- Monthly community highlights

## License

By contributing, you agree that your contributions will be licensed under MIT License.