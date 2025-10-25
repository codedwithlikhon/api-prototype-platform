# API Rapid Prototyping Platform
**Version:** 1.0.0
**Last Updated:** October 2025
**Project Type:** WebContainer-based MVP/SaaS Prototyping Tool
**Methodology:** Throwaway Rapid Prototyping & Adaptive Development
**Optimized for:** Claude Code, GitHub Copilot, Cursor, and other AI coding agents

---

## 📌 Quick Context for AI Agents

**If you're Claude Code:** This project uses CLAUDE.md (this file is also symlinked as AGENTS.md for universal compatibility). Use `/init` to regenerate project-specific context if needed. Check `.claude/commands/` for custom workflows.

**If you're another AI agent:** This file follows the AGENTS.md standard. Project-specific configurations are in relevant subdirectories. Use progressive disclosure - don't load everything at once.

---

## Project Overview

This is a **browser-based API prototyping platform** built on WebAssembly (WebContainers) that enables developers to create, test, and iterate on REST APIs without local installation. The platform follows a "build-test-discard" methodology, designed for rapid MVP validation and stakeholder demonstrations.

**Core Philosophy:**
- **Throwaway First**: Prototypes are meant to be discarded after validation
- **Speed Over Perfection**: Launch in <5 seconds, iterate in minutes
- **Zero Setup**: No Docker, no VM, no local dependencies
- **Shareable by Default**: Instant URLs for stakeholder feedback

**Key Technologies:**
- WebAssembly (Node.js runtime in browser)
- In-memory SQLite (browser-based)
- Express.js/Fastify for API endpoints
- React + Tailwind for UI
- Service Workers for real-time collaboration

---

## 🚀 Quick Start

### For Claude Code Users
```bash
# Start Claude Code in project root
claude

# Initialize project context (auto-generates CLAUDE.md if needed)
/init

# Common workflows - see custom commands in .claude/commands/
/project:create-prototype <name>
/project:test-endpoint <endpoint-path>
/project:export-docker

# Allow common tools upfront (recommended for this project)
/permissions add Edit
/permissions add Bash(git commit:*)
/permissions add Bash(npm:*)
/permissions add Bash(pnpm:*)
```

### Standard Environment Setup
```bash
# Clone the repository
git clone https://github.com/your-org/api-prototype-platform.git

# Install dependencies (monorepo structure)
pnpm install

# Start development server
pnpm dev

# Run in specific workspace
pnpm --filter prototype-platform dev
```

### Creating Your First Prototype
```bash
# Use the built-in CLI
pnpm create-prototype my-api

# Or use the web interface
# Navigate to http://localhost:3000
# Click "New Prototype" → Choose "REST API Starter"
```

---

## 🏗️ Project Structure

```
api-prototype-platform/
├── .claude/                    # Claude Code configuration
│   └── skills/                 # Custom skills directory
│       ├── webcontainer-expert/
│       │   └── SKILL.md       # WebContainer-specific guidance
│       └── api-designer/
│           └── SKILL.md       # REST API design patterns
├── packages/
│   ├── web-app/               # React frontend (Vite)
│   │   ├── src/
│   │   │   ├── components/    # UI components
│   │   │   ├── services/      # WebContainer API wrappers
│   │   │   └── hooks/         # React hooks for container state
│   │   └── vite.config.ts
│   ├── container-runtime/     # WebContainer initialization & management
│   │   ├── src/
│   │   │   ├── templates/     # Pre-built API templates
│   │   │   ├── filesystem/    # Virtual FS utilities
│   │   │   └── execution/     # Code execution layer
│   │   └── package.json
│   └── shared/                # Shared types & utilities
│       └── src/
│           ├── types/         # TypeScript definitions
│           └── utils/         # Common functions
├── skills/                    # Root-level Claude Skills (if using Agent SDK)
│   ├── api-generator/
│   │   ├── SKILL.md
│   │   └── resources/
│   │       ├── openapi-templates.yaml
│   │       └── rest-patterns.md
│   └── prototype-optimizer/
│       └── SKILL.md
├── docs/
│   ├── architecture.md        # System design
│   └── deployment.md          # Deployment guide
├── .cursorrules               # Symlinked to AGENTS.md
├── CLAUDE.md                  # Symlinked to AGENTS.md
├── AGENTS.md                  # This file (master instructions)
└── package.json               # Root package.json (pnpm workspace)
```

