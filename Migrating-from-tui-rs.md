Ratatui is a fork of tui-rs, created to continue maintenance of the project.

The simplest approach to migrating to ratatui is to use it as drop in replacement for tui and updating the terminal libraries used (crossterm / termion). E.g.:

```toml
tui = { package = "ratatui", version = "0.20.1", features = ["crossterm"] }
crossterm = { version = "0.26.1" }
```

Or:

```toml
tui = { package = "ratatui", version = "0.20.1", default-features = false, features = ["termion"] }
termion = { version = "2.0" }
```
