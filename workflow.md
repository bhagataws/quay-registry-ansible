# Quay Read-Only Team Playbook Workflow

This document describes the execution order of
`examples/apply_quay_readonly_team.yml` and the
`quay_readonly_team_all_orgs` role.

## What the playbook does

For each target Quay organization, the role:

1. Ensures a team named by `quay_team_name` exists and has the organization
   role `member`.
2. Grants that team `read` permission on every existing repository.
3. Sets the team's default permission to `read` for future repositories.
4. Optionally adds the usernames listed in `quay_team_members` to the team.

The default team name is `quay-wiz`. A Quay team is scoped to an organization,
so the role works with one team of that name in each target organization.

## Execution flow

### 1. Start the play on the Ansible controller

The example playbook runs on `localhost`, uses a local connection, and does
not gather host facts. It loads the `quay_readonly_team_all_orgs` role.

The example obtains `quay_api_token` from the `QUAY_API_TOKEN` environment
variable. Role defaults provide the Quay URL, TLS certificate validation
setting, team name, and empty lists for organizations and team members. Values
in the playbook or inventory can override role defaults.

### 2. Validate the role settings

The role first checks that:

- `quay_api_url` and `quay_api_token` are non-empty.
- `quay_organizations` and `quay_team_members` are lists, not strings.

If these checks fail, Ansible stops before making Quay API calls.

### 3. Validate the API token

The role sends `GET /api/v1/user/` to Quay with the bearer token. A subsequent
assertion requires HTTP `200`.

If Quay rejects the token or the request cannot be completed, the role stops
and reports the response status and relevant troubleshooting guidance. The
token and API response are hidden from Ansible output.

### 4. Determine which organizations to process

Organization selection depends on `quay_organizations`:

- **A non-empty list was provided:** those organization names are used.
- **The list is empty:** the role checks the `/api/v1/user/` response for an
  `organizations` list, then selects organizations where the authenticated
  Quay account is an organization administrator.

The selected names are deduplicated. If no organizations are found, the role
stops. Automatic discovery can only find organizations visible to the token's
account; supplying names explicitly does not bypass the requirement that the
token be able to administer them.

### 5. Ensure the team exists in each organization

For each selected organization, the role sends a `PUT` request to:

```text
/api/v1/organization/<organization>/team/<team>
```

The request sets the team's organization role to `member`. The role accepts
HTTP `200` or `201`; any other result stops execution with an error.

This step uses the team name, such as `quay-wiz`. It does **not** create or
configure the connection between a Quay team and an Active Directory (AD)
group.

### 6. Grant read access to existing and future repositories

The role processes each selected organization in turn by including
`grant_org_repository_access.yml`.

#### 6a. List all existing repositories

For each organization, the role starts with an empty repository list, then
requests:

```text
GET /api/v1/repository?namespace=<organization>
```

If Quay returns a `next_page` token, the role requests the next page and
continues until there are no more pages. A failed request or an unexpected
response stops execution.

#### 6b. Grant read access on each existing repository

For every repository returned, the role sends a `PUT` request to:

```text
/api/v1/repository/<organization>/<repository>/permissions/team/<team>
```

The request sets the permission to `read`. Each response must be HTTP `200`
or `201`; otherwise, the role stops with an error identifying the repository.

#### 6c. Configure the default permission for future repositories

The role gets the organization's default repository permissions:

```text
GET /api/v1/organization/<organization>/prototypes
```

It looks for a default permission belonging to this team (a team delegate
whose name matches `quay_team_name` and whose kind is `team`):

- If no organization-wide default permission for the team exists, it creates
  one with role `read`.
- If one exists with a role other than `read`, it updates it to `read`.
- If one already exists with role `read`, no change is needed.

This default applies to repositories created in that organization after the
permission is configured. It does not configure future organizations; run the
playbook again when new organizations should be included.

### 7. Optionally add explicitly listed Quay users

After repository permissions have been handled for all organizations, the role
adds users if `quay_team_members` is non-empty. For every organization/user
pair, it sends a `PUT` request to:

```text
/api/v1/organization/<organization>/team/<team>/members/<username>
```

Each user must already exist in Quay, and each response must be HTTP `200` or
`201`. If the list is empty—as it is by default—this step is skipped.

This list is for explicit Quay usernames; it is separate from AD group
synchronization.

## How this relates to AD

If `quay-wiz` is already configured in Quay to sync with the intended AD
group, this playbook can use that team name without an AD-specific change. The
team-to-AD-group synchronization must be configured in Quay separately. The
playbook does not discover AD groups, configure team sync, or populate
`quay_team_members` from AD.

Before running it, confirm that the team and its AD sync configuration are
present in each target organization. The role then applies the organization
role and repository permissions described above.

## Reruns and permission changes

The playbook is intended to be run again when permissions need to be applied
to newly added repositories or organizations. Existing repository permissions
for this team are set to `read`; a higher permission for the same team is
therefore reduced. The role adds explicitly listed users but does not remove
other team members.

## Files involved

- `examples/apply_quay_readonly_team.yml` — play definition and example
  variable overrides.
- `roles/quay_readonly_team_all_orgs/defaults/main.yml` — role defaults.
- `roles/quay_readonly_team_all_orgs/tasks/main.yml` — validation,
  organization selection, team setup, and optional user membership.
- `roles/quay_readonly_team_all_orgs/tasks/grant_org_repository_access.yml` —
  existing and default repository permissions.
- `roles/quay_readonly_team_all_orgs/tasks/list_repositories.yml` — paginated
  repository listing.
