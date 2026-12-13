# Census Registry Specification

**Version:** 0.1.0 (draft) · **Date:** 2026-12-13 · **Status:** Private draft, not yet published
**Editor:** Ok Computer Informática
**Portuguese version:** [../pt-BR/SPEC.md](../pt-BR/SPEC.md)

> The project is named Census, and the registry runs at `census.ia.br`. If the domain `personia.com.br` becomes available, the project may be renamed later.

---

## 0. About this document

### 0.1 Decisions and suggestions

This draft mixes decisions already taken by the project owner with proposals from the editor. Every proposal is marked **[Suggestion]**. Anything not marked is a decision. Section 15 lists both.

### 0.2 Conventions

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as described in RFC 2119 and RFC 8174.

JSON examples are illustrative. Where a hash or signature is computed over JSON, the JSON is first canonicalized with the JSON Canonicalization Scheme (JCS, RFC 8785). **[Suggestion]**

---

## 1. Purpose and scope

AI personas already speak for companies and people every day: on WhatsApp, on websites, by phone and on social networks. Today nobody can check, in a public and simple way, whether a persona really belongs to the company it claims, which AI model runs behind it, what it is allowed to do, and whether it is still active.

The Census Registry is a public register of AI personas. Because an AI has no legal personality, **every registration is a persona bound to a responsible owner**, a natural person or a legal entity. The registry answers four questions for anyone:

1. Is this persona real, and who is responsible for it?
2. Are this phone number, website or profile official channels of this persona?
3. Did this message really come from this persona?
4. Is the persona active, suspended or revoked?

Out of scope: the Registry does **not** certify the behaviour, accuracy or safety of the AI. It attests who the owner is, which channels are official, and the status of the registration (see 13.4).

---

## 2. Model: open standard, central validation

The project follows the model of `registro.br` and of ICP-Brasil certificate authorities, not an open wiki:

- **Open standard.** This specification, the data formats and the verification procedures are public. Anyone can build a client, a verifier or a mirror.
- **Central validation.** Only the **Registry Operator** creates registrations, validates owners and changes status. In the first version, the Registry Operator is Ok Computer Informática.
- **Public proof.** Each registration is anchored on a public blockchain, compatible with ERC-8004, so anyone can check that a record existed at a given date and was not altered.
- **No crypto wallet for customers.** The Registry Operator writes to the blockchain on the owner's behalf. Owners who want to may request transfer of the on-chain token to their own wallet (8.6).
- **Personal data stays off-chain** because of the LGPD. Only hashes and non-personal data go on-chain.

**[Suggestion]** A later version may accredit third parties as **Registration Agents**, similar to Registration Authorities (ARs) in ICP-Brasil. They would collect owner documents and run identity checks, while the Registry Operator keeps final authority over records.

---

## 3. Terms

| Term | Meaning |
| --- | --- |
| Persona | A named AI identity that talks to people: name, image, voice, personality and channels. |
| Owner | The natural person (CPF) or legal entity (CNPJ) legally responsible for the persona. |
| Registry Operator | The entity that runs the registry and validates owners. |
| Record | The registry entry of one persona. |
| Registration number | The permanent identifier of a record (section 4). |
| Channel | A place where the persona talks to people: domain, email, phone or WhatsApp number, social profile, app. |
| Engine | The AI model or platform behind the persona (for example Claude, GPT, Gemini, an in-house model). |
| Persona key | A key pair that belongs to the persona and is used to sign messages (section 7). |
| Verifier | Anyone who checks a persona: a consumer, a platform, a bank, an app. |
| Level | The trust level of a record (section 5). |
| Claim | The act by which the legitimate owner takes control of a pre-registered record (section 11). |

---

## 4. Registration number

### 4.1 Format

```
PER-{country}-{year}-{sequence}
PER-BR-2026-000001
```

| Part | Rule |
| --- | --- |
| `PER` | Fixed prefix. |
| `{country}` | ISO 3166-1 alpha-2 code of the owner's jurisdiction at registration. |
| `{year}` | Year the record was created. |
| `{sequence}` | Six or more digits, zero-padded, never reused. |

**[Suggestion]** A two-digit check value (ISO 7064 MOD 97-10, as used by IBAN) MAY be appended to catch typing errors when a person types the number from a printed card: `PER-BR-2026-000001-23`. The check value is computed over the characters after `PER-` with hyphens removed, letters converted to numbers (A=10 … Z=35). Systems MUST accept the number with or without the check value.

### 4.2 Rules

