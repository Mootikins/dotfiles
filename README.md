# dotfiles

Install packages from the repository root with GNU Stow, for example
`stow -t "$HOME" git nvim wezterm zsh`. The repository's `.stowrc` enables
`--dotfiles`, so package paths like `dot-config` become `.config` in your home
directory. Initialize the bundled plugins with `git submodule update --init`.

The shared Zsh config sources `hosts/<short-hostname>/zshrc` after setting up
the shared environment. Host directory names use lowercase and omit the domain.
