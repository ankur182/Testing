Project: Personal Jira–Xray–Confluence Engineering Progress Tracker

Act as a Senior Software Engineer, Automation Architect and Atlassian Integration Specialist.

I want to build a personal engineering progress tracking system using OpenCode, which already has access to my Jira environment.

1. Project Objective

Build an automated system that tracks my development activities across Jira and Xray and publishes the consolidated progress to a dedicated Confluence Wiki page.

Initially, this system will be used only for my personal progress tracking. Once it works reliably, I want to extend it to other team members and create a consolidated team dashboard.

My first test Jira issue is:

IVN-85986

2. Existing Environment

I currently use:

- OpenCode as my AI coding and automation agent.
- Jira Software for issue and development tracking.
- Xray integrated with Jira for test execution and test result tracking.
- Confluence for internal documentation and wiki pages.

Jira access has already been configured in OpenCode.

First, inspect the existing OpenCode configuration and identify:

- Which Jira MCP tools or integrations are available.
- Whether Jira issue details can be retrieved.
- Whether Jira comments and activity history can be accessed.
- Whether Xray Test Executions and Test Runs can be retrieved.
- Whether Confluence read and write operations are available.
- Whether existing integrations can be reused instead of introducing new ones.

Do not assume that access to Jira automatically means access to Xray or Confluence.

3. Required Workflow

When I execute a command such as:

"/sync-progress IVN-85986"

The system should:

1. Retrieve the Jira issue details.
2. Identify the issue summary, description, status, assignee, priority and relevant timestamps.
3. Fetch available comments and activity history.
4. Identify linked Xray Test Plans, Test Sets, Test Executions and Test Runs, wherever available.
5. Retrieve test execution statistics:
   - Total tests
   - Passed tests
   - Failed tests
   - Blocked tests
   - Not executed tests
   - Other statuses, if applicable.
6. Identify relevant progress updates and changes since the previous synchronization.
7. Generate a concise, technically meaningful progress summary.
8. Update my personal Confluence Wiki page.
9. Record the synchronization timestamp and Jira issue reference.

Important: Do not invent development progress based only on an issue status. Distinguish actual recorded activity from AI-generated interpretation.

4. Confluence Wiki Structure

Create a dedicated page:

Ankur Gautam – Engineering Progress Tracker

Use the existing authorized Confluence space, after identifying the appropriate space and confirming the destination with me.

The page should have the following sections:

A. Overview Dashboard

- Total Jira issues tracked.
- Completed issues.
- Issues currently in progress.
- Blocked issues.
- Overall Xray testing summary, where available.
- Last synchronization timestamp.

B. Active Jira Issues

For each issue, maintain:

- Jira issue key with clickable link.
- Issue title and description.
- Current status.
- Priority.
- Assignee.
- Creation and last updated dates.
- Linked Xray executions.
- Latest recorded progress.
- Next steps.

C. Xray Testing Progress

For each relevant Jira issue, maintain:

- Test Execution ID and link.
- Test Execution summary.
- Total test cases.
- Passed, failed, blocked and not executed counts.
- Test execution status.
- Last execution date, when available.
- Relevant test-level details and defects.

D. Daily Development Activity Log

Maintain a chronological log with:

- Date.
- Jira issue key.
- Work performed.
- Development progress.
- Testing progress.
- Bugs identified or resolved.
- Blockers.
- Next planned actions.

E. Technical Contributions

Track actual documented contributions such as:

- Backend development.
- Java and Spring Boot changes.
- API development and modifications.
- Database changes.
- Frontend changes.
- Bug fixes.
- Performance improvements.
- Testing and validation.

Do not assume these activities occurred unless supporting information exists in accessible records.

F. Blockers and Dependencies

Track:

- Blocker description.
- Related Jira issue.
- Dependency.
- Current resolution status.
- Required action.

G. Historical Progress

Maintain historical records of synchronization events and progress changes.

Avoid overwriting historical records when updating the current status.

5. Synchronization and Update Rules

Implement the following rules:

