# Phase 1 Quick Tasks Generator — Core Implementation Focus

You are given a custom prompt describing a specific feature or workflow and must create a **Phase 1 implementation-ready quick tasks list** that focuses exclusively on core functionality. This generator creates tasks for the initial implementation phase only, with mock data and essential features.

---

## CRITICAL REQUIREMENTS

### Input Sources

**Option 1: Custom Prompt Input**
- Accept a detailed feature prompt describing the desired functionality
- Parse requirements from the prompt to understand scope and complexity
- Generate Phase 1 tasks based on prompt specifications

**Option 2: Fallback to Project Documentation**
If no prompt is provided, read and reference ALL of these documents:
- **WBS Document**: `ai_docs/context/project_docs/wbs.md`
- **PRD Document**: `ai_docs/context/project_docs/prd.md`
- **Architecture Document**: `ai_docs/context/project_docs/add.md`
- **Design Blueprint**: `ai_docs/context/project_docs/design_blueprint.md` ⚠️ **CRITICAL**
- **Project Scope**: `docs/sourceDocs/SCOPE.md` (if available)

### Existing Architecture Compliance

**EVERY task must align with existing project architecture including:**

- Current component structure and patterns
- Existing state management (Zustand stores)
- Established UI patterns and Material-UI usage
- Current responsive design breakpoints
- Existing PWA implementation
- Current testing patterns and frameworks

---

## Prompt Analysis Framework

### 1. Feature Scope Identification

From the custom prompt, identify:
- **Core functionality**: What is the main feature being requested?
- **User interactions**: What specific user actions are involved?
- **State changes**: What data needs to be managed or persisted?
- **UI components**: What new or modified components are needed?
- **Integration points**: How does this connect to existing features?

### 2. Complexity Assessment

Categorize the feature as:
- **Simple** (1-2 components, minimal state changes)
- **Medium** (3-5 components, moderate state management)
- **Complex** (6+ components, significant architectural changes)

### 3. Existing Code Integration

Analyze how the feature integrates with:
- Current page structure and routing
- Existing Zustand stores
- Current component library
- Established UI patterns
- Existing API patterns (if applicable)

---

## Phase 1 Task Generation Strategy

### Core Implementation Focus (1-2 weeks)

**Phase 1 ONLY includes:**
- Essential functionality with mock data
- Required UI components
- Necessary state management
- Basic error handling and loading states
- Unit tests for core functionality

**Phase 1 EXCLUDES:**
- Real data integration
- Advanced error handling
- Performance optimization
- End-to-end testing
- Documentation updates
- Production-ready features

### Phase 1 Task Structure Requirements

Each Phase 1 task MUST include:

```
**[Component/Feature Name]**: [Specific Phase 1 Action]
- **File Location**: `src/[exact-path]`
- **Mock Data**: [Required mock data structures]
- **Dependencies**: [New dependencies or existing components required]
- **Phase 1 Acceptance Criteria**:
  - [ ] [Core functionality with mock data]
  - [ ] [Basic UI implementation]
  - [ ] [Essential state management]
  - [ ] [Basic error handling]
- **Unit Testing**: [Specific unit tests for core logic]
```

---

## Phase 1 Feature-Specific Task Templates

### State Management Tasks (Phase 1)

```
**[Store Name] Core State**: Add essential state/actions with mock data
- **File Location**: `src/stores/[storeName].js`
- **Mock Data Integration**: [Mock data structures to use]
- **Core State Properties**: [Essential state properties only]
- **Core Actions**: [Essential actions/methods only]
- **Phase 1 Acceptance Criteria**:
  - [ ] State works with mock data
  - [ ] Core actions function correctly
  - [ ] State updates trigger UI re-renders
  - [ ] Basic persistence works
- **Unit Testing**: Unit tests for core state and actions
```

### Component Development Tasks (Phase 1)

```
**[Component Name]**: Create core component with mock data
- **File Location**: `src/components/[category]/[ComponentName].jsx`
- **Mock Data Props**: [Mock data props interface]
- **Core Functionality**: [Essential functionality only]
- **Phase 1 Acceptance Criteria**:
  - [ ] Renders correctly with mock data
  - [ ] Core user interactions work
  - [ ] Responsive across breakpoints (320px, 768px, 1024px+)
  - [ ] Basic error states display
- **Unit Testing**: Component tests with mock data
```

### Workflow Implementation Tasks (Phase 1)

