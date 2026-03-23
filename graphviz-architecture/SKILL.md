---
name: graphviz-architecture
description: Create architecture diagrams and flowcharts using Graphviz with standardized colors, shapes, and styles. Use for AWS architecture diagrams, system infrastructure diagrams, generic flowcharts, process flows, decision trees, or any connected node diagrams.
---

# Graphviz Diagramming Skill

This skill provides standardized styles and techniques for creating professional diagrams using Graphviz, including:
- **Architecture Diagrams**: AWS applications with color-coded components
- **Flowcharts**: Process flows with standard flowchart shapes (terminal, process, decision, I/O)

## Standard Color Scheme

Use this consistent color palette for different component types:

| Component Type | Fill Color | Border Color | Usage |
|---------------|------------|--------------|-------|
| **External Services** | `#FFE4E1` | `#FF6B6B` | Users, third-party APIs (Stripe, external services) |
| **AWS Services** | `#E1F5FF` | `#2196F3` | Cognito, API Gateway, CloudFront, Lambda URLs |
| **Frontend/SPA** | `#FFF3E0` | `#FF9800` | React, Vue, client-side applications |
| **Custom Code/Containers** | `#E8F5E9` | `#4CAF50` | Your application code (APIs, services, ECS, Docker containers) |
| **Lambda Functions** | `#FFF9C4` | `#FBC02D` | Individual Lambda functions (serverless application code) |
| **Message Queues** | `#E1BEE7` | `#9C27B0` | SQS, event queues |
| **Databases** | `#B2DFDB` | `#009688` | DynamoDB, RDS, data stores |

## Standard Shapes

Choose shapes based on component type:

- `shape=ellipse` - Users, external human actors
- `shape=box, style="filled,rounded"` - Most services (default)
- `shape=box3d` - Frontend applications, custom application services (to emphasize client-facing)
- `shape=cylinder` - Databases, queues, storage systems
- `shape=plaintext` - Legend and documentation elements

## Planned/Future Components

Use dashed borders for planned or future components:
```dot
node [style="filled,rounded,dashed"];
FutureService [label="Future Service"];
```

## Graph Settings Template

Start every diagram with these settings for optimal layout:

```dot
digraph MyArchitecture {
    // Graph settings
    rankdir=TB;
    compound=true;
    nodesep=0.8;
    ranksep=1.0;
    graph [fontname="Helvetica", fontsize=12];
    node [fontname="Helvetica", fontsize=12, margin=0.25, penwidth=2];
    edge [fontname="Helvetica", fontsize=10, penwidth=1.5, arrowsize=0.8];
    bgcolor="white";

    // Default node style
    node [shape=box, style="filled,rounded"];

    // Your nodes and edges here...
}
```

**Important:** The `graph [fontname="Helvetica", fontsize=12];` setting ensures that cluster subgraph labels use the same font as nodes and edges. Without this, cluster labels may render in a different font (typically Times New Roman).

## Edge Styling

- Use `label=""` for edge labels to describe the flow
- Use `dir=both` for bidirectional communication
- Use `dir=back` to reverse arrow direction while keeping logical flow in code
- Common labels: "HTTPS", "JWT", "Invoke", "Read/Write", "Enqueue", "Process"

## Legend Pattern

Always include a legend subgraph to document your color scheme:

```dot
subgraph cluster_legend {
    label="Legend";
    style=filled;
    fillcolor="#FAFAFA";
    color="#999999";
    rankdir=LR;

    node [shape=plaintext, fillcolor=white, color=white];
    legend [label=<
        <table border="0" cellborder="1" cellspacing="4">
            <tr><td bgcolor="#FFE4E1" border="1"> </td><td align="left">External Services</td></tr>
            <tr><td bgcolor="#E1F5FF" border="1"> </td><td align="left">AWS Services</td></tr>
            <tr><td bgcolor="#FFF3E0" border="1"> </td><td align="left">Frontend/SPA</td></tr>
            <tr><td bgcolor="#E8F5E9" border="1"> </td><td align="left">Custom Code/Containers</td></tr>
            <tr><td bgcolor="#FFF9C4" border="1"> </td><td align="left">Lambda Functions</td></tr>
            <tr><td bgcolor="#E1BEE7" border="1"> </td><td align="left">Message Queues</td></tr>
            <tr><td bgcolor="#B2DFDB" border="1"> </td><td align="left">Databases</td></tr>
        </table>
    >];
}
```