1. Jira and Xray are the sources of truth. Confluence is the reporting layer.
2. Never modify Jira issues, comments, workflows or Xray execution results as part of this project.
3. Update existing Confluence pages rather than creating duplicate pages.
4. Do not append duplicate activity entries when the same synchronization is executed multiple times.
5. Detect changes since the previous synchronization wherever possible.
6. Preserve historical progress.
7. Include clickable Jira and Xray links.
8. Use timestamps and timezone consistently.
9. Handle missing data gracefully.
10. Never publish fabricated metrics or assumed progress.

For the first implementation, generate a preview of the proposed Confluence changes and request my approval before publishing.

After the initial workflow is validated, support a configurable automatic publishing mode.

6. Technical Architecture

Build this as a modular and maintainable solution.

Suggested components:

- JiraService: Retrieves Jira issues, comments and activity.
- XrayService: Retrieves Test Executions and test results.
- ConfluenceService: Creates and updates wiki pages.
- ProgressAnalyzer: Identifies changes and generates summaries.
- ProgressRepository: Maintains synchronization history and deduplication state.
- SyncOrchestrator: Coordinates the complete workflow.

Reuse existing OpenCode MCP integrations wherever possible.

If an integration is unavailable, investigate the official Atlassian REST APIs and available Xray APIs before proposing an additional connection.

Use secure authentication:

- Never hardcode credentials or API tokens.
- Use environment variables or an approved secrets mechanism.
- Never expose tokens in logs.
- Follow existing organizational security policies.

Do not introduce an unnecessary database or complex infrastructure for the personal MVP. Prefer the simplest reliable persistence mechanism.

7. Automation

Initially support manual synchronization:

"/sync-progress IVN-85986"

Also support synchronization of multiple explicitly selected Jira issues.

Later, design the system to support:

- Scheduled synchronization.
- Jira issue update events.
- Xray execution update events.
- Automatic Confluence publishing.
- Multiple user profiles.

Do not implement continuous polling or event subscriptions until the initial manual workflow is working.

8. Error Handling and Reliability

Implement:

- API timeout handling.
- Retry handling for transient failures.
- Pagination support.
- Rate-limit handling.
- Duplicate update prevention.
- Partial failure reporting.
- Detailed but secure execution logs.

If Jira succeeds but Xray or Confluence fails, report which stage failed. Do not report the entire operation as successful.

9. Implementation Strategy

Follow these stages:

Stage 1 – Environment Discovery
Inspect existing OpenCode configuration, MCP servers, available tools, authentication and permissions.

Stage 2 – Integration Validation
Test read access to Jira issue IVN-85986, its related Xray records and the intended Confluence space.

Stage 3 – Data Model
Define a clean structure for Jira data, Xray execution data, progress summaries and synchronization history.

Stage 4 – Personal MVP
Implement synchronization for IVN-85986 only.

Stage 5 – Confluence Publishing
Create and update my personal engineering progress page.

Stage 6 – Validation
Test:

- First synchronization.
- Repeated synchronization.
- Changed Jira status.
- New Jira comment.
- Updated Xray execution.
- Failed API request.
- Missing Xray execution.
- Confluence update failure.

Stage 7 – Extensibility
Prepare the architecture for multiple Jira issues and additional team members without redesigning the entire application.

10. Expected Deliverables

I expect:

1. A clear architecture and workflow diagram.
2. An inventory of existing integrations and missing permissions.
3. A list of required API scopes and access permissions.
4. A working personal progress tracker for IVN-85986.
5. An automatically maintained Confluence Wiki page.
6. A synchronization command and usage documentation.
7. Configuration and setup instructions.
8. Test cases and validation results.
9. A roadmap for expanding this to the entire team.

11. Important Instructions

- First inspect the environment. Do not immediately start coding.
- Reuse existing integrations.
- Do not request credentials that are already configured.
- Never assume Confluence or Xray access without verifying it.
- Do not make changes to production Jira or Xray data.
- Do not create pages in an arbitrary Confluence space.
- Ask for approval before the first Confluence publication.
- Keep the implementation modular, secure and easy to maintain.
- Explain technical decisions before introducing additional infrastructure.

Start with Stage 1: inspect my existing OpenCode environment and report what is already available, what is missing and the exact next steps to build the MVP.

Do not proceed to production writes until I approve the proposed implementation.