### Monorepo Notes
- We use **pnpm workspaces** for monorepo management
- Each package has its own `package.json` with local scripts
- Run `pnpm --filter <package-name>` to target specific workspaces
- Use `pnpm -r` for recursive operations across all packages

---

## 🧪 Build & Test Commands

### Development
```bash
# Start all services (web app + docs)
pnpm dev

# Start only the web app
pnpm --filter web-app dev

# Build for production
pnpm build

# Type checking across all packages
pnpm typecheck

# Lint entire codebase
pnpm lint

# Format code (Prettier)
pnpm format
```

### Testing
```bash
# Run all tests
pnpm test

# Run tests for specific package
pnpm --filter container-runtime test

# Run tests in watch mode
pnpm test:watch

# Integration tests (WebContainer functionality)
pnpm test:integration

# E2E tests (Playwright)
pnpm test:e2e

# Generate coverage report
pnpm test:coverage
```

### CI/CD
Our GitHub Actions workflow (`.github/workflows/ci.yml`) runs:
1. Type checking
2. Linting
3. Unit tests
4. Integration tests
5. Build verification

**Pre-commit Requirements:**
- All tests must pass (`pnpm test`)
- No TypeScript errors (`pnpm typecheck`)
- Linting passes (`pnpm lint`)
- Code formatted (`pnpm format --check`)

---

## 📝 Code Style Guidelines

### TypeScript
- **Strict mode enabled**: No implicit `any`, strict null checks
- **Functional components**: Use hooks, avoid class components
- **Naming conventions**:
  - Components: `PascalCase` (e.g., `ApiEndpointEditor`)
  - Hooks: `camelCase` with `use` prefix (e.g., `useWebContainer`)
  - Constants: `SCREAMING_SNAKE_CASE` (e.g., `MAX_ENDPOINT_COUNT`)
  - Interfaces: `PascalCase` with `I` prefix (e.g., `IApiEndpoint`)

### React Patterns
```typescript
// ✅ GOOD: Functional component with proper typing
interface Props {
  endpoint: IApiEndpoint;
  onTest: (result: TestResult) => void;
}

export const EndpointCard: React.FC<Props> = ({ endpoint, onTest }) => {
  const [loading, setLoading] = useState(false);
  // ...
};

// ❌ BAD: Untyped props, class component
export class EndpointCard extends React.Component {
  render() { /* ... */ }
}
```

### WebContainer Best Practices
```typescript
// ✅ GOOD: Proper error handling, resource cleanup
const container = await WebContainer.boot();
try {
  const process = await container.spawn('npm', ['install']);
  const exitCode = await process.exit;
  if (exitCode !== 0) throw new Error('Install failed');
} catch (error) {
  console.error('Container operation failed:', error);
  // Handle gracefully
} finally {
  await container.teardown(); // Always cleanup
}

// ❌ BAD: No error handling, resource leak
const container = await WebContainer.boot();
await container.spawn('npm', ['install']);
// Container never cleaned up
```

### File Organization
- **One component per file** (except small, tightly coupled components)
- **Co-locate tests**: `Component.tsx` → `Component.test.tsx`
- **Index files for exports**: Use barrel exports in `index.ts`
- **Keep files under 300 lines**: Split large files into smaller modules

---

## 🛡️ Security Considerations

### Critical Security Rules
1. **Never store sensitive data in WebContainers**
   - No API keys, tokens, or credentials
   - Use environment variables from secure external sources
   - Warn users if attempting to commit secrets

2. **Sandbox Isolation**
   - WebContainers run in browser security sandbox
   - No direct file system access to host machine
   - All network requests go through Service Workers

3. **Code Execution Safety**
   - Untrusted code runs in isolated WebContainer
   - No `eval()` or `Function()` constructors in platform code
   - Validate all user input before execution

4. **Data Persistence**
   - In-memory only by default (data lost on refresh)
   - Optional cloud sync requires explicit user consent
   - Encrypt exported prototypes before download

