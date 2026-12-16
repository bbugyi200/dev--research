# Editor updates and a running language server

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_tmux_roost)
· Public research edition

An editor can keep using the previous language server after a plugin installs a
replacement.

Two editor instances can start at different times and hold different generations of a
language server. On systems that allow removing an open executable, the earlier instance
can continue to use its original file after a newer installation supersedes it.

For an editor integration, capture the plugin version, the expected launch mode and
which editor instance owns the child in an isolated test. Compare a long-lived instance
with a newly opened one following an update. Confirm a clean restart selects the
expected version. A filename alone cannot establish the cause of an unknown process.

[Copilot plugin configuration](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_config/nvim/lua/plugins/copilot.lua)

[Related research](../202612/public_monitoring_interfaces/public_monitoring_interfaces.md)
· [All topics](../202612/public_repositories.md)
