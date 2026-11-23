# Zammad stack for Wodby

Zammad helpdesk with PostgreSQL, Redis, Memcached, Elasticsearch and an OpenSMTPD mail relay. Wodby routes HTTPS to Zammad's NGINX, which serves the web app, its API and its WebSocket connections.

Enter the administrator's email when creating an app. Wodby creates the first administrator during the first deploy, so Zammad's setup page is never open to visitors. Sign in with that email and the generated `admin_password` token. Then set your organization name and connect the mailboxes Zammad should turn into tickets.

Elasticsearch powers Zammad's search and can be disabled to save resources; Zammad then searches the database. Attachments are stored in PostgreSQL, so back up the database. Agent notifications go out through the OpenSMTPD relay. For reliable delivery, set your mail provider's SMTP server as Zammad's notification sender under **Admin > Channels > Email**.

Each Zammad process runs one replica. A new app takes a few minutes before its domain answers, while Zammad installs its database.

<!-- wodby:generated:start -->

## Stack contract

- [Zammad stack on Wodby](https://wodby.com/stacks/zammad)
- [Browse Wodby application stacks](https://wodby.com/stacks)
- [Zammad stack guide](https://wodby.com/docs/2.0/stacks/catalog/zammad/)
- [Wodby stack documentation](https://wodby.com/docs/2.0/stacks/)
- [Stack manifest reference](https://wodby.com/docs/2.0/stacks/template/)

## Service definitions

- [Zammad service](https://github.com/wodby/service-zammad)
- [PostgreSQL service](https://github.com/wodby/service-postgres)
- [Redis service](https://github.com/wodby/service-redis)
- [Memcached service](https://github.com/wodby/service-memcached)
- [Elasticsearch service](https://github.com/wodby/service-elasticsearch)
- [OpenSMTPD service](https://github.com/wodby/service-opensmtpd)

## What's included

| Component / service | Default configuration |
| --- | --- |
| Zammad<br>`zammad` | required; enabled by default; links: `db` → `postgres`, `redis` → `redis`, `memcached` → `memcached`, `elasticsearch` → `elasticsearch`, `sendmail` → `opensmtpd` |
| PostgreSQL<br>`postgres` | required; enabled by default; volumes: `data` 20 GB |
| Redis<br>`redis` | required; enabled by default; volumes: `data` 1 GB |
| Memcached<br>`memcached` | required; enabled by default |
| Elasticsearch<br>`elasticsearch` | optional; enabled by default; volumes: `data` 10 GB |
| OpenSMTPD<br>`opensmtpd` | optional; enabled by default |

Enabled optional services are selected by default but can be excluded when an
app is created. Disabled optional services are available but not selected by
default. Required services cannot be excluded.

## Validate the stack manifest

```bash
wodby stack validate-manifest stack.yml --org <org-id>
```

<!-- wodby:generated:end -->
