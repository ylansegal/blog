---
layout: post
title: "mise, Alone"
date: 2026-11-27 11:32:56 -0800
categories:
- unix
- mise
- postgres
excerpt_separator: <!-- more -->
---

I previously wrote about using [asdf and direnv together][asdf-direnv-post] to manage my project dependencies, and a [per-project postgres version][per-postgres]. I've now switched both to [mise][mise].

`mise` is a relative newcomer in the dev tooling space, and it aims to do much more than what `asdf` and `direnv` did. I'm only using it where I need it, but so far I've found it delightful.

## Tool Versions

My global `mise` configuration is pretty small. I set a `ruby` and `node` version so a few global executables work as expected, and configure idiomatic version files, which are still around in some of my projects (e.g. `.ruby-version`, `.nvmrc`):


```toml
# ~/.config/mise/config.toml
[tools]
ruby = "3.4.1"
node = "25.4.0"

[settings]
idiomatic_version_file_enable_tools = ["ruby", "node", "python"]
```

Then, per project, I typically define more specific versions:

```
# .tool-versions
ruby 3.4.1
postgres 16.4
nodejs 24.15.0
```

The `.tool-versions` files are read by `mise` exactly like `asdf` did before, and I prefer them to the idiomatic versions.

## Environment Loading

Most of my projects also rely on loading `.env`, maybe setting a path, and watching for changes. To accomplish that with `mise`, without having to check in a file that most others in my team don't need, I'm using a `mise.local.toml` file that is globally gitignored: It's meant to apply to me alone. If a `mise.toml` file is ever added to the project, I would need to evaluate which parts of `mise.local.toml` I'd still need.


```toml
# mise.local.toml
[env]
_.file = ".env"   # Loads .env file
_.path = ["bin"]  # Adds bin to path

[[watch_files]]
patterns = [".env"]
run = "true"
```

When configuring the `[env]` section, `mise` will not reload the `.env` when it changes. I like reloading on `.env` changes, and the `[[watch_files]]` section does that. The `run = "true"` is needed, because `mise` expects a run command or a task to be specified to run when a watched file changes. Reloading the environment doesn't really need a command, thus running `true` is a no-op.

## Per-project Postgres

On some projects, I need a specific version of postgres. I ported my [direnv version][per-postgres] of that setup:

`~/.config/mise/layout_postgres.sh`:

```bash
#!/usr/bin/env bash

# NOTE: The .direnv directory name is still here to avoid switching the postgres directory
# in all my projects. I'll get to that eventually.
PGDATA="${MISE_LAYOUT_DIR:-$PWD/.direnv}/postgres_$(postgres --version | awk '{ print $3 }')"
PGHOST="$PGDATA"
export PGDATA PGHOST

if [[ ! -d "$PGDATA" ]]; then
  echo "mise: initializing postgres for this project..." >&2
  initdb >&2
  cat >> "$PGDATA/postgresql.conf" <<-EOF
		listen_addresses = ''
		unix_socket_directories = '$PGHOST'
	EOF
  echo "CREATE DATABASE $USER;" | postgres --single -E postgres >&2
fi
```

And I enable it in `mise.local.toml`:


```toml
# mise.local.toml

[env]
_.source = { path = "~/.config/mise/layout_postgres.sh", tools = true }
_.file = { path = ".env", tools = true }
```

The `tools = true` on `_.source` puts the mise-managed tools on the `PATH` while the script runs. Without it, the script might pick up the wrong version of `postgres` and `initdb`, or not find them at all. On `_.file`, it's about ordering: mise applies `tools = true` directives after all others, so marking both keeps them in the order I wrote them. For one of my projects, I want to lay out postgres, which sets `PGDATA` and `PGHOST`, and then override them in `.env` (for reasons that don't matter for this post). Without `tools = true` on `_.file`, mise would load `.env` first, and the script would then overwrite those values.

## Conclusion

Moving my configuration from `asdf` and `direnv` to `mise` has been relatively easy. `mise` has lots more features that I haven't explored, and some that have delighted me right away, like pre-built ruby binaries which make installation much faster.

[per-postgres]: {% post_url 2021-07-23-per-project-postgres-with-asdf-and-direnv %}
[asdf-direnv-post]: {% post_url 2022-12-01-asdf,-direnv-together %}
[mise]: https://mise.jdx.dev/