## High-Quality Output Commands

Generate both PNG and SVG formats for maximum quality and flexibility:

**Standalone commands:**
```bash
# High-resolution PNG (300 DPI)
dot -Tpng -Gdpi=300 architecture.dot -o architecture.png

# Vector SVG (scalable)
dot -Tsvg architecture.dot -o architecture.svg
```

## Makefile Template

A complete Makefile template is available at [Makefile.template](Makefile.template) in this skill directory. Copy it to your diagram directory for automated builds.

**Setup:**
```bash
# Copy the Makefile template to your diagram directory
cp .claude/skills/graphviz-architecture/Makefile.template ./Makefile
```

**Usage:**
```bash
# Build all .dot files in directory
make

# Build specific diagram (both PNG and SVG)
make diagram NAME=mydiagram

# Build only PNG for a specific diagram
make png NAME=mydiagram

# Build specific file directly
make mydiagram.png

# Clean all generated files
make clean

# List all source and target files
make list

# Show help
make help
```

The Makefile automatically:
- Finds all `.dot` files in the current directory
- Generates high-quality PNG (300 DPI) and SVG for each
- Supports building all diagrams or individual ones
- Provides clean, list, and help targets

## Complete Example

```dot
digraph Backend {
    // Graph settings
    rankdir=TB;
    compound=true;
    nodesep=0.8;
    ranksep=1.0;
    graph [fontname="Helvetica", fontsize=12];
    node [fontname="Helvetica", fontsize=12, margin=0.25, penwidth=2];
    edge [fontname="Helvetica", fontsize=10, penwidth=1.5, arrowsize=0.8];
    bgcolor="white";

    node [shape=box, style="filled,rounded"];

    // External entities (RED)
    node [fillcolor="#FFE4E1", color="#FF6B6B"];
    Users [label="Users/Clients", shape=ellipse];
    ThirdParty [label="Third Party API"];

    // Frontend (ORANGE)
    node [fillcolor="#FFF3E0", color="#FF9800"];
    Frontend [label="Frontend SPA\nReact", shape=box3d];

    // AWS Services (BLUE)
    node [fillcolor="#E1F5FF", color="#2196F3"];
    APIGateway [label="API Gateway"];

    // Custom Code/Containers (GREEN)
    node [fillcolor="#E8F5E9", color="#4CAF50"];
    MainAPI [label="Main API\nAWS Lambda", shape=box3d];

    // Lambda Functions (YELLOW)
    node [fillcolor="#FFF9C4", color="#FBC02D", shape=box3d];
    Worker [label="Background Worker\nAWS Lambda"];

    // Queues (PURPLE)
    node [fillcolor="#E1BEE7", color="#9C27B0", shape=cylinder];
    Queue [label="Task Queue\nSQS"];

    // Database (TEAL)
    node [fillcolor="#B2DFDB", color="#009688", shape=cylinder];
    Database [label="DynamoDB"];

    // Flows
    Users -> Frontend [label="Browser"];
    Frontend -> APIGateway [label="HTTPS"];
    APIGateway -> MainAPI [label="Requests"];
    MainAPI -> Database [label="Read/Write", dir=both];
    MainAPI -> Queue [label="Enqueue"];
    Queue -> Worker [label="Process"];
    Worker -> ThirdParty [label="API Call"];

    // Legend
    subgraph cluster_legend {
        label="Legend";
        style=filled;
        fillcolor="#FAFAFA";
        color="#999999";

        node [shape=plaintext, fillcolor=white, color=white];
        legend [label=<
            <table border="0" cellborder="1" cellspacing="4">
                <tr><td bgcolor="#FFE4E1" border="1"> </td><td align="left">External Services</td></tr>
                <tr><td bgcolor="#E1F5FF" border="1"> </td><td align="left">AWS Services</td></tr>
                <tr><td bgcolor="#FFF3E0" border="1"> </td><td align="left">Frontend/SPA</td></tr>
                <tr><td bgcolor="#E8F5E9" border="1"> </td><td align="left">Custom Code/Containers</td></tr>
                <tr><td bgcolor="#FFF9C4" border="1"> </td><td align="left">Lambda Functions</td></tr>
                <tr><td bgcolor="#E1BEE7" border="1"> </td><td align="left">Message Queues</td></tr>
                <tr><td bgcolor="#B2DFDB" border="1"> </td><td align="left">Databases</td></tr>
            </table>
        >];
    }
}
```

