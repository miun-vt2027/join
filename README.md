# Join your DT002G project group

**Students:** use the link on Canvas, choose your group number and click **Submit new issue**.
A bot adds you to your group within a minute. If GitHub asks you to accept an invitation,
open https://github.com/orgs/miun-vt2027/invitation and click **Join**.

---

## How it works (for teachers)

1. A student opens a *Join request* issue with the form in `.github/ISSUE_TEMPLATE/join.yml`.
2. The workflow `.github/workflows/join.yml` adds the **author of the issue** to the chosen team `group-XX`.
   The username comes from GitHub, so students cannot add someone else.
3. Requests are refused when the group is full (`MAX_MEMBERS`, default 2), when the student is already
   in another group, or when the author is an organization owner. The bot always answers on the issue.
4. `.github/workflows/cleanup.yml` deletes closed requests after one day, so usernames and groups
   do not stay visible in this public repository.

### Setup

Create a **fine-grained personal access token** (Settings → Developer settings → Personal access tokens → Fine-grained tokens):

- **Resource owner:** `miun-vt2027`
- **Repository access:** only `join`
- **Organization permissions:** Members → *Read and write*
- **Repository permissions:** Issues → *Read and write*, Administration → *Read and write* (needed to delete old requests)

Save it in this repository as the secret `ORG_MEMBERS_TOKEN`
(Settings → Secrets and variables → Actions → New repository secret).
The token expires; set a reminder to renew it before the course ends.

### Canvas links

- General link: `https://github.com/miun-vt2027/join/issues/new?template=join.yml`
- Link for one group (group pre-selected): add `&group=group-05` to the link above.

### Changing the settings

Edit the `env` block at the top of `.github/workflows/join.yml`:
`MAX_MEMBERS` (students per group), `FIRST_GROUP` and `LAST_GROUP` (which teams students may join).
