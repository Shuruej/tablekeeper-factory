# Tablekeeper Factory

Tablekeeper is a staged restaurant reservation application built as four independently runnable services. The repository also documents a reusable multi-agent engineering workflow with Architect, Builder, Red Team QA, Verifier, and Commander roles.

## What is included

- stage-1 through stage-4: independently buildable Python services, tests, browser assets, and local dependency bundles.
- mandates: reusable role instructions for the five agent seats.
- FACTORY.md: architecture, workflow, tradeoffs, and recorded validation evidence.

The public release intentionally excludes the original collaboration-room transcript and private working logs. Those contain conversation and tool-history data that are not needed to run or review the application. The private source archive retains the original evidence. This public repository therefore makes no claim that its complete collaboration transcript is publicly verifiable.

## Run the public Stage 4 demo

Requires Docker. From the stage-4 directory:

    docker build --no-cache -t tablekeeper-stage4-demo .
    docker run --rm --name tablekeeper-stage4-demo --cpus 2 --memory 2g -e PORT=8080 -p 18300:8080 tablekeeper-stage4-demo

Open http://localhost:18300. The health endpoint is http://localhost:18300/health.

The demo starts with two example restaurants and blocks internal /_test routes. Data is held in memory and resets when the container restarts. It is a demonstration, not a production hosting or persistent booking service.

## Run an individual stage

Each stage-N/RUN.md contains its own build, startup, and test instructions. Run stages in fresh containers and use disposable test data. Stage 4's public demo entrypoint is intentionally different from its internal test entrypoint.

## Tests

The stage directories contain unit and acceptance tests. For a focused local run, execute from the relevant stage directory:

    python -m unittest discover -s tests -v

Some acceptance and cross-stage checks require the other stage services to be running; see each stage's RUN.md. Shipped tests do not imply that an external evaluator's private test suite will pass.

## Security and scope

- No production credentials or personal collaboration transcript are required to run the demo.
- Do not add .env files, tokens, private keys, database exports, or real customer data.
- The application uses in-memory state and is not presented as production-ready persistence.
- No open-source license is included; public visibility does not grant additional reuse rights.
