# How Momo Protects Your Privacy

### We Can't Read Your Data. By Design.

> **Your information is encrypted with keys only you possess. Even with full database access, we cannot decrypt your content.**

---

## Why Most AI Apps Fall Short

Every AI product handling personal data makes compromises:

| Common Approach | Why It Fails |
|-----------------|--------------|
| "We won't look at your data" | Based on trust. Policies change. People leave. |
| Encrypted database | Server decrypts to process — admins can see it. |
| Company-managed keys | If they control the keys, they control access. |
| Privacy policy promises | Legal text isn't a technical barrier. |

**The real problem**: Your data lives on their servers, encrypted with keys they control.

---

## Our Approach: Client-Side Encryption

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│    YOUR DEVICE                              OUR SERVERS                      │
│    ───────────                              ───────────                      │
│                                                                              │
│    ┌─────────────────┐                   ┌─────────────────┐                 │
│    │  Recovery       │                   │                 │                 │
│    │  Phrase         │                   │   Encrypted     │                 │
│    │  (24 words)     │                   │   Ciphertext    │                 │
│    │       │         │                   │   ████████████  │                 │
│    │       ▼         │                   │   ████████████  │                 │
│    │  Encryption     │──── ciphertext ──▶│   ████████████  │                 │
│    │  Key            │                   │                 │                 │
│    │  (AES-256)      │                   │   No keys here  │                 │
│    │                 │                   │                 │                 │
│    └─────────────────┘                   └─────────────────┘                 │
│                                                                              │
│    The key stays with you.               We store only ciphertext.           │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Core Privacy Mechanisms

### 1. Zero-Knowledge Vault

Your encryption key is derived from a **24-word recovery phrase** that only you control.

| Component | Location | Access |
|-----------|----------|--------|
| Recovery Phrase | Written down by you | You only |
| Encryption Key | Your browser's memory | You only |
| Stored Data | Our database | Ciphertext — useless without your key |

**Key principle**: Your recovery phrase never touches our servers. Your encryption key exists only in your browser. We have no mechanism to decrypt your data.

```
Recovery Phrase (24 words)
         │
         ▼
    BIP-39 Seed
         │
         ▼
    PBKDF2 (100,000 iterations)
         │
         ▼
    AES-256-GCM Key ──▶ Encrypts all content
```

### 2. Zero Data Retention (ZDR)

All LLM API calls operate under a strict Zero Data Retention contract with third-party providers.

When AI processes your information, the data is decrypted and held only momentarily in short-term memory for the duration required to complete the request. Once processing is complete, the data is immediately discarded. No customer data is stored, retained, or used for model training.

| AI Provider | Retention Policy | 
|-------------|------------------|
| Anthropic (Claude) | Zero Data Retention | 

---

## Security Guarantees

| Property | Implementation |
|----------|----------------|
| **Admins cannot access your content** | Encryption keys exist only on your device |
| **Database breaches are ineffective** | Attackers obtain ciphertext without keys |
| **No backdoor is possible** | We cannot build access to keys we don't have |
| **Cross-device support** | Enter your recovery phrase on any device |
| **Independently auditable** | Inspect network traffic yourself |

---

## Data Flow: Gmail Example

### Connecting Your Email

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   Gmail     │      │   Your      │      │   Momo      │      │   Database  │
│   API       │      │   Browser   │      │   Server    │      │             │
└──────┬──────┘      └──────┬──────┘      └──────┬──────┘      └──────┬──────┘
       │                    │                    │                    │
       │  1. Plaintext      │                    │                    │
       │     emails         │                    │                    │
       │───────────────────▶│                    │                    │
       │                    │                    │                    │
       │                    │  2. Encrypt with   │                    │
       │                    │     YOUR key       │                    │
       │                    │  ┌──────────────┐  │                    │
       │                    │  │ AES-256-GCM  │  │                    │
       │                    │  └──────────────┘  │                    │
       │                    │                    │                    │
       │                    │  3. Send           │                    │
       │                    │     ciphertext     │                    │
       │                    │───────────────────▶│                    │
       │                    │                    │                    │
       │                    │                    │  4. Store          │
       │                    │                    │     ciphertext     │
       │                    │                    │───────────────────▶│
