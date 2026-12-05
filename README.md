# DevSpace

DevSpace is a local development environment manager for Windows. It installs, configures, starts and stops the web servers, databases and languages you need to build websites and web applications.

It is a single portable program: everything it uses (servers, languages, settings, projects) stays in its own folder.

## Features

- **Services:** Apache or Nginx, MySQL or MariaDB, PostgreSQL, MongoDB, Redis, Memcached and Mailpit, started together or one by one.
- **A domain for every project:** each folder in `www` becomes a site such as `http://my-project.localhost`. The address format can be changed, for example to `.test`.
- **Local HTTPS:** DevSpace creates the certificates with its own certificate authority, limited to local names.
- **Several versions side by side:** PHP, Node.js, Python, Go, Java, .NET and Rust. Switch from the main window.
- **Project profiles:** a `.stack` file in each project records the versions it uses. DevSpace applies them when you select the project.
- **New projects from a template:** Laravel, Symfony, WordPress, Django, Next.js, React, Angular, Go, Rust, ASP.NET Core and more, with their database. DevSpace first checks that the languages and tools they need are installed.
- **Built-in downloads:** install servers, languages and tools without leaving DevSpace.
- **PHP extensions:** search and install the ones PHP does not include, such as Redis, MongoDB or OpenTelemetry. DevSpace looks for the Windows build on GitHub and on php.net.
- **dump() and dd() in their own window:** see the values your Laravel, Symfony and Drupal projects dump, without cluttering the page. Open the PHP menu and choose **Dump**.
- **All logs on one page:** see the errors and warnings of your projects, the services and DevSpace, and delete the logs you no longer need. Open the DevSpace menu and choose **View/delete logs**.
- **Extras:** Xdebug, local mail capture with Mailpit, sharing a site with ngrok, and an interface in 33 languages.

## Available software

You can install all of these from DevSpace:

| Category | Software |
|---|---|
| Web servers | Apache, Nginx |
| Databases and caches | MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Memcached |
| Languages | PHP, Node.js, Python, Go, Java, .NET SDK, Rust |
| Language tools | Composer, PIE (PHP extensions), MinGW-w64 (for Rust) |
| Database tools | phpMyAdmin, Adminer, HeidiSQL, DBeaver, MongoDB Compass, Robo 3T |
| Editors | VS Code, VSCodium, Notepad++ |
| Other tools | Git, Cmder, Mailpit, ngrok |

### Project templates

| Technology | Templates |
|---|---|
| PHP | Laravel, Symfony, CodeIgniter, WordPress, Drupal, Joomla |
| JavaScript and TypeScript | React, Next.js, Vue.js, Nuxt, Angular, Node.js, NestJS, Expo (React Native) |
| Python | Django, Flask |
| Go | net/http, Gin, Laravel for Go |
| Rust | Console, Axum, Actix Web, Laravel for Rust |
| .NET | ASP.NET Core (Web, MVC, Web API), Blazor, Console |

You can also start from a blank project.

## Requirements

- 64-bit Windows 10 or 11
- An internet connection to download the services and languages

## Getting started

1. Download the DevSpace zip file from the [latest release](../../releases/latest). The "Source code" files that GitHub lists there do not contain the program.
2. Extract it to a short path such as `C:\DevSpace`, outside OneDrive and without accented characters.
3. Run `DevSpace.exe`.
4. Open **Manage Services/Tools/Languages** and install what you need, for example Apache, PHP and MariaDB.
5. Click **Start All**.
6. Choose **Create new project** and pick a template.

Windows may ask for permission when DevSpace updates the `hosts` file, trusts its certificate authority, or installs the Microsoft Visual C++ runtime.

For a guided tour, open the DevSpace menu and choose **Getting started**.

## Updates

In **Settings → General** you can click **Check for updates**, or turn on **Update DevSpace automatically** (off by default). The new version is installed when DevSpace restarts. Your settings, projects and databases are kept, and so are the configuration files you changed: the new copy is saved next to them with the extension `.new`.

Updates are available from version 0.8.9. From an older version, download the zip file once and extract it over your DevSpace folder, without replacing `etc\devspace\devspace.ini`.

## Folders

| Folder | Contents |
|---|---|
| `bin` | Installed servers, languages and tools |
| `etc` | Settings and configuration templates |
| `www` | Your projects |
| `data` | Databases and service data |
| `tmp` | Logs and temporary files |

You can add download addresses in `etc\devspace\packages.conf` and project templates in `etc\devspace\sites.conf`.

## Security

DevSpace is meant for local development only. Its databases are created without a password, so do not expose them to the internet.

Never share the `etc\ssl` folder: it contains the private keys of your certificates.

## License

DevSpace is free to use, also for commercial work. Modifying or redistributing it is not allowed. See [LICENSE](LICENSE) for the full terms.

## Built with

[Rust](https://www.rust-lang.org/) and [Slint](https://slint.dev/).
