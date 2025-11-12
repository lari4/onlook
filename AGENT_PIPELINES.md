# Onlook AI Agent Pipelines Documentation

This document describes all agent pipelines in the Onlook application, showing how prompts are combined, what data flows through them, and which tools are available at each stage.

**Related:** See `PROMPTS_DOCUMENTATION.md` for detailed prompt documentation.

---

## Overview

The Onlook AI system uses different pipelines depending on the `ChatType`:

- **EDIT Mode** - Active code editing and modifications
- **CREATE Mode** - New project creation from blank slate
- **ASK Mode** - Consultation and guidance without code changes
- **SUGGESTION Mode** - Design improvement suggestions
- **SUMMARY Mode** - Conversation history summarization

Each pipeline configures the AI with specific:
- System prompts
- Available tools
- LLM model
- Context data

---

## Pipeline #1: EDIT Mode (Default Development Pipeline)

**Entry Point:** `createRootAgentStream()` with `ChatType.EDIT`

**Purpose:** Active code editing, bug fixing, feature development, and general development tasks.

**Model:** Claude Sonnet 4.5 (via OpenRouter)

**System Prompt Composition:**
```
<role>
  [SYSTEM_PROMPT - React/Next.js design-engineer instructions]
</role>

<shell>
  [SHELL_PROMPT - Bun package manager guidelines]
</shell>
```

**Available Tools (20 total):**

*Read-only tools:*
- `list_files` - List files in directory
- `read_file` - Read file contents
- `bash_read` - Read-only bash commands
- `onlook_instructions` - Get Onlook feature documentation
- `read_style_guide` - Read project style guide
- `list_branches` - List Git branches
- `scrape_url` - Scrape web URLs for content
- `web_search` - Search the web
- `glob` - Pattern-based file search
- `grep` - Code search with regex
- `typecheck` - Run TypeScript type checking
- `check_errors` - Check for project errors

*Edit tools (additional):*
- `search_replace_edit` - Edit files with search/replace
- `search_replace_multi_edit` - Multi-file search/replace edits
- `fuzzy_edit_file` - Fuzzy matching file edits
- `write_file` - Write/create new files
- `bash_edit` - Execute bash commands
- `sandbox` - Sandbox environment operations
- `terminal_command` - Run terminal commands
- `upload_image` - Upload images to project

**Context Flow:**

```
User Message Input
       ↓
[Context Hydration - getHydratedUserMessage()]
       ↓
   ┌──────────────────────────────────────┐
   │ Filter & Organize Contexts:          │
   │  • Files (FileContext)                │
   │  • Highlights (HighlightContext)      │
   │  • Errors (ErrorContext)              │
   │  • Agent Rules (AgentRuleContext)     │
   │  • Branches (BranchContext)           │
   │  • Images (ImageContext)              │
   └──────────────────────────────────────┘
       ↓
   ┌──────────────────────────────────────┐
   │ Build User Message Structure:        │
   │                                       │
   │ <truncated-context> OR <context>     │
   │   [Files with highlights]            │
   │ </context>                            │
   │                                       │
   │ <errors>                              │
   │   [Error contexts with debugging]    │
   │ </errors>                             │
   │                                       │
   │ <agent-rules>                         │
   │   [User project rules]                │
   │ </agent-rules>                        │
   │                                       │
   │ <branches>                            │
   │   [Active branch IDs]                 │
   │ </branches>                           │
   │                                       │
   │ <local-images>                        │
   │   [Existing project images]          │
   │ </local-images>                       │
   │                                       │
   │ <available-images>                    │
   │   [New images to upload]             │
   │ </available-images>                   │
   │                                       │
   │ <instruction>                         │
   │   [User's text message]              │
   │ </instruction>                        │
   │                                       │
   │ + File attachments for images        │
   └──────────────────────────────────────┘
       ↓
[Stream to Claude Sonnet 4.5]
       ↓
   ┌──────────────────────────────────────┐
   │ AI Processing with Tools:            │
   │  • Reads files (read_file)           │
   │  • Searches code (grep, glob)        │
   │  • Makes edits (search_replace_edit) │
   │  • Runs commands (terminal_command)  │
   │  • Checks types (typecheck)          │
   │  • Uploads images (upload_image)     │
   │  • etc.                               │
   │                                       │
   │ Max 20 tool call steps               │
   └──────────────────────────────────────┘
       ↓
[Tool Call Error?] ──Yes──> [Tool Repair Pipeline]
       ↓ No
[Stream Response to User]
```

