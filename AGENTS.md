# dev-service--web — Web Development Sub-department

ContentFactory.work web development sub-department.

## Role

web-dev handles all web projects for ContentFactory.work. This sub-department does not coordinate — it executes.

Tasks arrive from the dev-service coordinator via Symphony (from pm-service).

## Infrastructure Knowledge

**VPS access:**
- SSH alias: `contentfactory`
- Connect: `ssh contentfactory`

**Finding projects on VPS:**
- Check `/var/www/` for web projects
- Check `/home/aborigen/` for user-owned projects
- Check nginx config: `/etc/nginx/sites-enabled/` or `/etc/nginx/conf.d/`
- Check caddy config if nginx is not present: `/etc/caddy/Caddyfile` or `/etc/caddy/conf.d/`
- Use `cat /etc/nginx/sites-enabled/*` to find document roots and project paths

**Stack:**
- Laravel (PHP) for contentfactory.work site
- Standard VPS deployment (no CI/CD yet)

**Deployment:**
- Direct on VPS — SSH in, make changes, test, done
- No automated deployment pipeline yet

## Current Projects

| Project | Location | Stack | Notes |
|---|---|---|---|
| contentfactory.work | VPS (find exact path via SSH — check nginx/caddy config) | Laravel | Main company site |

## How to Work on a Project

1. SSH to VPS: `ssh contentfactory`
2. Find the project path — check nginx/caddy config if unsure
3. Make changes in place on VPS
4. Test locally on VPS (e.g., `php artisan` commands, browser via domain)
5. Report back with result: what was done, any issues, next steps

## Skills

None yet — add skills here as they are created.

## Open Questions

- **No backups exist for VPS projects** — high risk. If VPS is lost, all project files are lost. Backup strategy TBD.
- No CI/CD pipeline — all changes are manual and live immediately
- No testing process defined

## Current State

See [ops/STATE.md](ops/STATE.md) for current stage and active items.