---

# Flowchart Diagrams

## Standard Flowchart Shapes

Use these traditional flowchart shapes for process flows:

| Shape | Graphviz | Purpose | Example |
|-------|----------|---------|---------|
| **Terminal** | `shape=oval` or `shape=ellipse` | Start/End points | "Start", "End", "Return" |
| **Process** | `shape=box` or `shape=rectangle` | Action/processing step | "Calculate Total", "Send Email" |
| **Decision** | `shape=diamond` | Conditional branching | "Is Valid?", "Has Permission?" |
| **Input/Output** | `shape=parallelogram` | Data input or output | "Read File", "Display Result" |
| **Subprocess** | `shape=box, style="filled,rounded"` | Call to another process | "Call API", "Run Validation" |

## Flowchart Styling

For clean, professional flowcharts use simple, consistent styling:

```dot
digraph Flowchart {
    // Graph settings for flowcharts
    rankdir=TB;
    nodesep=0.5;
    ranksep=0.7;
    graph [fontname="Helvetica", fontsize=11];
    node [fontname="Helvetica", fontsize=11, margin=0.2, penwidth=2];
    edge [fontname="Helvetica", fontsize=11, penwidth=1.5];
    bgcolor="white";

    // Terminal nodes (start/end)
    node [shape=oval, style=filled, fillcolor="#E0F7FA", color="#00BCD4"];
    Start [label="Start"];
    End [label="End"];

    // Process nodes
    node [shape=box, style=filled, fillcolor="#E8EAF6", color="#3F51B5"];
    Process1 [label="Initialize\nVariables"];
    Process2 [label="Calculate\nResult"];

    // Decision nodes
    node [shape=diamond, style=filled, fillcolor="#FFF8E1", color="#FFC107"];
    Decision [label="Is Valid?"];

    // Input/Output nodes (less padding for parallelograms)
    node [shape=parallelogram, style=filled, fillcolor="#FCE4EC", color="#E91E63", margin=0.05];
    Input [label="Get User\nInput"];
    Output [label="Display\nResult"];

    // Flow
    Start -> Input;
    Input -> Decision;
    Decision -> Process1 [label="Yes"];
    Decision -> Output [label="No"];
    Process1 -> Process2;
    Process2 -> Output;
    Output -> End;
}
```

## Flowchart Color Scheme

Flowcharts use a distinct Material Design palette that complements but doesn't overlap with architecture diagram colors:

- **Terminal (Start/End)**: Cyan (`#E0F7FA` / `#00BCD4`) - Fresh, suggests flow and movement
- **Process**: Indigo (`#E8EAF6` / `#3F51B5`) - Structured, methodical actions
- **Decision**: Amber (`#FFF8E1` / `#FFC107`) - Attention-grabbing for decision points
- **Input/Output**: Pink (`#FCE4EC` / `#E91E63`) - Distinct for data operations
- **Subprocess**: Light grey (`#F5F5F5` / `#757575`) - Neutral for sub-processes

Or use a monochrome scheme for simplicity:
```dot
// Monochrome flowchart
node [fillcolor="#F5F5F5", color="#424242"];
```

## Node Padding (Margin)

Different shapes render margin/padding differently. Use these values for consistent, balanced appearance:

**Recommended Margins:**
- **Global default**: `margin=0.2` (set in graph settings)
- **Parallelograms (I/O)**: `margin=0.05` (override with less padding - parallelograms naturally have more internal space)
- **Process boxes**: Inherit default `margin=0.2` (usually looks balanced)
- **Ovals (terminals)**: Inherit default `margin=0.2`
- **Diamonds (decisions)**: Inherit default `margin=0.2`

**Implementation:**
```dot
// Set global font and margin in graph settings
graph [fontname="Helvetica", fontsize=11];
node [fontname="Helvetica", fontsize=11, margin=0.2, penwidth=2];

// Override for parallelograms which need less padding
node [shape=parallelogram, style=filled, fillcolor="#FCE4EC", color="#E91E63", margin=0.05];
InputNode [label="User Input"];
```

**Why different margins?**
Parallelogram shapes naturally create more visual space due to their angled edges, so they appear to have more padding than rectangles or ovals at the same margin value. Reducing their margin to `0.05` creates visual consistency with other shapes.

## Edge Labels for Decisions

Always label decision branches clearly:

