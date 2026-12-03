# Digital Employees for Workbench Apps

Read when an app must select, hire, or create a digital employee. Use the available `octopus` skill for CLI setup/login; this reference covers app integration and private creation. Do not create an employee merely because the app needs conversations if an intended existing employee already exists.

## Select the operation

Distinguish using an existing employee, hiring an existing worker, and creating a new team-private worker. A command named `employee hire` is not evidence that it creates a private worker. A Portal POST example describes the desired operation, not installed CLI support; do not replay its bearer token or temporary avatar tokens.

Inspect the installed CLI version, command help, and current request/response types or command implementation. Discover from `configure team --help` and `configure employee --help`. In CLI 0.1.13, observed help exposes `configure team private-digiworkers add`, `show`, and `set`; `employee hire` is a separate entry. Recheck current help before use. Internal coverage manifests can use `create` while the public CLI exposes `add`; public help is authoritative for executable names. Generic `--body-json` help does not establish the payload schema.

If private creation is unsupported, state the proven limitation and an evidence-backed upgrade or supported next step. Do not invent aliases, substitute a public hire, or bypass the CLI with Portal HTTP.

## Create and read back

Use the user's selected team, name, responsibilities/prompt, model, access scope, and required tools/skills. Resolve mandatory missing choices from current configuration or ask only where necessary. An optional avatar must not block creation unless the current contract requires one. Reuse existing authorization; before discovery and every external write, verify CLI profile/host/account/team as required by the main skill.

Submit only supported fields. Read back the result to verify team ownership, private/market visibility, intended access, status, and model. Treat worker-definition ID (`digiWorkerId`) and team employee ID (`digiEmployeeId`) as distinct; use whichever the current conversation signature requires. Determine whether private creation already created the team employee before issuing a separate hire.

If creation times out or returns an uncertain result, reconcile through supported read-only lookup before retrying. Use returned identifiers or enough creation/ownership evidence to identify the exact object; name alone is insufficient. If the outcome cannot be resolved, report uncertainty instead of creating a duplicate. Do not invent a list command when only detail lookup exists.

## Prove usability

Check employee activation and the current user's access, then perform a minimal real conversation within the user's authorized test scope. A model in a config list does not prove its provider and runtime dependencies work. Capture actual errors; changing the employee's model, tools, access, or shared team configuration requires authorization covering that change. Do not silently fix unrelated team settings to make the demo pass.

Record verified worker/employee IDs and selected team in the app's normal configuration/documentation. Never bake this reference's examples, a particular DEMO team, or a specific model into a universal default.
