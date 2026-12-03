# My Neovim Config
From environment to environment, I realized I reconfigure my neovim config and I wanted to merge all my personal configuration by creating this repo while refactoring and using latest versions.

# In case we need to install another auto-completion plugin, here is the source:
https://cmp.saghen.dev/configuration/sources#community-sources

# After installation
- Use `NVIM_APPNAME=nvim-config` with this repository at `~/.config/nvim-config`.
- Run `:checkhealth`!

Fresh installs bootstrap the Lazy revision recorded in `lazy-lock.json`, rather
than downloading the latest manager. Existing manager checkouts are left alone.
Fresh bootstraps use a temporary directory, so an interrupted download does not
leave an incomplete manager installed. Failures exit without waiting for keyboard
input in headless mode. Kanagawa updates clear only its generated theme cache;
the configured theme then recompiles with your overrides when loaded.

