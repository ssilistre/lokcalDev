# LokcalDev

Run PHP sites side by side on macOS and Windows. Give each project its own
`.test` domain, PHP version and HTTPS certificate, then manage Nginx and
MariaDB from the same desktop app.

**[Download the latest release][release]** · [Setup guide][guide] ·
[Source-available license](LICENSE)

![LokcalDev with PHP 8.1 running and PHP 8.4 installed][php-panel]

## Quick start

Choose the installer for your computer from the [release assets][release].

| Platform | Installer | Installation |
| --- | --- | --- |
| macOS on Apple Silicon | `.dmg` | Drag LokcalDev into Applications. |
| Windows x64 | `-setup.exe` or `.msi` | Run the installer. |

On macOS, install [Homebrew](https://brew.sh/) so LokcalDev can install PHP
and Nginx. On Windows, LokcalDev downloads the binaries when you install
each service.

### Run your first PHP site

1. Open **PHP**, install PHP 8.4 and select **Start** if it isn't running.
2. In **Services**, install and start **Nginx**.
3. Open **Sites → Add Site**. Name the site `hello`, choose **Blank Site**
   and keep the default domain `hello.test`.
4. Pick an empty folder for **Document Root**, select PHP 8.4 and leave
   **Enable SSL** off. Click **Create Site**.
5. Open the address shown in **Sites**. With the default settings,
   `http://hello.test:8080` shows a welcome page with the active PHP version.

To check which version your own code runs on, save this as `version.php` in
the same folder and open `http://hello.test:8080/version.php`.

```php
<?php
echo 'Running PHP ' . PHP_VERSION;
```

You should see `Running PHP 8.4` followed by the patch version.

To compare versions, install and start PHP 8.3. Add a second blank site
named `legacy` with its own folder. Under **PHP Version**, select **PHP 8.3**
before clicking **Create Site**. Copy `version.php` into that folder and open
`http://legacy.test:8080/version.php`. The new site runs PHP 8.3 while
`hello.test` keeps running PHP 8.4.

## Working with sites

- **Sites** offers WordPress, Laravel and Fat-Free Framework templates. For
  an existing project, choose **Blank Site** and point **Document Root** at
  its public directory.
- **PHP** manages versions 8.1 through 8.4, extensions and `php.ini` settings.
- In **SSL → SSL Setup**, install [mkcert][mkcert] and its local root CA
  before enabling SSL for a site. The default HTTPS port is `8443`.
- In **Database**, install MariaDB, select **Initialize Database**, then
  **Start**. You can also install and open phpMyAdmin here.
- Open **Logs** to follow service logs as you reload a site.
- In **Settings → About**, click **Check for Updates**. If a new version
  is available, click **Update Now**.

If a domain doesn't resolve, check **SSL → DNS**. On macOS, the automatic
resolver uses dnsmasq. Updating the hosts file on Windows or as a fallback
on macOS may require administrator approval. For a `502` response, check
that the PHP version assigned to the site is running.

## Screenshots

[Dashboard][dashboard] · [AI Assistant][assistant] · [Settings][settings]

## Security and the optional AI assistant

- Nginx, PHP-FPM and MariaDB listen on `127.0.0.1`. LokcalDev checks SHA-256
  digests for pinned binary downloads and restricts webview permissions.
- The optional **AI Assistant** sends requests to [OpenRouter][openrouter].
  Its API key is stored in macOS Keychain or Windows Credential Manager.
- The assistant can read service status. You approve actions such as starting
  or stopping services, creating or deleting sites, and writing files.

[Report a security issue privately][advisory] on GitHub.

## Build from source

Install the [Tauri 2 prerequisites][tauri] for your platform,
[Node.js 22][node] (22.12 or later in that series), [pnpm 10.29.3][pnpm]
and [stable Rust][rust].

```bash
git clone https://github.com/ssilistre/lokcalDev.git
cd lokcalDev
pnpm install --frozen-lockfile
pnpm tauri dev
```

Run `pnpm tauri build` to create a desktop bundle. The
[React and TypeScript frontend](src/) uses Tailwind CSS, shadcn/ui,
Zustand and React Router. The Rust backend exposes
[Tauri commands](src-tauri/src/commands/) and
[service managers](src-tauri/src/services/).

## Contributing

[Open an issue][issues] with your platform, steps to reproduce and what you
expected. For a pull request, run `make olc` for a quick check and `make qa`
for the full Docker test suite.

Roadmap items include Redis, PostgreSQL, Node.js version management,
Composer integration and importing or exporting environments.

## License

LokcalDev is **source-available** under the
[LokcalDev Source Available License](LICENSE). You can study the code and
use the app for personal, non-commercial local development. Commercial use
requires a separate license. Contact [hello@ssilistre.dev][email] for details.

Made by [ssilistre.dev](https://ssilistre.dev) · [Star history][stars]

[![LokcalDev on Product Hunt][ph-badge]][ph]

[release]: https://github.com/ssilistre/lokcalDev/releases/latest
[guide]: https://ssilistre.github.io/lokcalDev/
[php-panel]: screenshots/php-management.png
[mkcert]: https://github.com/FiloSottile/mkcert
[dashboard]: screenshots/dashboard.png
[assistant]: screenshots/aichat.png
[settings]: screenshots/settings.png
[openrouter]: https://openrouter.ai/
[advisory]: https://github.com/ssilistre/lokcalDev/security/advisories/new
[tauri]: https://v2.tauri.app/start/prerequisites/
[node]: https://nodejs.org/en/download
[pnpm]: https://pnpm.io/installation
[rust]: https://rustup.rs/
[issues]: https://github.com/ssilistre/lokcalDev/issues
[email]: mailto:hello@ssilistre.dev
[stars]: https://www.star-history.com/#ssilistre/lokcalDev&type=date&legend=top-left
[ph]: https://www.producthunt.com/products/lokcaldev?utm_source=badge-featured&utm_medium=badge&utm_campaign=badge-lokcaldev
[ph-badge]: https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1080055&theme=neutral&t=1771219400358
