## MODIFIED Requirements

### Requirement: Select model and reasoning effort by role

The Coordinator SHALL keep the user's session model and effort and select supported settings for delegated roles. By default, the Architect and Reviewer SHALL use a suitable sub-frontier model (one tier below frontier) at high effort, and the Developer SHALL use an available balanced coding workhorse at medium effort. The Coordinator SHALL honor supported overrides, use documented model-specific effort equivalents where needed, and report consequential fallbacks.

#### Scenario: The host catalog fully describes selectable models

- **WHEN** the current host catalog identifies a suitable selectable sub-frontier model for planning and review, a suitable balanced workhorse, and their supported effort levels
- **THEN** the Coordinator selects the sub-frontier model at high effort for the Architect and Reviewer and the workhorse at medium effort for the Developer with zero HTTP requests, even if a frontier model is selectable

#### Scenario: No suitable sub-frontier model is selectable

- **WHEN** the host offers a suitable frontier model but no suitable sub-frontier model for the Architect or Reviewer
- **THEN** the Coordinator selects the frontier model at high effort or its documented equivalent for the affected role and reports the fallback

#### Scenario: The user supplies an effort override for one role

- **WHEN** the user has selected the Coordinator's session settings and specifies a supported effort for the Developer
- **THEN** the Coordinator keeps its session settings, applies the Developer's requested effort, and selects the Developer's model using the workhorse default

#### Scenario: A new model is available and its tier is unclear

- **WHEN** the host lists a selectable model whose tier or effort support would change a role assignment and the network is available
- **THEN** the Coordinator checks official model or reasoning documentation and reuses the result across roles on that host

#### Scenario: The host offers one suitable model

- **WHEN** the available options include only one suitable model for the delegated roles
- **THEN** the Coordinator reuses that model and applies each role's closest documented effort or the runtime default if the mapping is unavailable

#### Scenario: The network is unavailable

- **WHEN** the Coordinator cannot retrieve online model metadata
- **THEN** it uses local availability and capability evidence, falls back to supported host defaults for unresolved settings, and reports what it used