- A registration number is **permanent**. It does not change when the owner, the engine, the name or the channels change.
- A revoked or closed number is **never reassigned**.
- The country and year describe the creation of the record. They do not change if the owner later moves.
- **[Suggestion]** The persona Cláudio of Ok Computer is registered as `PER-BR-2026-000001` as the pilot record.

---

## 5. Trust levels

### 5.1 Levels

| Level | Code | Who | What is checked | Public badge | Price |
| --- | --- | --- | --- | --- | --- |
| Unclaimed | `unclaimed` | Created by the Registry Operator for a persona that already exists in public (section 11) | Only public sources, cited on the record | "Pre-registered, not claimed by the owner" | Free |
| Self-declared | `self_declared` | Any owner | Owner email (and phone **[Suggestion]**) confirmed by code | "Not verified" | Not sold in v1: the state of a record whose annual fee lapsed (10.3) |
| Verified | `verified` | Owner identified by a signed contract (gov.br or ICP-Brasil) | Section 6, plus at least one channel proven (section 6.4) | "Verified" | Annual fee |

In v1 there is a single paid plan: Verified, with an annual fee of R$ 9.99 per persona, paid through Mercado Pago. **[Suggestion]** A plan for companies, with several personas per account, API and team users, may come later. It would not be a higher trust level.

### 5.2 Additional attestations **[Suggestion]**

Attestations are independent marks that can be shown on a record of any level:

| Attestation | Meaning |
| --- | --- |
| `channel:{id}:proven` | Control of a specific channel was proven (6.4). Shown per channel. |
| `trademark_checked` | The Registry Operator checked INPI and found no registered trademark of a third party matching the persona name in the relevant classes. |
| `cnpj_active` | At the last check, the owner CNPJ had *situação cadastral* ATIVA at Receita Federal. Date shown. |

### 5.3 Rules

- A self-declared or unclaimed record MUST always show its badge in the same place and with the same visual weight as the "Verified" badge, so it cannot be mistaken for a verified one.
- A Verified record whose annual renewal lapses falls back to `self_declared` after the grace period (10.3). It does not disappear.

---

## 6. Owner validation

### 6.1 Membership contract

To create or claim a persona, an individual or a company MUST digitally sign the Census **membership contract**. The contract signature is the owner's proof of identity. There is no certificate login: the owner area uses email and password, with optional two-step verification.

1. The applicant fills in the request (name, email, CPF or CNPJ, company and persona) and the Registry creates the contract as a PDF, with its own number (`CT-YYYY-NNNNNN`), the request data and the text version.
2. The applicant downloads the PDF and signs it, without editing the text, in one of these ways:

| Signature | Who can use it | Check |
| --- | --- | --- |
| **gov.br** advanced electronic signature (silver or gold account, at assinador.iti.br) | Individuals with a CPF; a partner or administrator signs for the company | The Registry checks integrity and the CPF; the gov.br chain is checked by the Operator (validar.iti.gov.br) until its root is configured in the system |
| **ICP-Brasil** e-CPF or e-CNPJ certificate (A1 or A3), as PAdES | Individuals or companies | Automatic: chain up to a current ICP-Brasil root |
| Foreign owners | Need an ICP-Brasil certificate in v1. **[Suggestion]** v2 may accept eIDAS qualified certificates. | |

3. The applicant uploads the signed PDF. The Registry keeps the original and the signed file as **validation evidence** (private, see 9.2).

### 6.2 What the Registry checks

1. The PDF has a valid PAdES signature, and the original file created by the Registry is intact inside the signed one (incremental signature) and covered by the signature.
2. The certificate chain ends at a current root: ICP-Brasil (automatic check) or gov.br (checked by the Operator).
3. The certificate was valid at signing time. **[Suggestion]** Also check CRL or OCSP and keep the response.
4. The signer's CPF or CNPJ, read from the certificate (DOC-ICP-04 `otherName`: OIDs `2.16.76.1.3.1` CPF, `2.16.76.1.3.3` CNPJ and `2.16.76.1.3.4` CPF of the person responsible), matches the declared owner. For a company signed with a CPF, that CPF is listed in the CNPJ's QSA as partner or administrator, or the applicant sends a power of attorney.
5. For a CNPJ owner: the registration status at Receita Federal is ACTIVE.