### WASM Security Audit
- WebAssembly modules are from trusted sources only (official Node.js builds)
- Regular updates to patch security vulnerabilities
- Content Security Policy (CSP) enforced in headers

---

## 🧬 Testing Instructions

### Unit Tests (Vitest)
```typescript
// Example: Testing a hook
describe('useWebContainer', () => {
  it('should boot container on mount', async () => {
    const { result } = renderHook(() => useWebContainer());
    await waitFor(() => expect(result.current.ready).toBe(true));
  });

  it('should cleanup on unmount', async () => {
    const { result, unmount } = renderHook(() => useWebContainer());
    unmount();
    expect(result.current.container).toBe(null);
  });
});
```

### Integration Tests
Tests run against real WebContainer instances (slower, more reliable):
```bash
# Run integration suite
pnpm test:integration

# Run specific integration test
pnpm vitest run -t "WebContainer filesystem operations"
```

### E2E Tests (Playwright)
```bash
# Run E2E tests headless
pnpm test:e2e

# Run with UI (debugging)
pnpm test:e2e --ui

# Run specific browser
pnpm test:e2e --project=chromium
```

### Coverage Requirements
- **Minimum 80% coverage** for core packages (`container-runtime`, `shared`)
- **60% for UI components** (harder to test, visual-focused)
- Run `pnpm test:coverage` to generate report at `coverage/index.html`

---

## 🤝 Commit & PR Guidelines

### Commit Message Format
We follow **Conventional Commits**:
```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature (e.g., `feat(api): add GraphQL template`)
- `fix`: Bug fix (e.g., `fix(container): prevent memory leak on unmount`)
- `docs`: Documentation only (e.g., `docs(agents): update testing section`)
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring (no feature/bug change)
- `perf`: Performance improvement
- `test`: Adding/updating tests
- `chore`: Build process, dependencies, tooling

**Examples:**
```bash
feat(templates): add microservice template with docker-compose
fix(filesystem): handle empty directories in virtual FS
docs(readme): add troubleshooting section
perf(container): reduce boot time by 30%
```

### Pull Request Process
1. **Branch naming**: `<type>/<short-description>`
   - `feat/graphql-template`
   - `fix/memory-leak-unmount`
   - `docs/update-agents-md`

2. **PR Title**: Same format as commit messages
   - `feat(api): Add GraphQL template support`

3. **PR Description Template**:
```markdown
## What does this PR do?
Brief description of changes

## Why is this needed?
Context and motivation

## How to test?
Steps to verify the changes

## Related Issues
Closes #123
```

4. **Review Requirements**:
   - ✅ At least 1 approval from team member
   - ✅ All CI checks pass
   - ✅ No merge conflicts
   - ✅ Documentation updated (if applicable)

5. **Merge Strategy**: Squash and merge (keeps main branch clean)

---

## 🎯 Progressive Disclosure (Skill-Based Architecture)

This project implements a **3-level progressive disclosure system** for AI coding agents, minimizing context window usage while maintaining comprehensive guidance.

### Level 1: Skills Overview (Lightweight)
Agents first read only the **YAML frontmatter** from all SKILL.md files:

```yaml
---
name: WebContainer Expert
description: Handles WebAssembly container operations, virtual filesystem, and Node.js runtime management
triggers:
  - webcontainer
  - wasm
  - virtual filesystem
  - browser runtime
priority: high
---
```

**When to trigger:** Agent scans triggers and loads full skill only when relevant.

### Level 2: Skill Instructions (Detailed)
Full SKILL.md content is loaded when triggered:

```markdown
# WebContainer Expert Skill

## Core Responsibilities
- Boot and teardown WebContainer instances
- Manage virtual filesystem operations
- Handle package installation (npm/pnpm)
- Execute Node.js processes in browser

## Best Practices
1. Always cleanup containers with `teardown()`
2. Use `spawn()` for long-running processes
3. Implement proper error boundaries

## Common Patterns
[Detailed code examples and patterns...]

