# dev-kit

Editor and tooling configuration. One clone brings the whole setup onto a
new machine.

## Layout

```
config/
├── nvim/               # submodule -> iasolb/nvim (Neovim config)
└── README.md
```

## Rules

- Each tool is a **submodule** pointing at its own repo.
- Machine-specific overrides stay out of git.

## Start here

Open the `nvim/` submodule to see the Neovim configuration this repo
carries.