The request has one of these statuses: `aguardando` (contract created), `conferida` (ICP-Brasil checked automatically) or `conferir` (signed, awaiting the Operator's check). The final decision always belongs to the Registry Operator (section 2).

### 6.3 Technical persona statement

**[Suggestion]** After approval, the Registry creates the registration statement as canonical JSON (JCS, RFC 8785), with the number, the public part, the owner identifier, the persona's public keys and the date. It is kept with the signed contract and anchored as described in section 8.

### 6.4 Channel proofs

A Verified record MUST have at least one proven channel. Each channel is proven separately, and the result is shown on the public profile next to that channel.

| Channel | Proof method |
| --- | --- |
| Domain | DNS TXT record `_census.{domain}` with value `census-verify={number};token={token}`, **or** the file `https://{domain}/.well-known/agent-registration.json` containing a `registrations` entry that matches the persona's ERC-8004 identity (8.3). The second method is the same file ERC-8004 uses, so one file serves both. |
| Email | One-time link or code sent to the address. **[Suggestion]** For an address on a proven domain, the domain proof is enough. |
| Phone or WhatsApp | One-time code sent to the number, **or** a message containing a token sent from the number to the Registry's official number. |
| Social profile | A token placed in the profile bio or in a public post, checked by the Registry. |
| App or other | **[Suggestion]** A link from the app's official store page to the persona's public profile. |

Each proof records the method, the date and the next re-check date. **[Suggestion]** The Registry re-checks every proven channel at least every 90 days and on renewal. A channel that fails two re-checks in a row is marked "not proven" on the public profile, and the owner is notified.

---

## 7. Persona keys and signed messages

### 7.1 Keys

- Every record MUST have at least one **persona key**. **[Suggestion]** Algorithm: Ed25519 (EdDSA).
- The public key is published on the record as a JWK (RFC 7517), with a key id `kid` of the form `{number}#k{n}` (for example `PER-BR-2026-000001#k1`).
- The private key belongs to the owner and is held by the owner's systems (the bot, the platform that runs the persona). The Registry MUST NOT hold it. **[Suggestion]** For owners without the technical means, the Registry MAY offer a hosted signing service, clearly marked as such.
- Keys have their own status: `active`, `retired` (no longer used to sign, old signatures still valid), `compromised` (signatures made after `compromisedAt` are invalid).
- Key rotation: the owner adds a new key and retires the old one. Both actions are recorded in the history.

### 7.2 Signed messages **[Suggestion]**

A persona signs a message as a JWS (RFC 7515) in compact form:

- Protected header: `{"alg":"EdDSA","kid":"PER-BR-2026-000001#k1","typ":"census-msg+jwt"}`
- Payload: `{"iss":"PER-BR-2026-000001","iat":<unix time>,"txt":"<message text>","ch":"<channel id, optional>"}`

Because a compact JWS is long, chat messages SHOULD carry a short verification link instead: the persona stores the JWS at the Registry and appends `census.ia.br/m/{code}` to the message. Opening the link shows the message text, the persona, the time and the signature result. The verifier compares the text with what they received.

### 7.3 Verifying a message

A verifier:

1. Reads `kid` and fetches the record.
2. Checks the record status (active, or the message date is before suspension or revocation).
3. Checks the key status at the message date.
4. Verifies the signature.
5. Shows the result: valid, invalid, or valid but persona currently suspended or revoked.

---

## 8. Blockchain anchoring and ERC-8004

### 8.1 What goes on-chain

| On-chain | Off-chain (Registry database) |
| --- | --- |
| Registration number | Owner contact data (email, phone, address) |
| Record creation date | CPF of natural-person owners |
| Persona public keys | Validation evidence (signatures, certificates, documents) |
| Status and level | Billing data |
| Salted hash of the public record snapshot | Full record content, editable and erasable |
| ERC-8004 identity token and URI | Name of a natural-person owner |

Nothing on-chain may contain a natural person's name, CPF, email, phone or address.

### 8.2 Salted record hash **[Suggestion]**

```
recordHash = SHA-256( salt || JCS(public record snapshot) )
```

- `salt` is 32 random bytes, one per record, stored only off-chain.
- If a natural-person owner exercises the right to erasure (LGPD art. 18), the Registry deletes the off-chain data and the salt. The on-chain hash can then no longer be linked to anyone.
- Anyone holding the public snapshot and the salt (shown on the public profile while the record exists) can recompute the hash and compare it with the chain.

### 8.3 ERC-8004 compatibility

Each Verified record is registered as an agent in an ERC-8004 Identity Registry. **[Suggestion]** Unclaimed and self-declared records are anchored only in a daily batch (8.4), to keep costs low.

- The Registry Operator calls `register(agentURI, metadata)` and holds the token in a custody wallet.
- `agentURI` = `https://census.ia.br/p/{number}/agent-registration.json`. This file is off-chain, so it can be corrected or removed under the LGPD.
- Metadata entries written on-chain **[Suggestion]**:

| `metadataKey` | `metadataValue` |
| --- | --- |
| `census.number` | Registration number (UTF-8) |
| `census.recordHash` | 32-byte salted hash |
| `census.status` | Status code (UTF-8) |
| `census.level` | Level code (UTF-8) |

- The agent registration file follows the ERC-8004 format (`type` `https://eips.ethereum.org/EIPS/eip-8004#registration-v1`, `name`, `description`, `image`, `services`, `active`, `registrations`, `supportedTrust`) and adds a `census` extension block with the public record. See `examples/agent-registration.json`.
- `services` lists the persona's proven channels: `web` for the site and the public profile, `email`, and `A2A` or `MCP` endpoints when the persona has them.
- **Validation Registry.** After validating the owner, the Registry Operator posts a `validationResponse` with `response = 100` and `tag = "census-icp-brasil"`. On suspension it posts `response = 0` with tag `census-suspended`. Other ERC-8004 clients can read this without knowing Census.
- The ERC-8004 agent identifier is written in the record as `{namespace}:{chainId}:{identityRegistry}` plus `agentId`, as defined by ERC-8004.

### 8.4 Batch anchoring **[Suggestion]**

Once a day, the Registry builds a Merkle tree of the `recordHash` of every record changed that day and writes the root on-chain. Each record keeps its Merkle proof. This covers every level, including unclaimed and self-declared.

### 8.5 Network **[Suggestion]**

Base (an Ethereum layer 2 with low fees). In the 2026 academic study on ERC-8004 (arXiv 2606.26028), Base had the highest share of valid registration files. The Registry MUST be able to move to another network: the registration number, not the token, is the permanent identifier.

### 8.6 Transfer to the owner's wallet

An owner of a Verified record MAY ask for the token to be transferred to a wallet they control. After the transfer, the owner pays the network fees for their own updates, and the Registry keeps writing its validation through the Validation Registry. Under ERC-8004, the `agentWallet` is cleared on transfer and must be set again by the new holder.

---

## 9. Data model

### 9.1 Visibility classes

Every field has one visibility class:

| Class | Who sees it |
| --- | --- |
| `public` | Anyone, on the public profile, in lookups and in the API. |
| `owner` | Only the owner (and their authorized team users) in the owner area. |
| `registry` | Only the Registry Operator. Never shown publicly. |

### 9.2 Fields

The public profile is designed like a civil registry entry for a person: photo, name, date of "birth" (activation), the responsible party, and a record of every change.

**Identity**

| Field | Type | Visibility | Notes |
| --- | --- | --- | --- |
| `number` | string | public | Section 4. |
| `name` | string | public | Display name, for example "Lu". |
| `aliases` | string[] | public | Former or alternative names. |
| `photo` | image URL | public | Main picture of the persona (avatar, illustration, rendered face). The owner declares they hold the rights to the image and that it does not depict a real person without authorization. |
| `gallery` | image URL[] | public | **[Suggestion]** Other official images, up to 5. |
| `voiceSample` | audio URL | public | **[Suggestion]** Optional official voice sample, so people can recognize the real voice. |
| `description` | string | public | Short presentation, up to 500 characters. |
| `purpose` | string | public | What the persona is for (customer service, sales, internal assistant…). |
| `languages` | string[] | public | BCP 47 codes. |
| `kind` | enum | public | `ai_assistant` (answers by itself with AI), `human_operated` (a character operated by people), `hybrid`. |
| `activeSince` | date | public | When the persona started talking to the public, as declared by the owner. |
| `registeredAt` | date | public | Record creation. |
| `validUntil` | date | public | End of the current annual period (Verified). |

**Owner**

| Field | Type | Visibility | Notes |
| --- | --- | --- | --- |
| `owner.type` | `pj` or `pf` | public | |
| `owner.legalName` | string | public (pj) | Company legal name as in Receita Federal. |
| `owner.tradeName` | string | public (pj) | Trade name. |
| `owner.cnpj` | string | public (pj) | CNPJ is public data in Brazil. |
| `owner.displayName` | string | public only if the owner chooses (pf) | A natural person may choose to show their name or to appear as "Natural person, verified". |
| `owner.cpf` | string | registry | Never shown, not even masked, on the public profile. |
| `owner.contactEmail` | string | owner | |
| `owner.contactPhone` | string | owner | |
| `owner.address` | object | owner | |
| `owner.users` | list | owner | Team members with access to the owner area (**[Suggestion]** future plan for companies). |

**Engine**

| Field | Type | Visibility | Notes |
| --- | --- | --- | --- |
| `engine.provider` | string | public | For example Anthropic, OpenAI, Google, in-house. |
| `engine.model` | string | public | Model name as declared by the owner. |
| `engine.since` | date | public | |
| `engine.history` | list | public | Earlier engines with dates. |
| `engine.platform` | string | public | **[Suggestion]** Optional: the bot platform or integrator that runs the persona. |

The engine is declared by the owner. The Registry does not check it technically; the profile shows "declared by the owner".

**Channels**

| Field | Type | Visibility | Notes |
| --- | --- | --- | --- |
| `channels[].type` | enum | public | `domain`, `web`, `email`, `phone`, `whatsapp`, `instagram`, `tiktok`, `x`, `linkedin`, `youtube`, `app`, `a2a`, `mcp`, `other`. |
| `channels[].value` | string | public | The address, number or handle. |
| `channels[].proof` | object | public | Method, date, next re-check, result. |
| `channels[].evidence` | object | registry | Tokens and raw check results. |

**Limits**

What the persona can and cannot do on behalf of the owner. People use this to spot a fake: "the real Lu never asks for a Pix key".

| Field | Type | Visibility |
| --- | --- | --- |
| `limits.never[]` | code list | public |
| `limits.may[]` | code list | public |
| `limits.notes` | string | public |

**[Suggestion]** Standard codes, so apps can compare automatically:

| Code | Meaning |
| --- | --- |
| `REQUEST_PAYMENT` | Asks the user to pay or transfer money (including Pix). |
| `REQUEST_CARD_DATA` | Asks for card number or security code. |
| `REQUEST_PASSWORD` | Asks for a password or access code. |
| `REQUEST_DOCUMENTS` | Asks for identity documents. |
| `SIGN_CONTRACTS` | Enters into contracts on behalf of the owner. |
| `GIVE_MEDICAL_ADVICE` | Gives medical advice. |
| `GIVE_LEGAL_ADVICE` | Gives legal advice. |
| `GIVE_FINANCIAL_ADVICE` | Gives investment advice. |
| `PROCESS_PAYMENT` | Completes a payment the user started, inside an official channel. |
| `SCHEDULE` | Books appointments. |

**Keys, status and history**

| Field | Type | Visibility |
| --- | --- | --- |
| `keys[]` | JWK + status | public (public key only) |
| `status` | enum (section 10) | public |
| `statusReason` | string | public (short, without personal data) |
| `discontinuedAt` | date | public (`discontinued` only): when the persona was discontinued |
| `memorial` | object `{pt, en}` | public (`discontinued` only): short summary of what happened, based on the sources |
| `summary` | object `{pt, en}` | public (pre-registered): short description of the persona, based on the sources |
| `photoCredit` | object `{title, url}` | public: where the image comes from, shown under the photo |
| `level` | enum (section 5) | public |
| `attestations[]` | list (5.2) | public |
| `history[]` | events with date and type | public |
| `abuseContact` | URL or email | public |
| `chain` | ERC-8004 identifier, `agentId`, last anchor transaction, Merkle proof | public |
| `sources[]` | URLs | public (unclaimed records only) |
| `billing` | plan, invoices, payment method | owner |
| `validationEvidence` | signed statements, certificates, Receita checks | registry (the owner can download their own) |
| `salt` | 32 bytes | public while the record exists, deleted on erasure |
| `internalNotes` | text | registry |

A full example is in `examples/persona-record.json`, and the private part in `examples/owner-area.json`.

---

## 10. Lifecycle

### 10.1 States

| State | Meaning | Public profile |
| --- | --- | --- |
| `unclaimed` | Pre-registered by the Registry from public sources (section 11). | Visible, with a clear notice. |
| `pending` | Created by an owner, checks not finished. | Not visible. |
| `active` | Valid registration (any level except unclaimed). | Visible. |
| `grace` | Annual period ended, renewal not paid. | Visible, with a warning. |
| `suspended` | Temporarily invalid. | Visible, in red, with the reason. |
| `revoked` | Permanently invalid by decision of the Registry. | Visible, in red, with the reason. The number is never reused. |
| `closed` | Ended at the owner's request. | Visible as closed, with history. |
| `discontinued` | **In memoriam**: the persona was discontinued by the company that created it. The Registry may create it from public sources (section 11), even for personas that ended before Census existed. | Visible as a memorial: "In memoriam" badge, active period, what happened and the sources. The photo is shown in grayscale. The number is never reused. |

```mermaid
stateDiagram-v2
    [*] --> unclaimed: Registry pre-registers
    [*] --> pending: Owner creates
    unclaimed --> active: Owner claims (section 11)
    unclaimed --> closed: Owner asks removal
    pending --> active: Checks pass
    active --> grace: Annual period ends
    grace --> active: Renewal paid and checks pass
    grace --> active: Falls back to self_declared
    active --> suspended: Section 10.4
    suspended --> active: Cause resolved
    suspended --> revoked: Cause not resolved
    active --> closed: Owner closes
    [*] --> discontinued: Registry creates the memorial (section 11)
    active --> discontinued: Owner or Registry reports the end
    unclaimed --> discontinued: Sources show the end
    discontinued --> [*]
    revoked --> [*]
    closed --> [*]
```

### 10.2 Renewal

Verified records are renewed every year. On renewal the Registry MUST:

1. Ask the owner to sign a new registration statement with a valid ICP-Brasil certificate (certificates expire, often every one to three years).
2. Check the owner CNPJ status again.
3. Re-check every proven channel.

This annual check is what would catch a case like Oi, whose CNPJ appears at Receita Federal as "OI S.A. - FALIDA" while its persona Joice may still be in use.

### 10.3 Grace period **[Suggestion]**

30 days after `validUntil`. During grace the badge reads "Verified, renewal pending". After grace, the record falls back to `self_declared` and keeps its number and history.

### 10.4 Suspension and revocation

| Cause | Action |
| --- | --- |
| Owner reports a compromised persona key | Key marked `compromised`; record stays active with a new key. |
| Owner requests a pause | `suspended` until the owner asks to resume. |
| Owner CNPJ becomes BAIXADA, INAPTA, or its name shows FALIDA | `suspended`; owner and, where known, the judicial administrator are notified. **[Suggestion]** `revoked` after 90 days if not resolved by a transfer (10.5). |
| Fraud in the validation evidence | `revoked`. |
| Court order | As ordered. |
| Proven impersonation (the persona copies another persona or brand) | `suspended`, then the dispute process (10.6). |

Every change of state is a public history event with date and a short reason without personal data.

### 10.5 Transfer of owner

The registration number stays the same. The history shows the transfer.

1. **Agreed transfer:** the current owner and the new owner both sign the transfer statement with ICP-Brasil certificates. The new owner goes through section 6.
2. **Corporate succession** (merger, acquisition, sale of the business): the successor signs with its e-CNPJ and provides the corporate document showing the succession. The Registry decides.
3. **Insolvency or closure:** the judicial administrator or the court-appointed party may request the transfer, with the court document.

### 10.6 Name disputes **[Suggestion]**

A process inspired by registro.br's procedure for domain conflicts: a third party with a registered trademark or prior public use may file a dispute; the record shows "under dispute"; both parties present evidence; the Registry decides, or follows a court or arbitration decision.

---

## 11. Pre-registration of existing personas

### 11.1 Purpose

Many brand personas already exist (Lu, Bia, Aura and others). The Registry pre-registers them with public information, so that:

- people can already search for them and see who is behind them according to public sources;
- the owner company can take control of the record with its digital certificate, without starting from zero.

### 11.2 Unclaimed records

- State `unclaimed`, level `unclaimed`.
- Created only by the Registry Operator.
- Contain only information published by the owner or by the press, each item with its source in `sources[]`. **[Suggestion]**
- **[Suggestion]** No brand logo and no official photo of the persona until the owner claims the record. The profile shows a neutral placeholder image.
- **[Suggestion]** A clear notice at the top of the profile: "This record was created by Census from public sources. [Company] has not claimed or endorsed it."
- No persona keys, no proven channels, no on-chain ERC-8004 token. Only the daily batch hash (8.4).
- The owner identified from public sources is shown as "Probable owner (public sources)". When public sources do not link the persona to a CNPJ, the field reads "Owner not identified".
- **[Suggestion]** A visible "I am the owner" button and a "Request removal" button on every unclaimed record.

### 11.3 Claim

1. The company starts the claim from the record page or from the owner area.
2. It signs the registration statement with the e-CNPJ of the CNPJ shown as probable owner (section 6).
3. If the CNPJ on the certificate differs from the probable owner (for example another company of the same group operates the persona), the company **[Suggestion]** proves control of at least one official channel of the persona (6.4) and the Registry decides.
4. When no owner was identified, the claim requires the e-CNPJ signature plus proof of at least one official channel.
5. On success the record moves to `active` at level `verified` (after payment) or `self_declared`, keeps its registration number, and the history shows "Claimed by the owner on [date]". The owner can then upload the official photo and logo, add channels and keys, and correct any data.

### 11.4 Removal **[Suggestion]**

The probable owner may ask for an unclaimed record to be removed, by signing the request with its e-CNPJ or by writing from an official channel. The record moves to `closed` with the reason "Removed at the request of the probable owner". The number is not reused.

### 11.5 Initial list

The first pre-registration list is the 22 personas mapped in the concept document (12 Brazilian, 10 foreign): `examples/preregistration-seed.json`. Foreign personas are pre-registered but cannot be claimed in v1 (6.1).

---

## 12. Public lookup

### 12.1 Search

The lookup page works like registro.br's: one search box, with the search type detected automatically or chosen by tabs.

| Search by | Example |
| --- | --- |
| Registration number | `PER-BR-2026-000001` |
| Persona name | `Lu` |
| Phone or WhatsApp number | `+55 11 99999-0000` |
| Domain or website | `magazineluiza.com.br` |
| Social handle | `@magalu` |
| Owner CNPJ | `47.960.950/0001-21` |

A search for a channel that belongs to no record MUST say so clearly: "No registered persona uses this number. Be careful if someone says this is an official channel."

### 12.2 Public profile

`https://census.ia.br/p/{number}` shows the public fields of section 9. The screens are in [SCREENS.md](SCREENS.md).

### 12.3 QR code

Each record has a QR code that encodes the public profile URL. The owner places it on the website, on the WhatsApp profile and on printed material.

The QR code does not prove anything by itself: a fraudster can copy it. People MUST be told to check that the page opened is on `census.ia.br` and that the channel they are using appears on the profile as proven.

### 12.4 Persona ID card

A registered persona (level *verified* or *unverified*) that is active gets a **persona ID card**: an identity document for the AI, as a card-size PDF (85.6 × 54 mm) with front and back. Pre-registered records have no card.

| Side | Content |
| --- | --- |
| Front | Photo, name, registration number, owner (with CNPJ when there is one), type, trust level, status, issue date, expiry date and card code. |
| Back | Verification QR code, how to verify, card code and a notice that the card identifies an AI, not a person. |

Labels are in Portuguese and English on the same card. The design is Census's own and MUST NOT imitate official documents (CNH, RG, gov.br).

**Issuing.** The owner downloads the card in the owner area, and Census can issue it in the admin panel. Each issue creates a new code in the format `CI-XXXX-XXXX` and replaces the previous card of the same persona. The card expires with the record; with no expiry date on the record, it is valid for one year from issue.

**Signature.** The PDF is digitally signed by Census (PAdES, `ETSI.CAdES.detached`, RSA 3072 with SHA-256) with Census's own certificate, which is not ICP-Brasil. The public certificate is at `https://census.ia.br/.well-known/census-carteira.pem`. Any change to the file breaks the signature. PDF readers show the signer's identity as unknown, because the certificate does not come from an authority they recognize.

**Verification.** The QR code opens `https://census.ia.br/p/<number>?carteira=<code>`. The page shows the profile and, above it, the card's current status:

| Status | Meaning |
| --- | --- |
| `valida` | It is the persona's current card, not expired, and the persona is active. |
| `substituida` | A newer card was issued for the same persona. |
| `vencida` | The card has expired. |
| `revogada` | Census cancelled the card. |
| `persona_inativa` | The card was issued, but the persona is suspended, revoked or retired. |
| `inexistente` | There is no card with that code. |

If the code belongs to another persona, the page warns that the card may be fake. The same check is in the API: `GET /api/publico/carteira/<code>`. As with the profile QR code (12.3), people MUST check that the page opened is on `census.ia.br`.

### 12.5 Text lookup (WHOIS-style) **[Suggestion]**

`https://census.ia.br/whois/{query}` returns plain text, for people used to `whois`:

```
% Census Registry
% Terms of use: https://census.ia.br/terms

number:       PER-BR-2026-000001
name:         Cláudio
kind:         ai_assistant
status:       active
level:        verified
owner:        OK COMPUTER INFORMATICA LTDA
owner-cnpj:   00.000.000/0001-00
engine:       Anthropic / Claude (declared by owner)
channel:      domain okcomputer.com.br (proven, dns, 2026-12-13)
channel:      whatsapp +55 51 0000-0000 (proven, code, 2026-12-13)
key:          PER-BR-2026-000001#k1 Ed25519 active
registered:   2026-12-13
valid-until:  2027-12-13
chain:        eip155:8453:0x… agentId 1
```

(Values above are placeholders.)

### 12.6 API

**[Suggestion]** REST API with JSON responses. Public reads are free with rate limits. Higher limits and write operations would be part of the future plan for companies.

| Method and path | What it does |
| --- | --- |
| `GET /api/v1/personas/{number}` | Public record. |
| `GET /api/v1/lookup?channel={type}:{value}` | Records that list this channel, with proof status. |
| `GET /api/v1/search?q={text}` | Search by name, number or owner. |
| `POST /api/v1/verify` | Body: a JWS. Returns the verification result (7.3). |
| `GET /p/{number}/agent-registration.json` | ERC-8004 registration file. |
| `GET /api/v1/personas/{number}/history` | History events. |

---

## 13. Privacy and LGPD

### 13.1 Principles

- **Minimization:** only data needed to identify the owner and verify the persona is collected.
- **Separation:** personal data off-chain, only salted hashes on-chain (section 8).
- **Owner choice:** a natural-person owner chooses whether to show their name.
- **Erasure:** a natural-person owner may close the record and have their personal data deleted, subject to legal retention duties. The salt is deleted, so the on-chain hash points to no one. The registration number and a minimal "closed" history remain, without personal data. **[Suggestion]**

### 13.2 Roles and legal bases **[Suggestion, to be validated by an LGPD lawyer]**

| Processing | Legal basis (LGPD art. 7) |
| --- | --- |
| Owner identification and validation | Performance of contract (V) |
| Keeping validation evidence | Regular exercise of rights and compliance with legal obligations (II, VI) |
| Publishing data of legal entities | Not personal data, or legitimate interest (IX) |
| Publishing a natural person's name | Consent (I), revocable |
| Pre-registration of brand personas | Legitimate interest (IX); only data of legal entities and public sources |

The Registry Operator is the controller of the data it holds. It MUST appoint a data protection officer (*encarregado*) and publish a privacy notice.

### 13.3 Images and voice

The owner declares that they hold the rights to the persona photo, images and voice sample, and that these do not reproduce a real person's image or voice without that person's authorization. **[Suggestion]** The Registry removes, on a well-founded request, any image or voice that reproduces a real person without authorization.

### 13.4 Liability

The Registry attests the identity of the owner, the official channels and the status of the record at the dates shown. It does not attest the content, accuracy, safety or legality of what the persona says or does. The terms of use MUST say this clearly. **[Suggestion]**

---

## 14. Security considerations

- **Look-alike names:** the profile always shows owner, level and proven channels next to the name; search results show the level badge before the name.
- **Fake QR codes and fake profile pages:** users are taught to check the `census.ia.br` domain. **[Suggestion]** Consider a short public campaign: "Check at census.ia.br".
- **Persona key compromise:** owners report it in the owner area; the key is marked compromised with a date; messages signed after that date fail.
- **Registry compromise:** the on-chain anchors let anyone detect changed records. The Registry's own signing keys are kept in a hardware security module. **[Suggestion]**
- **Abuse of the lookup:** rate limits; no lookup returns private data; natural-person owners can stay anonymous on the profile.
- **Revoked owner certificates:** the Registry checks CRL or OCSP at signing and stores the response as evidence, so a later dispute can show the certificate was valid when used.

---

## 15. Decisions and suggestions

### 15.1 Decided by the project owner

- Name: Census, with the registry at `census.ia.br`. If `personia.com.br` becomes available, the project may be renamed.
- Every persona has a responsible owner (natural person or legal entity).
- Open standard on GitHub, validation centralized by the Registry Operator (registro.br / certificate authority model).
- Levels: Verified with owner identified by a signed contract (gov.br or ICP-Brasil) and an annual fee of R$ 9.99 (the free level was dropped from v1); a plan for companies with API comes later.
- ERC-8004 compatible.
- Personal data off the blockchain because of the LGPD; only hashes on-chain.
- Customers do not need a crypto wallet.
- Pre-registration of existing personas, ready for the owner company to take control by signing the membership contract.
- Specification in English with a Portuguese version; repository private until launch.
- Website in the style of registro.br, closer to a register of people: public profile with photo and public data, owner area with private data.

### 15.2 Suggestions in this draft

- Registration number check value; Cláudio as record 000001.
- Additional attestations (trademark checked, CNPJ active).
- CAdES-BES detached signature with JCS canonicalization; local signer application.
- Accepting e-CPF of a QSA partner for a CNPJ owner.
- 90-day channel re-check; 30-day grace; 90 days to revocation after insolvency.
- Ed25519 persona keys; JWS message format; short verification links.
- Salted hash construction; ERC-8004 token only for Verified records; daily Merkle batch; Base network; metadata keys; Validation Registry tags.
- Standard limit codes.
- Name dispute process.
- Pre-registration safeguards: public sources only, no logo or official photo, non-endorsement notice, removal request.
- WHOIS-style text lookup and REST API paths.
- Legal bases table (to be validated by a lawyer).
- Registration Agents in a later version.

### 15.3 Open questions

- Prices of each level.
- Network and custody setup for the Registry wallet.
- Whether natural-person owners need e-CPF from day one, or can start at self-declared.
- Trademark search at INPI for the name "Census".
