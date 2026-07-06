# Local Changes to SuperDesign

This document tracks local modifications made to SuperDesign that could be contributed back to the upstream project.

---

## 2026-01-04: Allow ".." in File Paths

### File Changed
`src/tools/tool-utils.ts`

### Problem
The `validateWorkspacePath()` function blocked ALL paths containing `..`, even valid relative paths like `../README.md` when working from a subdirectory.

**Error message:**
```json
{
  "success": false,
  "error": "Path validation: Path cannot contain \"..\" for security reasons",
  "error_type": "security"
}
```

This prevented legitimate use cases like:
- Reading `../README.md` from `src/` directory
- Accessing sibling directories via relative paths
- Normal relative path navigation within the workspace

### Root Cause
Lines 68-71 in `tool-utils.ts` had an overly restrictive check:

```typescript
// Prevent directory traversal attacks
if (filePath.includes('..')) {
  return handleToolError('Path cannot contain ".." for security reasons', 'Path validation', 'security');
}
```

### Fix Applied
Removed the blanket `..` check. The existing workspace boundary check (lines 83-90) already provides security by validating that the **resolved** path stays within the workspace directory.

**Before:**
```typescript
export function validateWorkspacePath(filePath: string, context: ExecutionContext): ToolErrorResponse | null {
  try {
    // Prevent directory traversal attacks
    if (filePath.includes('..')) {
      return handleToolError('Path cannot contain ".." for security reasons', 'Path validation', 'security');
    }

    const normalizedWorkspace = path.normalize(context.workingDirectory);
```

**After:**
```typescript
export function validateWorkspacePath(filePath: string, context: ExecutionContext): ToolErrorResponse | null {
  try {
    // Note: We allow ".." in paths but validate the resolved path stays within workspace
    const normalizedWorkspace = path.normalize(context.workingDirectory);
```

### Security Considerations
This change is safe because:

1. **Workspace boundary check remains intact** (lines 83-90):
   ```typescript
   if (!resolvedPath.startsWith(normalizedWorkspace)) {
     return handleToolError(
       `Path must be within workspace directory: ${filePath}`,
       'Security check',
       'security'
     );
   }
   ```

2. The path is **resolved** before the boundary check, so `../../../etc/passwd` from `/workspace/src/` would resolve to `/etc/passwd`, which would fail the workspace boundary check.

3. Only paths that resolve to locations **within** the workspace are allowed.

### Testing
Verified that:
- `../README.md` from `src/` now works correctly
- Paths that escape the workspace (e.g., `../../../../etc/passwd`) are still blocked by the workspace boundary check

### Suggested PR Description
```
fix: Allow ".." in relative paths while maintaining workspace security

The validateWorkspacePath() function was blocking all paths containing ".."
which prevented legitimate relative path navigation like "../README.md" from
subdirectories.

This change removes the blanket ".." check while keeping the workspace
boundary validation that ensures resolved paths stay within the workspace.

Fixes: Relative path navigation within workspace
```

---

## 2026-01-04: Use Workspace Root as Working Directory

### Files Changed
- `src/services/customAgentService.ts`
- `src/providers/claudeApiProvider.ts`
- `src/providers/claudeCodeProvider.ts`

### Problem
The `workingDirectory` was set to the `.superdesign` folder instead of the workspace root. This meant the agent could only access files within `.superdesign/`, not the rest of the project.

**Error behavior:**
When Claude tried to read `../README.md` or any file outside `.superdesign`, the workspace boundary check failed because the resolved path didn't start with `.superdesign/`.

### Root Cause
All three providers set `workingDirectory` to the `.superdesign` subfolder:

```typescript
const superdesignDir = path.join(workspaceRoot, '.superdesign');
// ...
this.workingDirectory = superdesignDir;  // ❌ Restricts access to .superdesign only
```

### Fix Applied
Changed all three providers to use the workspace root as the working directory:

```typescript
const superdesignDir = path.join(workspaceRoot, '.superdesign');
// ...create .superdesign folder for outputs...

// Use workspace root as working directory (not .superdesign) to allow access to all project files
this.workingDirectory = workspaceRoot;  // ✅ Full project access
```

### Security Considerations
This change is safe because:

1. **Workspace boundary check still enforced**: Files outside the VS Code workspace are still blocked
2. **Design outputs still go to `.superdesign/`**: The agent instructions still direct design files to `.superdesign/design_iterations/`
3. **User expects full project access**: Users want Claude to analyze their existing codebase, not just the `.superdesign` folder

### Suggested PR Description
```
feat: Allow full workspace access instead of restricting to .superdesign folder

Previously, the working directory was set to .superdesign/, which prevented
the agent from reading project files like README.md, package.json, or source
code for analysis.

This change sets the working directory to the workspace root while still
creating the .superdesign folder for design outputs. The workspace boundary
check still prevents access to files outside the VS Code workspace.

Fixes: Cannot read project files from .superdesign workspace
```
