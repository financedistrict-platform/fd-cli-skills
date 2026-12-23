# Prism Merchant Operations Reference

This reference covers Prism workflow patterns and configuration guidance. For individual tool parameters, use `fdx read prism <method> --help`.

## Merchant Setup Workflow

Setting up a new merchant follows this sequence:

1. **Authenticate**: Complete onboarding if not already authenticated (`fdx status`)
2. **Discover the provider catalog**: `fdx read prism getProviderInfo --includeCountries true` — learn valid country codes, networks, and token symbols before creating the Project
3. **Create a Project**: `fdx prism createProject --channelType <online|counter>` — sets the country, the environment and the first sales channel with its settlement networks, currencies, and wallet source together, and activates the Project. An `online` channel needs `--url`; a `counter` channel needs `--channelName`
4. **Get the channel ID**: `fdx read prism listChannels` — every settlement, wallet and token-creation command below needs it as `--channelId`
5. **Check for outstanding config**: `fdx read prism listMissingProjectSettings` — an empty list means nothing is left to fill in; an item with a `channelId` belongs to that channel
6. **Fill any gaps**: `fdx prism updateSettlementCurrencies --channelId <id>` / `fdx prism updateSettlementFx --channelId <id>` as needed
7. **Create a Project Identify Token**: `fdx prism manageProjectIdentifyToken --action create --name <name> --channelId <id> --expiration <30d|180d|365d|none>` — the secret is returned **only once** on creation, so save it immediately
8. **Invite staff** (optional): `fdx prism manageStaff --action invite`
9. **Check status**: `fdx read prism getProjectOverview` — the recommended entry point for reading a Project's status going forward

## Projects

A Project is one merchant business: its name, country, environment, staff and channels. Networks, currencies, wallets and the store URL belong to its [channels](#channels).

- **Most tools default to your active Project** — only pass `--projectId` when managing multiple Projects, except for `addChannel`, which always needs it
- `updateProjectDetails` changes the name, platform, country or environment. Renaming the Project also renames its `online` channel
- Use `--help` on `createProject` and `updateProjectDetails` for the exact JSON structures expected
- `getProjectOverview` is the recommended entry point for reading a Project's overall status — prefer it over calling earnings/settlement/payment tools separately

## Channels

A Project has at most one `online` channel (a web store) and one `counter` channel (in-person sales). Payments settle to the wallet of the channel whose token quoted them.

- **List**: `fdx read prism listChannels` — returns each channel's `id`, type, name, networks, currencies and wallet source. An empty list means the Project has no channel yet
- **Add**: `fdx prism addChannel --projectId <id> --channelType <online|counter>` — either send the networks, currencies and wallet, or send `--copyFromChannelId <id>` to copy them and the FX settings from the other channel. Currency limits are not copied. A channel cannot be removed, so confirm the Project and the type with the merchant first
- **Rename or change the store URL**: `fdx prism updateChannel --channelId <id>` with `--name` for a `counter` channel or `--url` for an `online` one
- **Read settlement settings**: `fdx read prism getSettlementSettings --channelId <id>` — networks, currencies and FX settings in one call
- **Update them individually**: `updateSettlementNetworks`, `updateSettlementCurrencies` and `updateSettlementFx`, each with `--channelId <id>`. They change that channel only
- **Reset to platform defaults**: `fdx prism resetSettlementDefaults --channelId <id>` for networks, currencies or wallet source
- Use `--help` on `addChannel` and the `updateSettlement*` tools for the exact JSON structures expected

```bash
# Start selling in person with the same networks, currencies and wallets as the web store
fdx read prism listChannels --projectId "project-guid"
fdx prism addChannel --projectId "project-guid" --channelType counter --channelName "Orchard Till" --copyFromChannelId "online-channel-guid"
```

## Payment Monitoring Workflow

For a merchant checking on their business:

1. **Quick overview**: `getRecentPayments` for recent activity with a timeframe filter (7d, 30d, 90d, 180d, 1y)
2. **Revenue summary**: `getEarnings` for total earnings, optionally filtered by date range
3. **Payment details**: `getPaymentDetails` for a specific payment — returns blockchain tx hash, chain info, asset amounts, payer address, status, settlement breakdown, and fee lines
4. **Full history**: `listPayments` with pagination and sorting for complete transaction history; `--channelIds` limits it to some channels

## Project Identify Token Management

- **Create**: Tokens are generated with a name, the `channelId` they belong to, and an `expiration` of `30d`, `180d`, `365d`, or `none` (never expires). The secret is shown only at creation — if lost, delete the token and create a new one
- **Disable vs Delete**: Disabling revokes access without removing the token (reversible). Deleting is permanent
- **Channel**: A token stays on its channel. A point-of-sale terminal needs a token of a `counter` channel
- **List**: Secret values are never returned in list responses

## Staff Management

Staff members are users granted access to a specific Project. Each `(projectId, email)` pair is an independent record with its own `staffId`. The same email may be staff on multiple projects — each one is managed separately via two Prism tools: `listStaff` (read-only) and `manageStaff` (mutating).

### Workflow

1. **List current staff**: `fdx read prism listStaff` — returns all staff with `staffId`, email, `projectId`, status (`Active`/`Revoked`), `invitedAt`, and `revokedAt`
2. **Invite**: Grant a user access to a project by email (reactivates if previously revoked on that project)
3. **Revoke**: Remove access from a specific project by `staffId`
4. **Multi-project**: To invite a user to several projects, call `invite` once per project

### Commands

```bash
# List all staff across tenant
fdx read prism listStaff

# List staff for a specific project
fdx read prism listStaff --projectId "project-guid"

# Invite staff to a specific project (reactivates if previously revoked)
fdx prism manageStaff --action invite --projectId "project-guid" --email staff@example.com

# Revoke staff from a specific project (staffId from listStaff output)
fdx prism manageStaff --action revoke --projectId "project-guid" --staffId "staff-guid"
```

### Parameters

| Param       | Required for | Format                    |
|-------------|--------------|---------------------------|
| `action`    | all          | `invite` \| `revoke`      |
| `projectId` | all          | GUID of the project       |
| `email`     | `invite`     | email string              |
| `staffId`   | `revoke`     | GUID from `listStaff`     |

**Notes:**
- Always run `listStaff` first to get `staffId` values before revoking
- Staff records are per-project — revoking from one project does not affect other project records
- To revoke all access for a user, revoke from each project individually
- Staff management is owner-only; staff cannot manage other staff via CLI

## Settlement Wallets

Settlement wallets define where a channel's payments are received. Each channel has its own.

- **Read**: `fdx read prism getWalletSettings --channelId <id>` — the authoritative settlement destination: wallet source, the merchant's own saved addresses, and the effective receiving address per network
- **Update**: `fdx prism updateWalletSettings --channelId <id> --walletSource <fd-agent|own>` — `fd-agent` routes every network to the FD-managed agent wallet given in `--walletAddress`; `own` uses the merchant's own addresses in a per-network `--networkWallets` mapping (CAIP-2 network id → address). Other channels keep their wallets
- This moves real money — confirm the addresses with the merchant before calling `updateWalletSettings`, and verify the result with `getWalletSettings` afterward
- Use `--help` on `updateWalletSettings` for the exact parameters