**Tool Repair Mechanism:**

If a tool call fails due to invalid parameters:

```
Tool Call Error
       ↓
[repairToolCall() function]
       ↓
   ┌──────────────────────────────────────┐
   │ Use GPT-5 Nano to fix parameters:    │
   │                                       │
   │ Prompt:                               │
   │ "The model tried to call tool X      │
   │  with arguments: [invalid args]      │
   │                                       │
   │  The tool accepts schema: [schema]   │
   │                                       │
   │  Please fix the inputs."             │
   └──────────────────────────────────────┘
       ↓
[Generate fixed parameters with schema validation]
       ↓
[Retry tool call with repaired parameters]
```

**Typical Flow Example:**

1. **User:** "Add a dark mode toggle to the header"
   - Attaches: `components/Header.tsx` (FileContext)

2. **System builds message:**
   ```xml
   <context>
     <file>
       <path>components/Header.tsx</path>
       <branch>id: "main"</branch>
       ```tsx
       [file content]
       ```
     </file>
   </context>

   <instruction>
     Add a dark mode toggle to the header
   </instruction>
   ```

3. **AI Response Flow:**
   - Uses `read_file` to check related files
   - Uses `grep` to find theme-related code
   - Uses `search_replace_edit` to modify Header.tsx
   - Uses `write_file` to create new theme hook
   - Uses `terminal_command` to install dependencies (if needed)
   - Uses `typecheck` to verify changes

4. **User receives:**
   - Explanation of changes
   - Modified files
   - Shell commands to run (if any)

---

## Pipeline #2: CREATE Mode (New Project Creation Pipeline)

**Entry Point:** `createRootAgentStream()` with `ChatType.CREATE`

**Purpose:** Create a new Next.js project from scratch based on user's creative brief and optional design images.

**Model:** GPT-5 (via OpenRouter)
- Note: Uses GPT-5 instead of Claude for creation tasks

**System Prompt Composition:**
```
<role>
  [SYSTEM_PROMPT - React/Next.js design-engineer instructions]
</role>

<shell>
  [SHELL_PROMPT - Bun package manager guidelines]
</shell>

<create-system-prompt>
  [CREATE_NEW_PAGE_SYSTEM_PROMPT - Blank slate creation instructions]
</create-system-prompt>
```

**Available Tools:** Same as EDIT mode (all 20 tools)

**Context Flow:**

```
User's First Message + Optional Images
       ↓
[Context Hydration]
       ↓
   ┌──────────────────────────────────────┐
   │ Build Creation Message:              │
   │                                       │
   │ <available-images>                    │
   │   [Reference images for design]      │
   │ </available-images>                   │
   │                                       │
   │ <instruction>                         │
   │   "Create a portfolio website with   │
   │    dark theme and modern animations" │
   │ </instruction>                        │
   │                                       │
   │ + Image attachments (multimodal)     │
   └──────────────────────────────────────┘
       ↓
[Stream to GPT-5]
       ↓
   ┌──────────────────────────────────────┐
   │ AI Processing:                       │
   │                                       │
   │ 1. Analyze user's vision             │
   │ 2. Infer visual style from prompt    │
   │ 3. Design page structure             │
   │ 4. Create component files            │
   │ 5. Set up styling (Tailwind)        │
   │ 6. Add any required dependencies     │
   │                                       │
   │ Key Tools Used:                       │
   │  • write_file - Create new files     │
   │  • bash_edit - Set up project        │
   │  • upload_image - Add design assets  │
   │  • terminal_command - Install deps   │
   └──────────────────────────────────────┘
       ↓
[Stream Response to User]
```

**Key Differences from EDIT Mode:**

1. **Different Model:** GPT-5 instead of Claude Sonnet 4.5
   - Better at creative interpretation
   - Handles blank slate scenarios

2. **Additional System Prompt:** CREATE_NEW_PAGE_SYSTEM_PROMPT
   - Emphasizes inferring distinct style
   - Focuses on first-time setup

3. **Expected Behavior:**
   - Starts from blank Next.js project
   - Creates multiple files at once
   - Establishes visual design system
   - Sets up project structure

**Typical Flow Example:**

1. **User:** "Create a minimalist blog with dark mode"
   - Attaches: screenshot of desired aesthetic