## Related Resources
See: `/resources/webcontainer-api.md`
```

### Level 3: Dense Resources (On-Demand)
Referenced files loaded only when needed:
- API documentation
- Code scripts
- Configuration examples
- Architecture diagrams

### Skills Directory Structure
```
.claude/
└── skills/
    ├── webcontainer-expert/
    │   ├── SKILL.md
    │   └── resources/
    │       ├── webcontainer-api.md      # API reference
    │       ├── filesystem-patterns.md    # FS utilities
    │       └── boot-sequence.py          # Diagnostic script
    ├── api-designer/
    │   ├── SKILL.md
    │   └── resources/
    │       ├── rest-conventions.md
    │       ├── openapi-generator.py
    │       └── endpoint-templates.json
    ├── database-optimizer/
    │   ├── SKILL.md
    │   └── resources/
    │       ├── sqlite-constraints.md
    │       └── query-analyzer.py
    └── prototype-exporter/
        ├── SKILL.md
        └── resources/
            ├── docker-templates/
            └── deployment-configs/
```

### Skill Execution Flow
```
User Query: "Add a new endpoint with authentication"
    ↓
1. Agent scans all SKILL.md frontmatter (Level 1)
   → Identifies: api-designer, webcontainer-expert
    ↓
2. Load full api-designer/SKILL.md (Level 2)
   → Instructions reference: resources/auth-patterns.md
    ↓
3. Load auth-patterns.md only if needed (Level 3)
   → Contains JWT implementation example
    ↓
4. Agent generates code using loaded context
```

---

## 🔧 Tool-Specific Configuration Files

This project supports multiple AI coding agents through various configuration files:

### Anthropic Claude (Primary)
- **`AGENTS.md`** (this file): Master instructions
- **`.claude/skills/`**: Skill-based architecture for Claude Code CLI
- **`CLAUDE.md`**: Symlink to `AGENTS.md` (for legacy support)

### GitHub Copilot
- **`.github/copilot-instructions.md`**: GitHub-specific guidance
```markdown
# Copilot Instructions
Follow conventions in AGENTS.md
Key focus: TypeScript strict mode, React hooks patterns
```

### Cursor
- **`.cursorrules`**: Symlink to `AGENTS.md`
- Cursor reads `.cursorrules` as primary configuration

### Codeium / Cody / Others
Most modern agents now read `AGENTS.md` as standard. For tools requiring custom files:
```bash
# Create symbolic link
ln -s AGENTS.md .codeium/instructions.md
```

### Configuration Priority
1. **Skill-specific SKILL.md** (highest priority, most specific)
2. **Tool-specific config** (e.g., `.cursorrules`)
3. **AGENTS.md** (universal fallback)
4. **Package-level AGENTS.md** (for monorepo subprojects)

---

## 🗂️ Monorepo: Nested AGENTS.md Files

For large monorepos, place additional `AGENTS.md` files in subdirectories. The **nearest file in the directory tree takes precedence**.

### Example Structure
```
api-prototype-platform/
├── AGENTS.md                    # Root-level (general guidance)
├── packages/
│   ├── web-app/
│   │   ├── AGENTS.md           # UI-specific instructions
│   │   └── src/
│   ├── container-runtime/
│   │   ├── AGENTS.md           # WebContainer-specific
│   │   └── src/
│   └── shared/
│       └── src/                 # Inherits root AGENTS.md
```

### Package-Specific AGENTS.md Template

**`packages/container-runtime/AGENTS.md`:**
```markdown
# Container Runtime Package

## Overview
This package manages WebContainer lifecycle, virtual filesystem, and process execution.

## Package-Specific Rules
- All async operations must have timeout handlers
- Use `AbortController` for cancellable operations
- Test with real WebContainer instances (not mocks)

## Build Commands
```bash
# From package directory
pnpm build
pnpm test

# From root
pnpm --filter container-runtime build
```

## Key Files
- `src/boot.ts`: Container initialization
- `src/filesystem.ts`: Virtual FS operations
- `src/process.ts`: Process management

