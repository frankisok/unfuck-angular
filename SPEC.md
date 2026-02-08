# Angular Codebase Modernizer

## Project Overview

An AI-powered automation tool that modernizes Angular repositories through staged, webhook-triggered passes. The tool orchestrates official Angular migration schematics with additional cleanup, verification, and safety rails—opening PRs only when all tests pass.

## Problem Statement

Angular provides official migration schematics for:
- Standalone component conversion
- Control flow syntax migration (`*ngIf`/`*ngFor`/`*ngSwitch` → `@if`/`@for`/`@switch`)
- Signals-based state management

However, these schematics:
- Often require manual intervention after each step
- May not match project formatting/linting rules
- Lack orchestration across multiple migration passes
- Don't provide safety gates (test verification, rollback on failure)
- Require developers to run commands locally

## Solution

A **meticulous, multi-pass modernizer** that:
1. Orchestrates official Angular schematics with additional polish layers
2. Provides strict safety gates between passes
3. Drives the entire workflow via webhooks for CI/CD integration
4. Opens verified PRs with comprehensive documentation

---

## Architecture

### Webhook API

**Endpoint:** `POST /modernise`

**Request Payload:**
```json
{
  "repo": "owner/repository",
  "pass": "standalone-components" | "control-flow" | "signals",
  "branchStrategy": "feature" | "epic",
  "testCommand": "npm test" | "yarn test" | "ng test",
  "scope": {
    "path": "src/app/features/auth",
    "dryRun": false,
    "diffSizeLimit": "500 lines"
  },
  "options": {
    "formatFix": true,
    "lintFix": true,
    "updateDocs": true
  }
}
```

### Modernization Passes

#### Pass 1: Standalone Components
- Convert NgModule-based components to standalone
- Update imports and dependency injection
- Remove module references
- Apply formatting and lint fixes

#### Pass 2: Control Flow Syntax
- Convert `*ngIf` → `@if`
- Convert `*ngFor` → `@for`
- Convert `*ngSwitch` → `@switch`
- Handle edge cases and nested structures

#### Pass 3: Signals Migration
- Convert `@Input()` → `input()`
- Convert `@Output()` → `output()`
- Convert component state to signals
- Update computed values with `computed()`

### Agent Workflow (Per Pass)

```
1. Validate webhook payload
2. Clone repository / fetch latest
3. Create feature branch (e.g., `modernize/standalone-components`)
4. Run Angular migration schematic for selected pass
5. Apply codemods and manual fix patterns
6. Run formatting (Prettier/ESLint)
7. Run lint fixes
8. Execute test command
9. Verify compilation (ng build)
10. Generate PR documentation:
    - Before/after code samples
    - Migration checklist
    - Breaking changes (if any)
11. Open PR with labels and reviewers
12. Report status back to webhook caller
```

### Safety Rails

| Feature | Description |
|---------|-------------|
| **Test Gates** | PR only opens if all tests pass |
| **Compilation Gates** | TypeScript must compile without errors |
| **Dry-Run Mode** | Preview changes without creating PR |
| **File-Change Budget** | Abort if diff exceeds configured limit |
| **Diff Size Limits** | Per-pass maximum line changes |
| **Automatic Rollback** | Branch abandoned on failing builds |
| **Scope Limiting** | Target specific paths with `--path` option |
| **Stop-on-Failure** | Halt sequence if any pass fails |

---

## PR Output Format

### Title Convention
```
[Modernize] Pass 1/3: Convert to Standalone Components
```

### PR Body Template
```markdown
## 🔄 Angular Modernization - Pass 1: Standalone Components

### Summary
This PR converts NgModule-based components to standalone components.

### Changes
- [ ] 15 components converted to standalone
- [ ] 3 modules removed
- [ ] Import statements updated

### Before/After Example

**Before:**
```typescript
@Component({
  selector: 'app-auth',
  templateUrl: './auth.component.html'
})
export class AuthComponent {}
```

**After:**
```typescript
@Component({
  selector: 'app-auth',
  templateUrl: './auth.component.html',
  imports: [CommonModule, FormsModule]
})
export class AuthComponent {}
```

### Verification
- ✅ All tests passing (47/47)
- ✅ TypeScript compilation successful
- ✅ Lint checks passed
- ✅ Build successful

### Next Steps
- [ ] Review and merge this PR
- [ ] Proceed to Pass 2: Control Flow Syntax

### Rollback
If issues arise, revert this PR or run: `git checkout main`
```

---

## Differentiation from Existing Tools

| Feature | Official Schematics | General AI PR Agents | **This Tool** |
|---------|---------------------|----------------------|---------------|
| Standalone migration | ✅ | ❌ | ✅ |
| Control flow migration | ✅ | ❌ | ✅ |
| Signals migration | Partial | ❌ | ✅ |
| Multi-pass orchestration | ❌ | ❌ | ✅ |
| Test gating | ❌ | Partial | ✅ |
| Formatting/lint fixes | ❌ | Partial | ✅ |
| Webhook-driven | ❌ | ❌ | ✅ |
| Dry-run mode | ❌ | ❌ | ✅ |
| File-change budgets | ❌ | ❌ | ✅ |
| Automatic rollback | ❌ | ❌ | ✅ |
| PR documentation | ❌ | Partial | ✅ |

---

## Technical Stack

- **Runtime:** Node.js / Cloud Agent
- **Webhook Handler:** Express.js or serverless function
- **Git Operations:** simple-git / isomorphic-git
- **Angular CLI:** @angular/cli (for schematics)
- **Code Parsing:** TypeScript AST
- **Formatting:** Prettier, ESLint
- **GitHub API:** Octokit (for PR creation)

---

## Demo Strategy

1. Create a public "messy Angular sample" repository with:
   - NgModule-based components
   - Legacy control flow (`*ngIf`, `*ngFor`)
   - Traditional `@Input()`/`@Output()` decorators

2. Trigger webhook with Pass 1 (standalone)
3. Show PR with before/after diffs
4. Merge and trigger Pass 2 (control flow)
5. Demonstrate failure gate (intentional breaking change)
6. Show automatic rollback behavior

---

## Future Enhancements

- **Discord/Slack notifications** for pass completion
- **Scheduled runs** (e.g., nightly modernization checks)
- **Multi-repo support** for organization-wide modernization
- **Custom pass definitions** via configuration
- **Metrics dashboard** tracking modernization progress