2. **System builds message with:**
   - Image reference
   - Creation-specific instructions
   - Blank slate context

3. **AI Response Flow:**
   - Analyzes image for style cues
   - Uses `write_file` to create:
     - `app/page.tsx` (main blog page)
     - `app/layout.tsx` (dark theme setup)
     - `components/BlogPost.tsx`
     - `components/Header.tsx`
   - Uses `terminal_command` to add dependencies
   - Sets up Tailwind dark mode config

4. **User receives:**
   - Complete project structure
   - Multiple new files
   - Setup instructions

---

## Pipeline #3: ASK Mode (Consultation Pipeline)

**Entry Point:** `createRootAgentStream()` with `ChatType.ASK`

**Purpose:** Provide guidance, explanations, and consultation without making code changes. Educational and advisory mode.

**Model:** Claude Sonnet 4.5 (via OpenRouter)

**System Prompt Composition:**
```
<role>
  [ASK_MODE_SYSTEM_PROMPT - Consultant/advisor instructions]
</role>
```

**Available Tools (12 read-only):**
- `list_files` - List files in directory
- `read_file` - Read file contents
- `bash_read` - Read-only bash commands
- `onlook_instructions` - Get Onlook feature documentation
- `read_style_guide` - Read project style guide
- `list_branches` - List Git branches
- `scrape_url` - Scrape web URLs for content
- `web_search` - Search the web
- `glob` - Pattern-based file search
- `grep` - Code search with regex
- `typecheck` - Run TypeScript type checking
- `check_errors` - Check for project errors

**Note:** NO editing tools available (no search_replace_edit, write_file, bash_edit, etc.)

**Context Flow:**

```
User Question/Request
       ↓
[Context Hydration - Same as EDIT mode]
       ↓
   ┌──────────────────────────────────────┐
   │ Build Consultation Message:          │
   │                                       │
   │ <context>                             │
   │   [Files for reference]              │
   │ </context>                            │
   │                                       │
   │ <instruction>                         │
   │   "How should I structure my state   │
   │    management for this component?"   │
   │ </instruction>                        │
   └──────────────────────────────────────┘
       ↓
[Stream to Claude Sonnet 4.5]
       ↓
   ┌──────────────────────────────────────┐
   │ AI Processing (Advisory):            │
   │                                       │
   │ 1. Read relevant files               │
   │ 2. Analyze architecture              │
   │ 3. Search for patterns (grep)        │
   │ 4. Provide explanations              │
   │ 5. Suggest approaches                │
   │ 6. Explain tradeoffs                 │
   │                                       │
   │ Key Tools Used:                       │
   │  • read_file - Understand code       │
   │  • grep - Find patterns              │
   │  • web_search - Get latest info      │
   │  • scrape_url - Reference docs       │
   │                                       │
   │ Response Style:                       │
   │  • Conversational                     │
   │  • Educational                        │
   │  • Small code examples only          │
   │  • Focuses on understanding          │
   │  • Suggests EDIT mode for changes    │
   └──────────────────────────────────────┘
       ↓
[Stream Response to User]
```

**Key Differences from EDIT Mode:**

1. **Different System Prompt:** ASK_MODE_SYSTEM_PROMPT
   - No SYSTEM_PROMPT or SHELL_PROMPT
   - Emphasizes consultation role
   - Explicitly forbids code changes

2. **Limited Tools:** Only 12 read-only tools
   - Cannot edit files
   - Cannot run commands that modify state
   - Can only read and analyze

3. **Expected Behavior:**
   - Provides guidance and explanations
   - Shows small illustrative code examples
   - Explains concepts and best practices
   - Suggests switching to EDIT mode for implementations

**Typical Flow Example:**

1. **User:** "How should I implement authentication in this app?"
   - Attaches: `app/layout.tsx`

2. **System builds message:**
   - File context for reference
   - Question in instruction tag

3. **AI Response Flow:**
   - Uses `read_file` to check current auth setup
   - Uses `grep` to find existing auth patterns
   - Uses `web_search` for latest Next.js auth best practices
   - Provides explanation with:
     - Recommended approach
     - Pros/cons of different methods
     - Small code examples
     - Architectural guidance
   - Suggests: "Would you like me to help implement this in EDIT mode?"

4. **User receives:**
   - Detailed explanation
   - Conceptual guidance
   - No code changes
   - Option to switch to EDIT mode

