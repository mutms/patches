# MuTMS distribution

**MuTMS (Multi-Tenant Management System)** is a GPL 3.0-licensed suite of plugins for Moodle™ LMS
that brings additional features to standard Moodle installations — multi-tenancy,
structured learning programs, certifications, and more — with no commercial restrictions and no
vendor lock-in.

MuTMS with Moodle LMS is available in two repositories:

- [mutms/mutms](https://github.com/mutms/mutms) — the full MuTMS distribution: patched Moodle LMS
  with all MuTMS plugins included, ready to deploy.
- [mutms/patches](https://github.com/mutms/patches) — patched Moodle LMS only, without the plugins.

All plugins are designed to work together, but **every plugin except Multi-tenancy can be installed
individually into a standard Moodle LMS** — no patches needed.

## Plugins

- [Multi-tenancy](https://github.com/mutms/moodle-tool_mutenancy) — Partition a single Moodle instance into isolated tenants, each with their own users, courses, and settings. Requires the patched Moodle LMS.
- [Programs](https://github.com/mutms/moodle-tool_muprog) — Define structured learning paths, manage enrolments, track progress, and automate completion across a program as a whole.
- [Certifications](https://github.com/mutms/moodle-tool_mucertify) — Issue and manage certifications tied to program completion, with expiry and renewal cycle support.
- [Training credits](https://github.com/mutms/moodle-tool_mutrain) — Allocate credit budgets and gate access to learning activities based on available credits.
- [Supervisors & teams](https://github.com/mutms/moodle-tool_murelation) — Model learner–supervisor relationships so managers can monitor team progress and compliance.
- [Custom home pages](https://github.com/mutms/moodle-tool_muhome) — Configure cohort- and tenant-specific dashboards and landing pages.
- [Interactive book](https://github.com/mutms/moodle-mod_mubook) — A structured, page-based content module for course materials.
- [Compromised password blocking](https://github.com/mutms/moodle-tool_mupwned) — Blocks known breached passwords via HaveIBeenPwned, using k-Anonymity so passwords never leave Moodle.
- [Privileged sessions](https://github.com/mutms/moodle-tool_musudo) — Sudo-style privilege escalation for admins, reducing risk during routine work.
- [Log-in-as via Incognito](https://github.com/mutms/moodle-tool_muloginas) — Opens impersonated sessions in a new Incognito window, keeping the admin session active.
- [Universal catalogue](https://github.com/mutms/moodle-tool_mucatalog) — A unified catalogue of courses, programs, and certifications.
- [Advanced cohorts](https://github.com/mutms/moodle-tool_mucohort) — Curated and rule-based cohorts with delegated management, exceptions, bulk changes and role synchronisation.
- [Advanced report builder](https://github.com/mutms/moodle-tool_mureport) — Advanced report builder for standard Moodle installations.
- [Markdown slide deck](https://github.com/mutms/moodle-mod_mudeck) — Slide presentations created right inside Moodle courses, no PowerPoint and no uploads.
- [SAML authentication](https://github.com/mutms/moodle-auth_musaml) — Users log in through SAML 2.0 identity providers, such as Google Workspace, Keycloak, Microsoft Entra ID, Okta or Zitadel.

## Installation

### Just trying it out

Use [mdl-demo](https://github.com/mutms/mdl-demo) to run a MuTMS demo site on your own computer
with one command — no web server, database or PHP to set up.

### Individual plugins in standard Moodle LMS

Install the plugins you need into an existing Moodle LMS like any other plugin, together with
[MuTMS libraries](https://github.com/mutms/moodle-tool_mulib) required by all of them.
All MuTMS plugins are listed in the [CAMP registry](https://camp-registry.org).
Check each plugin's README for its other dependencies.

### Full distribution with multi-tenancy

Multi-tenancy needs a patched Moodle LMS, the full [mutms/mutms](https://github.com/mutms/mutms)
distribution includes it together with all MuTMS plugins. Use it in place of a standard Moodle LMS:

- download _Source code (zip)_ of the latest [release](https://github.com/mutms/mutms/releases), or
- clone it with git:

  ```bash
  git clone https://github.com/mutms/mutms.git
  ```

See the [installation documentation](https://docs.mutms.org/mutms/installation/) for full setup instructions.

## Documentation

See [online documentation](https://docs.mutms.org/).

## Support

Open an issue in the relevant plugin repository for community support.

For support, see [mutms.org#support](https://www.mutms.org/#support).

## License

MuTMS is free and open source software, licensed under the GNU General Public License v3.0.

> Moodle™ is a trademark of Moodle Pty Ltd. MuTMS is an independent open-source
> project and is not affiliated with or endorsed by Moodle Pty Ltd.
