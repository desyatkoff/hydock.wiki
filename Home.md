# Hydock Wiki

Welcome to the Hydock wiki!

## Installation

Choose your preferred installation method:

* `git clone` the repository and launch installer script
    ```Shell
    git clone https://github.com/desyatkoff/hydock.git && cd hydock/ && bash ./install.sh
    ```
* `curl` the installer script
    ```Shell
    bash <(curl -fsSL https://raw.githubusercontent.com/desyatkoff/hydock/main/install.sh)
    ```

## Configuration

Example `~/.config/hydock/config.toml`:

```TOML
[config]

# Shell command to execute when the app launcher is clicked
app_launcher_command = "rofi -show drun"

# Which icon to use for app launcher
app_launcher_icon = "applications-all-symbolic"

# Hide dock when unfocused
auto_hide = true

# Enable random order of app icons
# You don't actually want this, idk why did I add this
chaos_mode = false

# Anchor of the dock panel
dock_position = "bottom"

# List of application class names that should never appear in the dock
ignore_applications = [
    "rofi"
]

# Which icons to use for specified class names
override_app_icons = { "thunar" = "system-file-manager" }

# List of application class names that should always appear in the dock
pinned_applications = [
    "discord",
    "firefox",
    "kitty",
    "krita",
    "obsidian",
    "steam",
    "telegram",
    "thunar"
]

# Add app launcher button on the right
show_app_launcher = true

# Add separator between apps and app launcher
show_separator = true
```

## Styling

Example `~/.config/hydock/style.css`:

```CSS
/* Global window style */
hydock {
    border-radius: 8px;
    color: #cdd6f4;
    font-family: "Noto Sans";
    font-size: 16px;
    margin: 8px;
    min-height: 58px;
    min-width: 58px;
}

/* Dock style */
#dock {
    background-color: #1e1e2e;
    border-radius: 8px;
    border: 2px solid #11111b;
    padding: 4px;
}

/* Application icon style */
#app-icon {
    border-radius: 8px;
    padding: 4px 8px;
    min-height: 40px;
    transition: background-color 0.25s ease;
}

/* Application icon style on hover */
#app-icon:hover {
    background-color: #313244;
}

/* Application launcher icon style */
#app-launcher {
    border-radius: 8px;
    padding: 4px 8px;
    min-height: 40px;
    transition: background-color 0.25s ease;
}

/* Application launcher icon style on hover */
#app-launcher:hover {
    background-color: #313244;
}

/* Application dots box style */
#app-dots-box {
    margin: 1px;
}

/* Application dot style */
#app-dot {
    background-color: #89b4fa;
    border-radius: 50%;
}

/* Separator style */
#separator {
    background-color: #313244;
    border: 1px solid #313244;
    border-radius: 33%;
    margin: 4px;
}
```

## Contributing

Thanks for taking the time to contribute!

Open source thrives on community input, so whether you're fixing a typo, squashing a bug, or adding a new feature - you're awesome

This guide will help you get started

### How to Contribute

It's pretty simple

1. Fork the repository
2. Create your branch:
    ```Shell
    git checkout -b my-cool-feature
    ```
3. Make changes
4. Commit:
    ```Shell
    git commit -m "feat: add cool button"
    ```
5. Push:
    ```
    git push origin my-cool-feature
    ```
6. Open a Pull Request with a clear description

We'll review, discuss if needed, and merge once it's ready

### What You Can Contribute

Basically everything:

* Bug reports
* Fixes and refactors
* New features
* Documentation improvements
* Tests and test fixes

### Commit Messages

We follow the [Conventional Commits](https://www.conventionalcommits.org) standard, so your commit messages should follow this format:

```
<type>[optional scope]: <description>
```

Preferred type labels and their use cases:

* `feat` - A new feature implementation
* `impr` - An existing feature improvement
* `fix` - A bug fix
* `docs` - Documentation updates
* `refactor` - A code change that neither fixes a bug nor adds a feature
* `build` - Build system changes or dependencies changes
* `chore` - Everything else

Example commit messages:

* `feat: add cool button`
* `impr: optimize cool button so it will work faster`
* `fix: fix cool button didn't work on Mondays`
* `docs: add "Configuration" section in README.md`
* `refactor: remove unused block of code`
* `build: add "serde" as dependency in Cargo.toml`
* `chore: update demo_1.png`

### Pull Request Guidelines

* One feature per PR
* Keep your PR description short but informative
* Tag relevant issues
* Make sure it builds

We'll review as soon as possible!

### License

By contributing, you agree that your code will be licensed under the [GPL-3.0-or-later](/LICENSE)