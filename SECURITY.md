# Security policy

## Reporting a vulnerability

Please do not open a public issue for security problems.

Report them privately through GitHub: go to the **Security** tab of this repo and click **Report a vulnerability** ([direct link](https://github.com/nicedreamzapp/sky-tribe-evtol/security/advisories/new)). Only the maintainer sees the report.

Helpful details: what you found, which file it is in, how to reproduce it (or the numbers that show it), which commit you looked at, and your Node.js version if a script is involved.

I aim to reply within 3 days and to ship a fix or a clear plan within 30 days, depending on severity. You will be credited in the advisory unless you ask not to be.

## Supported versions

Fixes go into the latest design on `main`. Please check against it before reporting, since the models and numbers change often.

## What matters most here

Nothing has been built or flown yet, so the parts where a mistake could hurt someone are the checks and numbers a builder would trust:

- the geometry audits (`geometry_audit.mjs`, `interior_audit.mjs`, `hybrid_audit.mjs`), where a check that passes when it should fail could hide a prop strike or a pilot fit problem
- `performance_model.mjs` and `hybrid_energy_model.mjs`, which give hover power, thrust-to-weight and endurance; an optimistic number here is the kind that gets someone hurt on a test stand or in the air
- the milestone ladder in the README and `build_order.mjs`, which keep a person off the aircraft until unmanned and ballasted tests pass
- `sky_tribe_viewer.html`, which loads three.js from unpkg.com when it opens