## Dependencies
- `@webcontainer/api`: Official WebContainer SDK
- `comlink`: Worker communication
```

### When to Create Nested AGENTS.md
- ✅ Package has unique build process
- ✅ Different testing requirements
- ✅ Specialized domain knowledge (e.g., WebAssembly internals)
- ✅ Separate deployment pipeline
- ❌ Just different code - use root AGENTS.md

---

## 🚨 Common Pitfalls & Gotchas

### WebContainer Limitations
```typescript
// ❌ DON'T: These npm packages won't work in WebContainers
// (require native binaries)
import sharp from 'sharp';      // Image processing
import bcrypt from 'bcrypt';    // Native crypto
import sqlite3 from 'sqlite3';  // Native SQLite

// ✅ DO: Use browser-compatible alternatives
import { createHash } from 'crypto-browserify';
import bcryptjs from 'bcryptjs';
import initSqlJs from 'sql.js';
```

### Storage Limitations
```typescript
// ❌ DON'T: Assume unlimited storage
const hugeDataset = new Array(1000000).fill({...}); // Likely to crash

// ✅ DO: Check storage limits, implement pagination
const STORAGE_LIMIT_MB = 5;
const estimatedSize = JSON.stringify(data).length / 1024 / 1024;
if (estimatedSize > STORAGE_LIMIT_MB) {
  // Implement chunking or warn user
}
```

### Performance Anti-Patterns
```typescript
// ❌ DON'T: Synchronous operations in main thread
const result = fs.readFileSync('/large-file.json'); // Blocks UI

// ✅ DO: Use async operations, show loading states
const result = await container.fs.readFile('/large-file.json', 'utf-8');
```

### Network Constraints
```typescript
// ❌ DON'T: Direct external API calls may be blocked
fetch('https://api.example.com/data'); // May fail in sandbox

// ✅ DO: Proxy through Service Worker or use CORS-enabled APIs
// (Check WebContainer network documentation)
```

---

## 📦 Dependencies & Versions

### Core Dependencies
```json
{
  "@webcontainer/api": "^1.1.9",
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "vite": "^5.0.0",
  "typescript": "^5.3.0"
}
```

### Dependency Update Policy
- **Major versions**: Require team discussion, update AGENTS.md
- **Minor versions**: Can be updated if tests pass
- **Patch versions**: Auto-update weekly (Renovate bot)

### Locked Versions (DO NOT UPDATE without review)
- `@webcontainer/api`: Breaking changes in API surface
- `sql.js`: Compiled WASM binary, version-sensitive

---

## 🎓 Learning Resources

### For New Contributors
1. **WebContainers Introduction**: https://webcontainers.io/guides/introduction
2. **React Best Practices**: https://react.dev/learn
3. **Our Architecture Doc**: `/docs/architecture.md`

### For AI Agents
- Prioritize skills in `.claude/skills/` over general web search
- Reference `/resources/` files for dense technical details
- Always check `AGENTS.md` in current package before coding

### Useful Commands Cheatsheet
```bash
# Quick prototype creation
pnpm create-prototype <name>

# Check WebContainer compatibility
pnpm check-package <npm-package-name>

# Export prototype as Docker
pnpm export --format docker

# Share prototype (generates link)
pnpm share --prototype-id <id>

# Reset WebContainer cache
pnpm clean:wasm
```

---

## 🔄 Deployment & Release

### Development Deployment
```bash
# Deploy to Vercel preview
pnpm deploy:preview

# Deploy to Netlify
pnpm deploy:netlify
```

### Production Release
```bash
# Create release (version bump, changelog)
pnpm release

# Deploy to production
pnpm deploy:prod

# Rollback to previous version
pnpm rollback
```

### Release Checklist
- [ ] All tests passing (`pnpm test`)
- [ ] Documentation updated (especially AGENTS.md)
- [ ] Changelog generated (`pnpm changelog`)
- [ ] Version bumped in `package.json`
- [ ] Git tag created (`v1.2.3`)
- [ ] Stakeholder notification sent

---

## 🎨 Design System

### Tailwind Configuration
We use **Tailwind CSS** with custom theme:
```javascript
// tailwind.config.js
theme: {
  extend: {
    colors: {
      primary: '#8b5cf6',      // Purple
      secondary: '#ec4899',    // Pink
      success: '#10b981',      // Green
      danger: '#ef4444'        // Red
    }
  }
}
```

### Component Library
- Use **lucide-react** for icons (already installed)
- Avoid external UI libraries (shadcn/ui is available if needed)
- Keep components minimal and functional

---

## 🤖 AI Agent-Specific Notes

### For Claude Code CLI
```bash
# Activate skills mode
claude --skills .claude/skills/