```

**Your emails are encrypted before leaving your browser.** We never see plaintext.

### Querying Your Data

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   Your      │      │   Momo      │      │   Anthropic │      │   You       │
│   Browser   │      │   Server    │      │   (Claude)  │      │             │
└──────┬──────┘      └──────┬──────┘      └──────┬──────┘      └──────┬──────┘
       │                    │                    │                    │
       │  1. Request        │                    │                    │
       │     ciphertext     │                    │                    │
       │───────────────────▶│                    │                    │
       │                    │                    │                    │
       │  2. Return         │                    │                    │
       │     ciphertext     │                    │                    │
       │◀───────────────────│                    │                    │
       │                    │                    │                    │
       │  3. Decrypt with   │                    │                    │
       │     YOUR key       │                    │                    │
       │  ┌──────────────┐  │                    │                    │
       │  │ Plaintext    │  │                    │                    │
       │  └──────────────┘  │                    │                    │
       │                    │                    │                    │
       │  4. Send to Claude │                    │                    │
       │     (ZDR enabled)  │                    │                    │
       │─────────────────────────────────────────▶                    │
       │                    │                    │                    │
       │  5. Response       │                    │  6. Display        │
       │◀─────────────────────────────────────────                    │
       │────────────────────────────────────────────────────────────▶│
```

**Our server relays ciphertext it cannot decrypt.** Decryption occurs only in your browser.

---

## Trust Boundaries

### Required Trust

| Component | Rationale |
|-----------|-----------|
| Your Browser | Standard browser security model |
| Cryptographic Primitives | AES-256-GCM, PBKDF2, SHA-256 — industry standards |
| Anthropic ZDR | Legal contract + technical controls |
| Your Device | Your responsibility to keep secure |

### Trust Not Required

| Component | Rationale |
|-----------|-----------|
| Momo's Servers | Store only ciphertext; possess no keys |
| Momo's Team | Cannot decrypt without your recovery phrase |
| Our Database | Breach yields only encrypted ciphertext |

---

## Threat Analysis

### Protected Scenarios

| Threat | Protection |
|--------|------------|
| Database breach | Ciphertext without keys is cryptographically useless |
| Malicious insider | No keys exist on server to exploit |
| Server compromise | Attacker obtains ciphertext only |
| Legal compulsion | We can only provide encrypted ciphertext |
| Network interception | TLS + application-layer encryption |

### Unprotected Scenarios

| Threat | Reality |
|--------|---------|
| Compromised device | Malware with browser access can see decrypted content |
| Lost recovery phrase | Data becomes permanently inaccessible — by design |
| LLM provider contract breach | Legal liability exists; technically possible |

---

## The Trade-Off

**Strong privacy requires responsibility**: If you lose your recovery phrase with no backup, your data is permanently inaccessible.

This is intentional. Any recovery mechanism would require us to have key access — defeating the security model.

We provide:
- 24-word recovery phrase (store securely)
- "Remember on this device" option (localStorage)
- Clear warnings about backup importance

**Privacy enforced by cryptography, not policy.**

---

## Technical Specifications

| Component | Implementation |
|-----------|----------------|
| Key Derivation | PBKDF2 with 100,000 iterations |
| Encryption | AES-256-GCM |
| Key Entropy | 256 bits (24-word BIP-39 phrase) |
| IV Generation | Cryptographically random, 96 bits |
| Crypto API | Web Crypto API (browser-native) |

---

## Encrypted Fields

With Zero-Knowledge Vault enabled:

| Category | Encrypted Content |
|----------|-------------------|
| **Content** | Titles, Full Context |
| **People** | Names, Emails, Roles |
| **Entities** | Companies, Projects, Products |
| **Source Data** | Email threads, Commit messages, Notion content |

**Metadata remains plaintext** for filtering: dates, source types, decision categories.

---

## Self-Verification

### Inspect Network Traffic

Open DevTools → Network → observe API requests:
- All sensitive content appears as base64-encoded ciphertext
- No plaintext leaves your browser

### Check Local Storage

```javascript
localStorage.getItem('momo-vault-seed')
// Returns base64-encoded seed bytes (not the phrase itself)
```

---

## FAQ

**Can Momo admins read my data?**

No. We store only ciphertext. Without your recovery phrase, your data is indistinguishable from random noise.

**What if I lose my recovery phrase?**

Your data becomes permanently inaccessible. This is by design — it's the guarantee that nobody else can access it either.

**Does Anthropic store my data?**

No. We use their Zero Data Retention tier. Your queries are processed and immediately discarded — not stored, not used for training.

**Can you be compelled to hand over my data?**

We can only provide ciphertext. Without your key, it's cryptographically meaningless. We cannot decrypt it even under legal order.

**What if your database is breached?**

Attackers obtain ciphertext and no keys. Your actual content remains protected by AES-256-GCM encryption.

**How is this different from E2E encrypted messaging?**

Same principle — your keys, your data. The difference: AI features still work because plaintext exists only momentarily in your browser during LLM processing.

---

## Comparison

| Traditional AI Services | Momo |
|------------------------|------|
| "We promise privacy" | Cryptographically enforced privacy |
| Server holds keys | You hold keys |
| Admins can access | Admins see only ciphertext |
| Breach exposes data | Breach exposes nothing usable |
| Policy-based protection | Encryption-based protection |

---

*Your data. Your keys. Your control.*
