# quay_readonly_team_all_orgs

Creates a Quay organization team named `quay-admin` with the `member` role.
In Quay, a team is scoped to one organization; the role creates one team for
each target organization. A team role alone does not grant access to every
repository, so the role also grants the team `read` permission on each existing
repository and configures a default `read` permission for future repositories.
Team members can pull images but cannot push or create repositories through
these permissions.

## Requirements

- An API token for a Quay account with administrator permissions in every
  target organization.
- The account must have permission to administer users/team membership and
  repository permissions in every target organization.
- To add users with `quay_team_members`, every listed account must already exist.
- The Ansible controller must be able to reach the Quay API over HTTPS.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `quay_api_url` | `""` | Quay base URL, without `/api/v1`. Required. |
| `quay_api_token` | `""` | Quay OAuth bearer token. Required; store it in Ansible Vault or inject it through a secret environment variable. |
| `quay_api_validate_certs` | `true` | Validate Quay's TLS certificate. |
| `quay_team_name` | `quay-admin` | Team name created in each organization. |
| `quay_organizations` | `[]` | Explicit organization names. If empty, discover organizations for which the authenticated account is an administrator. |
| `quay_team_members` | `[]` | Existing Quay usernames to add to every team. Existing team members are retained. |

With automatic discovery, this role can only find organizations visible to the
token's account and will target those where that account is an organization
administrator. To cover a specific set, pass it in `quay_organizations`; the
token must still be able to administer every listed organization. This is not a
Quay-wide global group, and it does not automatically include organizations
outside the account's visibility.
The role changes this team's permission to `read` on existing repositories and
sets its default repository permission to `read`; a previously higher
permission for this team is reduced. New organizations created after the role
runs are not discovered until the role is run again.

## Example

Set `QUAY_API_TOKEN` in the environment (or replace the example token lookup
with an Ansible Vault variable), then run:

```sh
ANSIBLE_ROLES_PATH=roles ansible-playbook -i localhost, examples/apply_quay_readonly_team.yml
```

Add an existing scanner user to every team by setting `quay_team_members`:

```yaml
quay_team_members:
  - image-scanner
```
