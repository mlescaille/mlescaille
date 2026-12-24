# Hi, I’m Mari 👋

I’m a staff software engineer at Netflix working on distributed systems and identity. I grew up in Cuba, found my way through Uruguay, and now live in California. 🇨🇺 → 🇺🇾 → 🇺🇸

Lately I’ve been thinking about how much of what makes software work lives in conversations between engineers. When an agent joins a team, how does it learn which code to imitate, what a successful API call sets in motion, or whose authority it’s acting on?

For example, if an API says a device was unlinked from an account, can someone still use an existing session on that device? I wrote about how teams could make the answer discoverable in [The Team Programming Interface](https://www.mlescaille.com/writing/team-programming-interface/).

## Experiments with agents

- [Architecture Taste](https://github.com/mlescaille/architecture-taste) looks at code, refactors, and even what a team deleted to help coding agents understand its architectural choices.
- [Authorization Evals](https://github.com/mlescaille/authz-agent-evals) tests whether explaining how accounts relate helps an audit agent catch bugs it misses when reading code alone.
- [Agent License](https://github.com/mlescaille/agent-town) puts a checkpoint outside the agent to verify who authorized a tool call and what they allowed.
- [A2A Auth Broker](https://github.com/mlescaille/a2a-auth-broker) explores what happens to that authority when one agent delegates to another, and how to revoke it across the chain.

## Knowledge graphs

- [Tanis](https://github.com/mlescaille/tanis) traces connections across regional data stores. I [wrote about what broke](https://www.mlescaille.com/writing/tanis/) when the Bloom filters used to route queries fell behind the writes.
- [Ask Folio](https://github.com/mlescaille/ask-folio) turns a résumé into a graph you can query without calling a language model. [Try it on mine](https://www.mlescaille.com/ask/).

I also write [essays](https://www.mlescaille.com/writing/) and [poetry](https://www.mlescaille.com/poetry/). Sometimes I write poems in code.

[Website](https://www.mlescaille.com/) · [X](https://x.com/mlescaille) · she/her