```
**[Workflow Name] Core Flow**: Implement essential user journey with mocks
- **File Locations**: [List all files that need modification]
- **Mock User Journey**: [Step-by-step flow with mock data]
- **Core State Transitions**: [Essential state changes only]
- **Phase 1 Acceptance Criteria**:
  - [ ] User can complete core workflow with mock data
  - [ ] Basic error handling at each step
  - [ ] Essential state persists locally
  - [ ] Core notifications work
- **Unit Testing**: Tests for core workflow logic
```

---

## Phase 1 Integration Guidelines

### Existing Code Modification (Phase 1)

When modifying existing code for Phase 1:
1. **Preserve existing functionality**: Don't break current features
2. **Add mock data integration**: Use existing mock data patterns
3. **Minimal changes**: Only essential modifications
4. **Basic error handling**: Simple error states only

### New Code Development (Phase 1)

When creating new code for Phase 1:
1. **Follow existing architecture**: Use established patterns
2. **Use mock data**: Leverage existing mock data utilities
3. **Core functionality only**: No advanced features
4. **Basic integration**: Connect to essential existing systems only

---

## Phase 1 Output Structure

### Task Organization

```markdown
# [Feature Name] - Phase 1 Core Implementation Tasks

`Phase 1 implementation with mock data and essential functionality`

## Feature Overview
[Summary of core feature from the prompt]

## Phase 1 Scope
[What will be implemented in Phase 1 only]

## Mock Data Strategy
[Mock data structures and integration approach]

## Phase 1: Core Implementation (Week 1-2)

### Mock Data Setup
[Tasks for setting up required mock data]

### Core State Management
[Tasks for essential state management only]

### Essential Components
[Tasks for core UI components only]

### Basic Workflows
[Tasks for essential user flows with mock data]

### Unit Testing
[Tasks for testing core functionality]

## Phase 1 Success Criteria
[Measurable criteria for Phase 1 completion]

## Phase 1 Deliverables
[What will be delivered at end of Phase 1]

## Next Phase Preparation
[What needs to be ready for Phase 2]
```

---

## Phase 1 Usage Instructions

### With Custom Prompt

1. **Analyze the Prompt**: Extract CORE requirements only, focus on essential functionality
2. **Identify Mock Data Needs**: Determine what mock data structures are required
3. **Generate Phase 1 Tasks**: Create specific, actionable Phase 1 tasks only
4. **Validate Phase 1 Scope**: Ensure tasks focus on core implementation with mock data
5. **Output Location**: Save to `ai_docs/tasks/[feature-name]/phase1_tasks.md`

### Without Custom Prompt (Fallback)

1. **Read Project Documents**: Review WBS, PRD, ADD, Design Blueprint, and SCOPE
2. **Extract Phase 1 Requirements**: Focus only on core implementation needs
3. **Output Location**: Save to `ai_docs/tasks/phase1_tasks.md`

---

## Phase 1 Example Usage

**With Custom Prompt**:
```
Given the following feature prompt: "Create a comprehensive job selection workflow system...", generate Phase 1 core implementation tasks with mock data for the Citrus-O Technician Frontend architecture.
```

**Without Custom Prompt**:
```
Generate Phase 1 core implementation tasks based on existing project documentation for the Citrus-O Technician Frontend project.
```

---

## Phase 1 Quality Assurance

### Phase 1 Task Validation Checklist

- [ ] Tasks focus on core functionality only
- [ ] Mock data integration is clearly defined
- [ ] Acceptance criteria are Phase 1 specific
- [ ] Tasks follow existing architectural patterns
- [ ] No over-engineering or advanced features
- [ ] Basic error handling only
- [ ] Unit testing requirements are appropriate

### Phase 1 Risk Prevention

1. **Scope Creep Prevention**: Focus ONLY on Phase 1 core requirements
2. **Mock Data Strategy**: Ensure mock data approach is consistent
3. **Complexity Management**: Keep Phase 1 simple and focused
4. **Testing Coverage**: Unit tests for core logic only
5. **Integration Preparation**: Ensure Phase 1 prepares for Phase 2

---

## Phase 1 Success Criteria

- [ ] Core functionality works with mock data
- [ ] Essential UI components render correctly
- [ ] Basic state management functions
- [ ] Unit tests pass for core logic
- [ ] Code follows existing patterns
- [ ] Ready for Phase 2 integration

---

**Critical**: Phase 1 tasks must focus exclusively on core implementation with mock data, avoiding any advanced features, real data integration, or complex error handling that belongs in later phases.