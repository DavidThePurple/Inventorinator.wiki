# Supabase Sync Setup

Inventorinator keeps a local SQLite database. Supabase sync is optional and
experimental. Export a backup before enabling it.

## 1. Enable anonymous sign-ins

Inventorinator uses anonymous Supabase users as device identities; no email is
required.

- **Hosted Supabase:** enable **Allow anonymous sign-ins** in the project's
  authentication settings.
- **Self-hosted Supabase:** set `ENABLE_ANONYMOUS_USERS=true` in the Supabase
  `.env`, then recreate the Auth service.

## 2. Run the installer

Linux, macOS, or Windows through WSL/Git Bash:

```sh
curl -fsSL \
  https://raw.githubusercontent.com/DavidThePurple/Inventorinator/v0.1.0-alpha/supabase/install-or-update.sh \
  -o install-inventorinator-supabase.sh
chmod +x install-inventorinator-supabase.sh
./install-inventorinator-supabase.sh
```

Choose:

- **Hosted:** paste the PostgreSQL connection string from the Supabase
  project's **Connect** dialog. The script reads it silently and does not save
  it.
- **Self-hosted Docker:** select the database container. The default is
  `supabase-db`; if yours differs, run:

```sh
SUPABASE_DB_CONTAINER=my-database-container \
  ./install-inventorinator-supabase.sh --self-hosted
```

The script detects the installed schema, applies only missing migrations, and
verifies the final version. Success ends with:

```text
Inventorinator schema v12 is ready.
```

Run the same installer again after updating Inventorinator. Already-applied
migrations are skipped.

For later versions, replace `v0.1.0-alpha` in the URL with the tag shown on the
release you downloaded. This keeps the installer and migrations matched to the
app. Follow [[How to Upgrade]] before replacing an existing installation.

The installer requires either PostgreSQL `psql` or Docker. If `psql` is absent
for a hosted project, it automatically uses the official PostgreSQL Docker
image.

## 3. Get the app connection details

From the Supabase **Connect** dialog or **Settings → API Keys**, copy:

- the public Project/Supabase API URL;
- the client-safe **Publishable key** (`sb_publishable_...`) or legacy `anon`
  key.

Never enter a secret key, `service_role` key, database password, dashboard
password, or JWT secret into Inventorinator.

## 4. Connect Inventorinator

1. Choose **Supabase** on first launch. If already running locally, open
   **Sync devices → Advanced**.
2. Enter the Supabase API URL and publishable key.
3. Select **Verify and continue**, then **Create shared inventory** on the
   device that should own it.

## Add another device

1. On the owner device, open **Sync devices → Add another device**.
2. On the new device, choose **Join existing inventory**—not Create.
3. Scan the QR code or enter its one-use code within 10 minutes.
4. Select **Sync now** to verify both devices.

## Troubleshooting

- **Schema/connector update required:** rerun the installer.
- **Anonymous sign-in failed:** enable anonymous users, then restart Auth.
- **Server does not respond:** enter the Supabase API gateway URL, not the
  Studio dashboard or Inventorinator connector status port.
- **Unauthorized:** use the publishable/legacy `anon` key.
- **Wrong shared inventory:** disconnect and join again using a fresh pairing
  code from the owner.

References: [Supabase anonymous sign-ins](https://supabase.com/docs/guides/auth/auth-anonymous),
[API keys](https://supabase.com/docs/guides/getting-started/api-keys), and
[self-hosting with Docker](https://supabase.com/docs/guides/self-hosting/docker).

Planned Remote Sync reliability work is tracked on the [[Roadmap]].