```dot
Decision -> SuccessPath [label="Yes"];
Decision -> FailurePath [label="No"];

// Or for multiple conditions
Check -> PathA [label="< 0"];
Check -> PathB [label="= 0"];
Check -> PathC [label="> 0"];
```

## Complete Flowchart Example

```dot
digraph UserAuthentication {
    rankdir=TB;
    nodesep=0.5;
    ranksep=0.7;
    graph [fontname="Helvetica", fontsize=11];
    node [fontname="Helvetica", fontsize=11, penwidth=2];
    edge [fontname="Helvetica", fontsize=10, penwidth=1.5];
    bgcolor="white";

    // Terminal
    node [shape=oval, style=filled, fillcolor="#E0F7FA", color="#00BCD4"];
    Start [label="Start"];
    End [label="End"];

    // Input/Output
    node [shape=parallelogram, style=filled, fillcolor="#FCE4EC", color="#E91E63"];
    GetCreds [label="Get Username\n& Password"];
    ShowError [label="Display\nError Message"];
    ShowSuccess [label="Display\nDashboard"];

    // Process
    node [shape=box, style=filled, fillcolor="#E8EAF6", color="#3F51B5"];
    ValidateFormat [label="Validate\nFormat"];
    CheckDB [label="Check\nDatabase"];
    CreateSession [label="Create\nSession"];
    LogFailure [label="Log Failed\nAttempt"];

    // Decision
    node [shape=diamond, style=filled, fillcolor="#FFF8E1", color="#FFC107"];
    IsFormatValid [label="Format\nValid?"];
    CredsMatch [label="Credentials\nMatch?"];

    // Flow
    Start -> GetCreds;
    GetCreds -> ValidateFormat;
    ValidateFormat -> IsFormatValid;
    IsFormatValid -> CheckDB [label="Yes"];
    IsFormatValid -> ShowError [label="No"];
    CheckDB -> CredsMatch;
    CredsMatch -> CreateSession [label="Yes"];
    CredsMatch -> LogFailure [label="No"];
    LogFailure -> ShowError;
    CreateSession -> ShowSuccess;
    ShowError -> End;
    ShowSuccess -> End;
}
```

## Flowchart Best Practices

1. **Top-to-Bottom Flow**: Use `rankdir=TB` for natural reading flow
2. **Clear Labels**: Keep decision questions simple and answerable with Yes/No
3. **Label All Branches**: Every path from a decision must be labeled
4. **Consistent Styling**: Use the same colors for the same shape types throughout
5. **Avoid Crossing Lines**: Arrange nodes to minimize edge crossings
6. **Descriptive Names**: Use action verbs for processes ("Calculate", "Validate", "Send")
7. **Single Entry/Exit**: Start with one terminal, end with one terminal (or multiple for different outcomes)

## Architecture vs Flowchart: When to Use Which

**Use Architecture Diagrams when:**
- Showing system components and their relationships
- Documenting infrastructure and services
- Illustrating data flow between systems
- Presenting high-level system design

**Use Flowcharts when:**
- Showing sequential process steps
- Documenting algorithms or logic flow
- Illustrating decision trees
- Mapping user workflows or business processes
- Showing conditional branching paths

## Best Practices

1. **Color Consistency**: Always use the standard color scheme for component types
2. **Documentation**: Include comments at the top explaining the color scheme
3. **Grouping**: Set node attributes in groups before defining nodes
4. **Labels**: Use multi-line labels (`\n`) for clarity
5. **Legend**: Always include the legend for viewer reference (architecture diagrams)
6. **Output Quality**: Generate both PNG (300 DPI) and SVG formats
7. **Makefile Setup**: Copy the Makefile template from this skill directory for easy building
8. **Visual Hierarchy**: Use shape=box3d for prominent user-facing components
9. **New Diagram Directory**: When starting a new diagram directory, offer to copy the Makefile template

## When to Use This Skill

**For Architecture Diagrams:**
- Creating AWS architecture diagrams
- Visualizing microservice architectures
- Documenting data flow and system interactions
- Planning new infrastructure
- Communicating system design to stakeholders

**For Flowcharts:**
- Documenting algorithms and business logic
- Mapping user workflows and authentication flows
- Creating decision trees
- Illustrating process flows and state machines
- Showing step-by-step procedures

**General:**
- Creating any technical documentation diagrams
- Visualizing connected systems or processes

## Example Reference

See the reference implementation at:
`/Users/jjneely/CC/cognito/backend/architecture.dot`