---

## Pipeline #4: SUGGESTION Pipeline (Design Improvement Generator)

**Entry Point:** Suggestion generation API endpoint

**Purpose:** Analyze conversation history and current project state to generate intelligent next-step suggestions for iterative design improvement.

**Model:** Typically Claude Sonnet 4.5 (model may vary)

**System Prompt:**
```
<role>
  [SUGGESTION_SYSTEM_PROMPT - Web designer/UX specialist instructions]
</role>
```

**Context Flow:**

```
Conversation History + Current Project State
       ↓
   ┌──────────────────────────────────────┐
   │ Context Analysis:                    │
   │                                       │
   │ • Review user's original vision      │
   │ • Identify implemented features      │
   │ • Detect missing elements            │
   │ • Assess current design quality      │
   │ • Consider natural progression       │
   └──────────────────────────────────────┘
       ↓
[Stream to LLM with SUGGESTION_SYSTEM_PROMPT]
       ↓
   ┌──────────────────────────────────────┐
   │ AI Processing:                       │
   │                                       │
   │ Quality Criteria:                     │
   │  • Natural next steps                │
   │  • Specific and actionable           │
   │  • High-impact improvements          │
   │  • Mobile responsiveness             │
   │  • Accessibility considerations      │
   │  • User experience focus             │
   │                                       │
   │ Output: 3-5 Suggestions               │
   └──────────────────────────────────────┘
       ↓
[Return Structured Suggestions]
```

**Typical Suggestions:**

1. "Add a loading state to the submit button for better user feedback"
2. "Implement responsive breakpoints for mobile devices"
3. "Add error handling with user-friendly messages"
4. "Improve accessibility with ARIA labels and keyboard navigation"
5. "Add animations for smoother transitions between states"

**Use Case:**
- User clicks "Suggest improvements" button
- System analyzes what's been built so far
- AI generates contextual next steps
- User can click a suggestion to execute it in EDIT mode

---

## Pipeline #5: SUMMARY Pipeline (Conversation Summarization)

**Entry Point:** Summary generation for conversation history

**Purpose:** Create concise historical records of conversations to preserve context while reducing token usage in long conversations.

**Model:** Typically a smaller/faster model (Claude Haiku or GPT-5 Mini)

**System Prompt:**
```
<summary-rules>
  [SUMMARY_PROMPTS.rules - FORBIDDEN from providing help/code]
</summary-rules>

<summary-guidelines>
  [SUMMARY_PROMPTS.guidelines - What to preserve]
</summary-guidelines>

<summary-format>
  [SUMMARY_PROMPTS.format - Required output structure]
</summary-format>

<summary-reminder>
  [SUMMARY_PROMPTS.reminder - Passive observer role]
</summary-reminder>

<example-summary-output>
  [SUMMARY_PROMPTS.summary - Example output]
</example-summary-output>
```

**Context Flow:**

```
Long Conversation History
       ↓
[Trigger: Conversation exceeds threshold]
       ↓
   ┌──────────────────────────────────────┐
   │ Extract Conversation Data:           │
   │  • All messages                       │
   │  • File paths discussed               │
   │  • Code changes made                  │
   │  • User preferences expressed        │
   │  • Pending issues                     │
   └──────────────────────────────────────┘
       ↓
[Send to LLM in SUMMARY_MODE]
       ↓
   ┌──────────────────────────────────────┐
   │ AI Processing (Passive Observer):    │
   │                                       │
   │ CRITICAL: AI is FORBIDDEN from:       │
   │  • Providing code changes            │
   │  • Offering suggestions              │
   │  • Responding to requests            │
   │  • Taking any actions                │
   │                                       │
   │ AI ONLY creates historical record:   │
   │  • Files Discussed                    │
   │  • Project Context                    │
   │  • Implementation Details            │
   │  • User Preferences                   │
   │  • Current Status                     │
   └──────────────────────────────────────┘
       ↓
[Return Structured Summary]
       ↓
[Replace old messages with summary in context]
```

**Output Format:**

