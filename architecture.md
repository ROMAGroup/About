# Architecture ideas

General ideas for how ROMA software is shaped. They hold in every repo and
every language. They are ideas, not rules: the rules, and which tools and
languages each repo uses, live in the DevelopmentHandbook.

## Fast is a feature
- Start instantly and stay quiet when idle. People and agents run our tools
  thousands of times a day; every second of startup is paid every time.
- Prefer compiled, ahead-of-time code for anything run often.
- Measure before and after. A speed claim without a number does not count.

## Built for agents as much as for people
- Every tool can be driven without a person: a command line, a headless
  mode, or an API, with the same powers as its screen.
- Every screen can be read, watched, run and operated by an agent: what is
  on it, what can be done next and what happened are available as
  structured data, not only as pixels.
- Output that machines read is plain, stable and versioned. Output that
  people read is short and says what it means.

## Small parts, clear edges
- One job per part. A part's inputs, outputs and errors are written down.
- Keep the core free of input and output: rules and logic take data and
  return data. Files, network, screens and clocks sit at the edge.
- Depend on as little as possible, and only on what is well kept.
- Make illegal states impossible to build, not just checked later.

## Same input, same result
- Given the same inputs, a part gives the same result. Randomness comes
  from a seed; time comes from outside.
- This is what makes replays, tests, caching and debugging work.

## Never lose data, never leak it
- Writes are durable before they are acknowledged. Old data stays readable.
- Private by default. Secrets never sit in code, logs or reports.
- Assume every input is hostile until checked.

## Fail loud, fail early
- Errors say what failed, where, and what to do next.
- A check that can fail is tested failing. Nothing is hidden to look green.

## Grow on purpose
- Build the smallest thing the next real need requires.
- Replace a part when the evidence says so, and keep the old one until the
  new one matches it, measured.
