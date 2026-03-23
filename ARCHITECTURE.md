# intake-agent — Architecture

> Full architecture documented at Phase 2 completion (Week 15).
> System design, component breakdown, data flow, and design decisions will be added here.

## Agentic Pattern: Structured Output Agent + Tool Use

Extracts structured data from free-text inputs, validates against schema, and uses a clarification loop for incomplete inputs. Depends on `agent-core` DAL and rules engine.