# Use specific skill
claude --skill webcontainer-expert "Boot a new container"
```

### For GitHub Copilot
- Press `Ctrl+I` (inline suggestion)
- Reference files with `@workspace` command
- Use chat: `@workspace /explain <code>`

### For Cursor
- Use `Cmd+K` for inline AI edit
- Use `Cmd+L` for chat mode
- Reference: "Use rules from .cursorrules"

---

## 📞 Support & Communication

### Get Help
- **GitHub Issues**: Bug reports and feature requests
- **Discussions**: Q&A and community help
- **Slack**: `#api-prototype-platform` channel
- **Docs**: https://docs.api-prototype.dev

### Contributing
See [CONTRIBUTING.md](./CONTRIBUTING.md) for:
- Code of conduct
- Development workflow
- Issue templates
- PR guidelines

---

## 🎯 Project Roadmap

### Current Sprint (Q4 2025)
- [ ] GraphQL template support
- [ ] Real-time collaboration (multiple users)
- [ ] Export to Docker/Kubernetes
- [ ] Database migration tools

### Future Features
- [ ] WebSocket support
- [ ] File upload handling
- [ ] Authentication templates (OAuth, SAML)
- [ ] API versioning tools
- [ ] Performance profiling dashboard

---

## 📄 License & Attribution

This project is licensed under **MIT License**.

**Key Dependencies:**
- WebContainers by StackBlitz (Apache 2.0)
- React by Meta (MIT)
- Tailwind CSS (MIT)

---

## 🏁 Final Notes for AI Agents

### Context Management Strategy
1. **Always read this AGENTS.md first** (you are here)
2. **Check for package-specific AGENTS.md** in subdirectories
3. **Load skills progressively** (Level 1 → 2 → 3 only as needed)
4. **Reference resources/** files for dense technical details
5. **Never load entire codebase** - ask user to specify focus area

### When Unsure
- ✅ **DO**: Ask clarifying questions
- ✅ **DO**: Suggest multiple approaches
- ✅ **DO**: Explain trade-offs
- ❌ **DON'T**: Guess at critical implementation details
- ❌ **DON'T**: Modify core WebContainer boot sequence without review

### Code Generation Defaults
- **Language**: TypeScript (strict mode)
- **Framework**: React functional components
- **Styling**: Tailwind utility classes
- **Testing**: Vitest + Testing Library
- **Formatting**: Prettier (config in `.prettierrc`)

---

**Last Updated:** October 26, 2025
**Maintained By:** Platform Team
**Review Cycle:** Monthly (or after major feature release)

---

## Appendix A: Skill Templates

### Creating New Skills
```yaml
---
name: Your Skill Name
description: What this skill does and when to use it
triggers:
  - keyword1
  - keyword2
priority: medium  # low, medium, high
dependencies:
  - other-skill-name
---

# Skill Name

## Responsibilities
- What this skill handles
- When to activate

## Implementation Details
[Your instructions here]

## Resources
- `/resources/file1.md`
- `/resources/script.py`
```

### Skill Priority Guidelines
- **High**: Core functionality (WebContainer, API generation)
- **Medium**: Common features (database, testing)
- **Low**: Nice-to-have (optimization, styling)

---

## Appendix B: Troubleshooting

### WebContainer Won't Boot
```bash
# Clear browser cache
# Check browser console for errors
# Verify Service Worker registration:
navigator.serviceWorker.getRegistrations()
```

### Tests Failing in CI
```bash
# Run locally with same Node version
pnpm test --coverage

# Check for async timing issues
pnpm test --bail
```

### Build Errors
```bash
# Clear node_modules and reinstall
rm -rf node_modules pnpm-lock.yaml
pnpm install

# Check TypeScript version
pnpm list typescript
```

---

**END OF AGENTS.MD**
