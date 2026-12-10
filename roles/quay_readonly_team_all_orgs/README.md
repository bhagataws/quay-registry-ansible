# quay_readonly_team_all_orgs

This Ansible role sets up pull-only access for a Quay team in one or more
organizations. In each target organization, it creates or updates the team
named `quay-wiz` (the default) with the `member` team role, grants the team
`read` permission on all existing repositories, and sets its organization-wide
default permission to `read` for future repositories.

The role does **not** create Quay user accounts or a Quay-wide/global group.
Quay teams belong to individual organizations. If `quay_team_members` is
provided, each listed, already-existing Quay username is added to the team in
every target organization. Existing team members are retained. The team can
pull images, but these permissions do not allow it to push images or create
repositories. If the team already has a higher repository permission, this
role changes it to `read`.

## Requirements

- Ansible installed on the controller that runs the playbook. The role uses
  Ansible built-in modules and does not require an additional collection.
- Network access from the controller to the Quay API over HTTPS.
- A valid Quay OAuth bearer token for an account that can administer teams,
  membership, and repository permissions in every target organization.
- Any usernames listed in `quay_team_members` must already exist in Quay.
- A trusted TLS certificate for the Quay endpoint, unless certificate
  validation is intentionally disabled.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `quay_api_url` | `https://quay-crc.cafeco.in` | Quay base URL, without `/api/v1`. Must be set to your Quay instance URL if different. |
| `quay_api_token` | `""` | Quay OAuth bearer token. Required. The example playbook reads it from the `QUAY_API_TOKEN` environment variable. Store it securely, such as with Ansible Vault or a secret manager. |
| `quay_api_validate_certs` | `true` | Validate Quay's TLS certificate. Prefer installing/trusting the correct CA rather than disabling validation. |
| `quay_team_name` | `quay-wiz` | Name of the team created or updated in each target organization. |
| `quay_organizations` | `[]` | Organization names to target. If empty, discover organizations visible to the token's account where it is an organization administrator. |
| `quay_team_members` | `[]` | Existing Quay usernames to add to the team in every target organization. |

When organizations are discovered automatically, only organizations visible to
the token's account and administered by that account are targeted. Set
`quay_organizations` explicitly to select specific organizations; the token
must still be able to administer each one. Organizations created later are not
included until the playbook is run again.

## Run the playbook

From the repository root, install Ansible if it is not already available, then
provide the token to the example playbook. This prompts without echoing the
token:

```sh
read -rsp "Quay API token: " QUAY_API_TOKEN
echo
export QUAY_API_TOKEN
ANSIBLE_ROLES_PATH=roles ansible-playbook -i localhost, examples/apply_quay_readonly_team.yml
unset QUAY_API_TOKEN
```

The example targets organizations discovered for the authenticated account
and does not add any users by default. To use a different Quay URL, choose
specific organizations, or add existing users, pass variable overrides:

```sh
ANSIBLE_ROLES_PATH=roles ansible-playbook -i localhost, \
  examples/apply_quay_readonly_team.yml \
  -e '{"quay_api_url":"https://quay.example.com","quay_organizations":["org-a","org-b"],"quay_team_members":["image-scanner"]}'
```

The command above creates or updates the default `quay-wiz` team in `org-a` and
`org-b`, grants it read access to existing and future repositories, and adds
`image-scanner` to both teams. Omit `quay_organizations` or set it to `[]` to
use organization discovery instead. To change the team name, include
`"quay_team_name":"your-team-name"` in the extra variables.
