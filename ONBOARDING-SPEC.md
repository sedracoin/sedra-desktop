# SEDRA Desktop — Wallet-First Onboarding & Value-Gate Spec

Status: ready to implement. Owner: desktop app (`sedracoin/sedra-desktop`).
Companion server change already live: the Metacore coordinator now rejects any earner without a
valid payout address (see "Coordinator contract" below). This spec makes the app match that at the UI.

## 1. Principle

The wallet is the user's identity and their payout / payer / mining-reward / staking key. So:

- **No value action without an open wallet.** Earn, Mine, Ask/Pay, and Stake require an OPEN wallet.
- **Exploration stays open.** Viewing the network, explorer, node status, or a free demo ask needs no wallet.
- **The open wallet's address flows into everything automatically** — the user never types or picks a
  payout id, and a placeholder id is never sent.

This closes the failure we hit: a worker earning to a placeholder id (`w-xxxx`, `home-1`) that can
never be paid. UI gate + server gate = belt and suspenders.

## 2. Wallet state machine

```
walletState = NONE | LOCKED | OPEN
```

- **NONE** — no wallet on this machine. First-run condition.
- **LOCKED** — a wallet exists but is encrypted/locked (needs password).
- **OPEN** — decrypted; `wallet.primaryAddress` (a `sedra:` address) and signing keys are available in memory.

Value actions require **OPEN**. If NONE → route to Create/Import. If LOCKED → prompt unlock. If OPEN → proceed.

## 3. First-launch flow

```
Launch
 ├─ walletState == OPEN   → Home (all tabs enabled)
 ├─ walletState == LOCKED → Unlock screen (password) → Home
 └─ walletState == NONE   → Welcome gate:  [ Create wallet ]  [ Import wallet ]  [ Explore first ]
```

### 3a. Create wallet (mandatory, careful backup)
1. Generate a BIP39 mnemonic (12 or 24 words) locally. Never leaves the device.
2. **Backup screen** — show the words. Buttons: "I've written them down" (disabled for ~5s).
3. **Confirm screen** — ask the user to re-enter 3 random word positions. Must pass to continue.
   This step is **not skippable** on create.
4. **Set a password** — encrypts the seed at rest (OS keychain or password-derived key). Confirm password.
5. Derive `primaryAddress`; walletState = OPEN → Home.

### 3b. Import wallet
1. Paste mnemonic. Validate BIP39 checksum; reject invalid with a clear message.
2. Set a password (encrypt at rest).
3. Scan/derive addresses, pick `primaryAddress`; walletState = OPEN → Home.

### 3c. Explore first
- Enter Home in **read-only** mode. Earn/Mine/Ask/Stake tiles are visible but **locked**, each with a
  single CTA: **"Connect a wallet to start"** → routes to the Create/Import gate.

## 4. The gate on value tabs

Each value action checks `walletState` before doing anything:

```
onEarn()/onMine()/onAsk()/onStake():
  if walletState == OPEN:   proceed, using wallet.primaryAddress
  elif walletState == LOCKED: showUnlock(); on success re-run the action
  else (NONE):              showWalletGate()   // Create/Import
```

No value action ever fabricates or defaults an address.

## 5. Wiring — the critical part

The open wallet exposes `wallet.primaryAddress` (a checksum-valid `sedra:` address). Use it directly:

| Action | Wiring |
|---|---|
| **Earn (worker)** | `POST /v1/worker/register { id: wallet.primaryAddress, standing, stake, miner, capabilities }`. The `id` **is** the payout address. Never a random string. |
| **Ask / Pay** | User signs a real payment tx to the escrow, then `POST /v1/task { payer: wallet.primaryAddress, budget, paymentTxid, ... }`. |
| **Mine** | Set the miner's reward/coinbase address to `wallet.primaryAddress`. |
| **Stake** | Uses the wallet keys directly (already wallet-scoped). |

### Worker registration handling
```
resp = POST /v1/worker/register { id: wallet.primaryAddress, ... }
if resp.status == 400 and resp.error == 'wallet_required':
    // should not happen once gated, but handle defensively:
    showWalletGate(); stopEarn()
elif resp.payable == false:
    // e.g. user somehow on a non-address id — do not let them "earn"
    showWalletGate(); stopEarn()
else:
    token = resp.token   // begin polling /v1/worker/next
```

Poll loop: on `{error:'unknown worker'}` (coordinator restarted), re-register with the same address.

## 6. Coordinator contract (as deployed — do not re-implement, just conform)

- `POST /v1/worker/register`
  - Body `{ id, standing?, stake?, miner?, capabilities?, allowUnpaid? }`.
  - If `id` is **not** a checksum-valid `sedra:` payout address and `allowUnpaid` is not true →
    `400 { error: 'wallet_required', detail: 'Open or import a wallet to earn...' }`.
  - Else → `200 { token, id, payable }`. `payable=true` only for real payout addresses.
  - Sim/testing only: pass `allowUnpaid: true` to register a demo worker (never earns real SDR,
    never appears on the prize board). The production app should **not** set this.
- `POST /v1/task` (Ask/Integrate) → `402 { error: 'connect a wallet first' }` if `payer` is missing/invalid.
- Earnings and the event/prize board only ever credit valid payout addresses (server-enforced).

## 7. Edge cases

- **Wallet switch / multiple addresses.** If the user switches wallet or primary address while earning:
  stop the current worker (drop its token), then re-register with the new address. Earnings follow the address.
- **Locked mid-session.** If the wallet auto-locks, pause Earn and Mine and show Unlock; resume after.
- **Offline / coordinator down.** Show a non-blocking "network unavailable, retrying" state; keep the wallet open.
- **Import of a wrong/typo'd address-only "watch" wallet.** Earn needs signing for Ask/Mine payouts is
  address-only fine for Earn payout target, but Ask requires signing — gate Ask on a spendable (seeded) wallet.
- **Seed backup declined.** On create, the wallet is not usable until backup is confirmed. No skip.

## 8. Security

- Encrypt the seed at rest (OS keychain, or a strong password-derived key). Never write plaintext seed to disk or logs.
- Only the **public address** is ever sent to the coordinator. The seed/keys never leave the device.
- Signing (Ask payment, sends, staking) happens locally; broadcast the signed tx, not the key.

## 9. Acceptance checklist

- [ ] Fresh install lands on Create / Import / Explore, not on a value tab.
- [ ] Earn, Mine, Ask, Stake are unreachable unless walletState == OPEN.
- [ ] Worker registration always sends `wallet.primaryAddress` as `id`; a random/placeholder id is never sent.
- [ ] `400 wallet_required` and `payable:false` both route to the wallet gate and stop earning.
- [ ] `402 connect a wallet first` on Ask routes to the wallet gate.
- [ ] Create flow forces mnemonic backup + confirmation before the wallet is usable.
- [ ] Import validates the mnemonic checksum.
- [ ] Explore mode works fully read-only with clear "Connect a wallet" CTAs.
- [ ] Seed is encrypted at rest and never logged or transmitted.
