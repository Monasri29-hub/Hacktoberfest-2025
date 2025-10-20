# Contributing to Hacktoberfest 2025 🎃

First off, thank you for considering contributing to this project! It's people like you that make open source such a fantastic community. This repository is a learning platform for developers of all skill levels to practice data structures, algorithms, and open source contribution.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Coding Standards](#coding-standards)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Pull Request Process](#pull-request-process)
- [What to Contribute](#what-to-contribute)
- [Getting Help](#getting-help)

## Code of Conduct

This project follows the Hacktoberfest Code of Conduct. By participating, you are expected to uphold this code. Please be respectful, inclusive, and constructive in all interactions.

**Key Principles:**
- Be welcoming to newcomers
- Be respectful of differing viewpoints and experiences
- Gracefully accept constructive criticism
- Focus on what is best for the community
- Show empathy towards other community members

## Getting Started

### Prerequisites

- Git installed on your local machine
- A GitHub account
- Basic knowledge of Python, C++, Java, or JavaScript
- Familiarity with data structures and algorithms (beginner-friendly!)

### Initial Setup

1. **Register for Hacktoberfest** at [hacktoberfest.com](https://hacktoberfest.com)

2. **Fork this repository**
   - Click the "Fork" button in the top right corner of this page
   - This creates a copy of the repository in your GitHub account

3. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Hacktoberfest-2025.git
   cd Hacktoberfest-2025
   ```

4. **Add upstream remote**
   ```bash
   git remote add upstream https://github.com/Dipanshu089/Hacktoberfest-2025.git
   ```

5. **Verify remotes**
   ```bash
   git remote -v
   # origin    https://github.com/YOUR_USERNAME/Hacktoberfest-2025.git (fetch)
   # origin    https://github.com/YOUR_USERNAME/Hacktoberfest-2025.git (push)
   # upstream  https://github.com/Dipanshu089/Hacktoberfest-2025.git (fetch)
   # upstream  https://github.com/Dipanshu089/Hacktoberfest-2025.git (push)
   ```

## How to Contribute

### 1. Create a Branch

Always create a new branch for your changes. Never work directly on the `main` branch.

```bash
# Update your main branch first
git checkout main
git pull upstream main

# Create a new branch with a descriptive name
git checkout -b feature/algorithm-name
# or
git checkout -b fix/bug-description
# or
git checkout -b docs/documentation-update
```

**Branch Naming Conventions:**
- `feature/` - for new algorithms or features
- `fix/` - for bug fixes
- `docs/` - for documentation changes
- `refactor/` - for code improvements without changing functionality
- `test/` - for adding or updating tests

### 2. Make Your Changes

- Write clean, readable code
- Add comments explaining complex logic
- Include time and space complexity analysis for algorithms
- Test your code thoroughly before submitting

### 3. Commit Your Changes

Follow our commit message guidelines (see below).

```bash
git add .
git commit -m "feat: Add merge sort algorithm in Python"
```

### 4. Push to Your Fork

```bash
git push origin your-branch-name
```

### 5. Create a Pull Request

1. Go to your fork on GitHub
2. Click "Compare & pull request"
3. Fill out the PR template with:
   - Clear title describing your changes
   - Detailed description of what you added/fixed
   - Reference any related issues (e.g., "Closes #105")
   - Screenshots if applicable (for UI changes)

## Coding Standards

### Python
- Follow **PEP 8** style guide
- Use 4 spaces for indentation (no tabs)
- Maximum line length: 79 characters
- Use descriptive variable names
- Add docstrings to all functions and classes

**Example:**
```python
def binary_search(arr, target):
    """
    Performs binary search on a sorted array.
    
    Time Complexity: O(log n)
    Space Complexity: O(1)
    
    Args:
        arr (list): Sorted list of comparable elements
        target: Element to search for
        
    Returns:
        int: Index of target if found, -1 otherwise
    """
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1
```

### C++
- Follow **Google C++ Style Guide** basics
- Use meaningful variable names
- Add comments for complex algorithms
- Include `<iostream>` and other headers explicitly

### JavaScript
- Use **ES6+** syntax where possible
- Use `const` and `let` instead of `var`
- Use arrow functions for callbacks
- Add JSDoc comments for functions

### Java
- Follow standard Java naming conventions
- Classes: PascalCase
- Methods/variables: camelCase
- Constants: UPPER_SNAKE_CASE

## Commit Message Guidelines

We follow the **Conventional Commits** specification for clear and consistent commit history.

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- **feat:** A new feature or algorithm
- **fix:** A bug fix
- **docs:** Documentation changes only
- **style:** Code style changes (formatting, missing semicolons, etc.)
- **refactor:** Code changes that neither fix bugs nor add features
- **test:** Adding or updating tests
- **chore:** Changes to build process, tools, or dependencies

### Examples

```bash
# Good commit messages
git commit -m "feat: Add quick sort implementation in Python"
git commit -m "fix: Correct edge case in binary search"
git commit -m "docs: Update README with contribution guidelines"
git commit -m "refactor: Improve time complexity of bubble sort"
git commit -m "test: Add unit tests for merge sort algorithm"

# Bad commit messages (avoid these)
git commit -m "update"
git commit -m "fixed stuff"
git commit -m "asdfghjkl"
```

## Pull Request Process

### Before Submitting

- ✅ Your code runs without errors
- ✅ You've tested with multiple input cases
- ✅ You've added comments and complexity analysis
- ✅ Your code follows our style guidelines
- ✅ You've created a meaningful commit message
- ✅ You've updated documentation if needed

### PR Description Template

```markdown
## Description
Brief description of what this PR does

## Type of Change
- [ ] New algorithm/feature
- [ ] Bug fix
- [ ] Documentation update
- [ ] Code refactoring
- [ ] Other (please describe)

## Algorithm Details (if applicable)
- **Time Complexity:** O(?)
- **Space Complexity:** O(?)
- **Language:** Python/C++/Java/JavaScript

## Testing
Describe how you tested your changes

## Related Issues
Closes #(issue number)

## Screenshots (if applicable)
Add screenshots for visual changes
```

### Review Process

1. A maintainer will review your PR within 2-3 days
2. They may request changes or ask questions
3. Make requested changes and push to the same branch
4. Once approved, your PR will be merged
5. Congratulations! You've contributed to open source! 🎉

### After Your PR is Merged

```bash
# Update your local main branch
git checkout main
git pull upstream main

# Delete your feature branch (optional)
git branch -d your-branch-name
```

## What to Contribute

### 🎯 High Priority Contributions

1. **New Algorithms**
   - Sorting algorithms (Tim Sort, Counting Sort, Radix Sort)
   - Graph algorithms (Dijkstra's, Bellman-Ford, Floyd-Warshall)
   - Dynamic programming solutions
   - Advanced tree structures (AVL, Red-Black, B-Trees)

2. **Documentation Improvements**
   - Add README files to algorithm folders
   - Improve existing code comments
   - Create tutorials or explanations
   - Add complexity analysis to existing code

3. **Code Quality**
   - Add unit tests
   - Fix bugs in existing algorithms
   - Optimize existing implementations
   - Refactor messy code

4. **Project Infrastructure**
   - Improve repository organization
   - Add GitHub Actions for testing
   - Create issue templates
   - Add badges to README

### ❌ What NOT to Contribute

- Spam PRs with minimal changes
- Duplicate algorithms that already exist
- Code without proper documentation
- Untested code
- Low-quality implementations just to get PR count
- Files that don't add educational value

**Quality over quantity!** One well-documented, tested algorithm is worth more than ten hastily-written ones.

## File Organization

When adding new files, please follow this structure:

```
Hacktoberfest-2025/
├── Sorting Algorithms/
│   ├── bubble_sort.py
│   ├── merge_sort.cpp
│   └── README.md
├── Graph Algorithms/
│   ├── bfs.py
│   ├── dfs.c
│   └── README.md
└── ...
```

**File Naming:**
- Use snake_case for file names
- Be descriptive: `quick_sort.py` not `qs.py`
- Include language extension

## Getting Help

### Questions?

- **Check existing issues** - Your question might already be answered
- **Create a new issue** - Use the "Question" label
- **Comment on existing PRs** - Learn from others' contributions

### Resources

- [Git and GitHub Tutorial](https://www.freecodecamp.org/news/git-and-github-for-beginners/)
- [Hacktoberfest Official Guide](https://hacktoberfest.com/participation/)
- [Data Structures Visualization](https://visualgo.net/)
- [Big O Cheat Sheet](https://www.bigocheatsheet.com/)

## Recognition

All contributors will be:
- Listed in our Contributors section
- Acknowledged in release notes
- Part of the Hacktoberfest celebration!

## License

By contributing, you agree that your contributions will be licensed under the same license as this project.

---

**Happy Contributing! 🚀**

Remember: Everyone was a beginner once. Don't be afraid to ask questions, make mistakes, and learn. The open source community is here to help you grow!

Made with ❤️ for Hacktoberfest 2025