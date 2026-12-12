Configured offers a single Java API for reading and updating application settings. Define the settings once, choose a storage provider, and read typed values where you need them.

## Start here

- [Quick Start](1.-Quick-Start) creates a YAML file and walks through reading, saving, and reloading it.
- [Core](2.-Core) explains how Java fields map to paths and what happens when you initialize a holder.
- [Features](3.-Features) covers optional modules for comments, validation, records, and more.
- [Providers](4.-Providers) compares YAML, JSON, HOCON, in-memory storage, SQL, and MongoDB.
- [Examples](5.-Examples) shows collection updates, validation, custom types, and test isolation.
- [Troubleshooting](6.-Troubleshooting) helps you check paths, defaults, and persistence.
- [Existing files](7.-Existing-Files) shows how to keep legacy keys and control when a file is written.
- [AI coding assistants](https://github.com/CarmJos/configured/blob/master/.doc/agents.md) explains how to install and use the project's Configured skill.
- [Javadoc](https://carmjos.github.io/configured) lists the public classes and methods.

## Architecture

| Component | What it does |
| --- | --- |
| Core | Defines configuration classes, typed values, paths, and the holder used by your application. |
| Provider | Loads and saves configuration in a particular format or backend. |
| Feature module | Adds reusable functionality such as file I/O, comment metadata, or validation. Some providers include the features they need. |

## Demo Configuration

An application might use YAML like this. The [Quick Start](1.-Quick-Start) models the `server` settings first. You can add the `database` and `logging` sections as the application grows.

```yaml
database:
  host: localhost
  port: 3306
  username: app
  name: my_database
  pool:
    max-connections: 10
    min-connections: 1
    timeout: 3000

server:
  port: 8080
  enable-ssl: false
  ssl:
    keystore-path: /path/to/keystore

logging:
  level: INFO
  file: /var/logs/app.log
```