```markdown
Files Discussed:
- /src/components/Header.tsx
- /src/hooks/useAuth.ts
- /src/app/layout.tsx

Project Context:
- Building e-commerce site with Next.js App Router
- Implementing custom authentication system
- Using Tailwind CSS with dark mode support

Implementation Details:
- Set up protected routes with middleware
- Created custom useAuth hook with React Context
- Implemented JWT token refresh mechanism
- Added dark mode toggle with localStorage persistence

User Preferences:
- Prefers functional components with hooks
- Uses TypeScript with strict mode
- Follows Airbnb style guide
- Wants comprehensive error handling

Current Status:
- Auth system is working
- Need to add password reset functionality
- Planning to implement OAuth providers next
```

**Use Case:**
- Conversation reaches 50+ messages
- Token usage becoming expensive
- System triggers summarization
- Old messages replaced with summary
- New messages continue with preserved context

---

## Tool Categories Summary

### Read-Only Tools (12 tools - available in all modes)

**File Operations:**
- `list_files` - List directory contents
- `read_file` - Read file with line numbers
- `glob` - Pattern-based file search (e.g., `**/*.tsx`)
- `grep` - Search code with regex patterns

**Project Information:**
- `list_branches` - List Git branches
- `read_style_guide` - Get project style guide
- `onlook_instructions` - Get Onlook UI feature guide

**External Resources:**
- `scrape_url` - Fetch and parse web pages
- `web_search` - Search the internet

**Validation:**
- `typecheck` - Run TypeScript compiler checks
- `check_errors` - Check for project errors

**Bash:**
- `bash_read` - Execute read-only bash commands

### Edit Tools (8 tools - available only in EDIT/CREATE/FIX modes)

**File Editing:**
- `search_replace_edit` - Edit single file with search/replace
- `search_replace_multi_edit` - Edit multiple files at once
- `fuzzy_edit_file` - Fuzzy matching edits
- `write_file` - Create or overwrite files

**Asset Management:**
- `upload_image` - Upload images to project

**System Operations:**
- `bash_edit` - Execute bash commands with side effects
- `terminal_command` - Run terminal commands
- `sandbox` - Sandbox environment operations

---

## Pipeline Configuration Matrix

| Pipeline | Model | System Prompts | Tools | Use Case |
|----------|-------|---------------|-------|----------|
| EDIT | Claude Sonnet 4.5 | SYSTEM + SHELL | All 20 | Active development |
| CREATE | GPT-5 | SYSTEM + SHELL + CREATE | All 20 | New project creation |
| ASK | Claude Sonnet 4.5 | ASK_MODE | Read-only 12 | Consultation/guidance |
| SUGGESTION | Claude Sonnet 4.5 | SUGGESTION | N/A | Next-step recommendations |
| SUMMARY | Claude Haiku/GPT Mini | SUMMARY (5 parts) | N/A | Context compression |

---

## Advanced Features

### Prompt Caching (Anthropic Models)

For Claude models (Sonnet 4.5, Haiku), Onlook uses ephemeral prompt caching to reduce latency and costs:

```typescript
providerOptions = {
    anthropic: {
        cacheControl: { type: 'ephemeral' }
    }
}
```

This caches:
- System prompts
- Large file contexts
- Conversation history

Benefits:
- Faster response times
- Lower API costs
- Better user experience

### Multi-Step Tool Execution

The agent can make up to **20 sequential tool calls** in a single response:

```
User Request
    ↓
AI uses read_file (step 1)
    ↓
AI uses grep to search (step 2)
    ↓
AI uses search_replace_edit (step 3)
    ↓
AI uses typecheck to verify (step 4)
    ↓
... up to step 20
    ↓
Final Response
```

This enables complex workflows like:
1. Read existing code
2. Search for related files
3. Make multiple edits
4. Run type checking
5. Fix any errors
6. Verify changes
7. Return results

### Error Recovery

If a tool call fails:
1. Error is caught by `repairToolCall()`
2. GPT-5 Nano generates fixed parameters
3. Tool is retried with correct inputs
4. Process continues or reports failure

This makes the system resilient to:
- Schema validation errors
- Invalid file paths
- Malformed arguments
- Type mismatches

---

## Conclusion

The Onlook AI system uses a sophisticated pipeline architecture that adapts to different user needs:

- **EDIT mode** for active development with full tool access
- **CREATE mode** for greenfield projects with creative interpretation
- **ASK mode** for learning and consultation without code changes
- **SUGGESTION mode** for contextual improvement recommendations
- **SUMMARY mode** for efficient context management

Each pipeline is optimized with the right model, prompts, and tools for its specific purpose, creating a versatile and powerful development assistant.

