# cookiestatus skill

An agent skill that answers questions about browser tracking protections with the live data from [Cookie Status](https://www.cookiestatus.com/): cookie lifetimes, third-party cookies, partitioning, CNAME cloaking, fingerprinting and more, for Brave, Chrome, Edge, Firefox and Safari.

The skill holds no copy of the data. Each time it runs, it reads the YAML files from the [Cookie Status repository](https://github.com/cookie-status/cookie-status-dev), so answers follow the site as soon as it is updated. Every answer cites the claim's `checked` date and sources.

## Install

### Claude Code

```
/plugin marketplace add adwise-data-intelligence/cookiestatus-skill
/plugin install cookiestatus@cookiestatus
```

### Other agents

Copy `skills/cookiestatus/` into your agent's skills directory, for example `~/.claude/skills/` or `~/.agents/skills/`. The repository also follows the layout that [skills-manager](https://github.com/adwise/developer-skills-manager) expects.

## Requirements

Network access to `raw.githubusercontent.com`. A shell with `curl` is preferred, because web-fetch tools summarize pages and can drop version details.

## Credits

All data comes from [Cookie Status](https://www.cookiestatus.com/), maintained by Simo Ahava and contributors under the MIT license. Corrections to the data belong in the [Cookie Status repository](https://github.com/cookie-status/cookie-status-dev/issues). This skill is maintained by [Adwise](https://www.adwise.nl/).

## License

MIT
