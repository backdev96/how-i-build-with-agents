# How I build with agents

I am a backend engineer working mostly in Python. I write code with Claude Code and Cursor every day. This is how I split the work between agents and what I keep for myself.

## Separate roles

I do not ask one agent to do everything in one conversation. Each role gets its own agent:

1. **Planner.** Turns the task into a plan before any code changes.
2. **Tester.** Tests the change.
3. **Reviewer.** Reads the code as a separate pass.

An agent that has just written something tends to defend it. A separate reviewer looks at the result without that history.

I also run several agents in parallel when the tasks do not depend on each other.

## Rules, skills and hooks

- **Rules and skills** hold what I would otherwise repeat in every prompt.
- **Hooks and automated checks** cover what can be verified by a machine: tests, linting and types. A rule asks the agent to do something. A hook makes sure it happened.

## What I always review myself

- Migrations, and queries that touch large tables
- Permissions and security
- Business logic

These are the places where code can pass every test and still be wrong. A query that is fine on test data can be a problem on a very large table, and a test cannot tell you that the business rule itself was misunderstood.

## The same approach in the products I build

I also build LLM assistants that act through tool calls. In one of them, a call in a chain sometimes failed, and the assistant went on to the next tool with wrong arguments.

I found it because every prompt, tool call and parameter was logged to the database. The fix had three parts:

1. A rewritten prompt
2. Typed, validated tool arguments
3. A test that keeps the failure from coming back