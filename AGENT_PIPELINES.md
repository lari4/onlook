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

