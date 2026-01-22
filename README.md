# Structurizr DSL Extension for Zed

A [Zed](https://zed.dev) extension that provides syntax highlighting for the [Structurizr DSL](https://structurizr.com/dsl), used for defining C4 architecture models.

## Features

- Syntax highlighting for `.dsl` files
- Bracket matching
- Line comments (`#`, `//`) and block comments (`/* */`)

## Installation

### From Zed Extensions (coming soon)

Once published, you can install this extension directly from Zed's extension marketplace.

### Manual Installation (Development)

1. Clone this repository
2. In Zed, open the command palette and run `zed: install dev extension`
3. Select the `zed-structurizr` directory

## Supported File Types

- `.dsl` - Structurizr DSL files

## Example

```structurizr
workspace "Getting Started" "An example workspace" {
    model {
        user = person "User" "A user of the system"
        softwareSystem = softwareSystem "Software System" "My software system"

        user -> softwareSystem "Uses"
    }

    views {
        systemContext softwareSystem "SystemContext" {
            include *
            autolayout lr
        }

        styles {
            element "Person" {
                shape Person
            }
        }
    }
}
```

## Credits

- Tree-sitter grammar by [Jostein Kjønigsen](https://github.com/josteink/tree-sitter-structurizr)

## License

MIT
