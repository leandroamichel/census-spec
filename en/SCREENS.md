# Census: main screens (wireframes)

**Version:** 0.1.0 (draft) · **Date:** 2026-12-13
**Portuguese version:** [../pt-BR/TELAS.md](../pt-BR/TELAS.md)

The site follows the style of registro.br: a clean public lookup at the centre, with an owner area behind a login. It is closer to a register of people than to a domain register: each persona has a profile page that reads like a civil registry entry, with photo, name, date of "birth", responsible party and the full history of changes.

These are layout sketches, not final design. The interface is in Portuguese; labels below are in English for this version of the document. Section numbers refer to [SPEC.md](SPEC.md).

---

## 1. Home and lookup

```
┌──────────────────────────────────────────────────────────────────────────┐
│  [Census logo]                       Lookup   Register   Owner login     │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│            Check if an AI persona is real and who is behind it           │
│                                                                          │
│   ( Name )( Number )( Phone/WhatsApp )( Website )( @handle )( CNPJ )     │
│   ┌────────────────────────────────────────────────────┐ ┌───────────┐   │
│   │ e.g. Lu, PER-BR-2026-000001, +55 11 99999-0000      │ │  Search   │  │
│   └────────────────────────────────────────────────────┘ └───────────┘   │
│                                                                          │
│     [Verify a message]          [Scan a QR code]                         │
│                                                                          │
├──────────────────────────────────────────────────────────────────────────┤
│  How it works: 1 Owner identified by a signed contract                  │
│                2 Official channels proven                                │
│                3 Public proof on blockchain                              │
│  Registered personas: 1,234 · Verified: 321                              │
└──────────────────────────────────────────────────────────────────────────┘
```

- The search type is detected from what is typed; the chips only force a type.
- The page loads fast and works without login.

### 1.1 Totals and lists

Right below the search, four cards with the totals: **Registered personas** and **Verified** highlighted (larger, the verified one in green), and **Pre-registered** and **In memoriam** smaller. Each card opens the matching list (`/en/list?nivel=todas|verificadas|pre|memoriam`, in Portuguese `/lista`), which shows the records in number order, with tabs to switch lists and the total of each.

## 2. Search results

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Results for "Aura"                                            3 found   │
├──────────────────────────────────────────────────────────────────────────┤
│  ┌──────┐  [VERIFIED]  Aura                       PER-BR-2026-000014     │
│  │photo │  TELEFONICA BRASIL S.A. · AI assistant · since Feb 2018        │
│  └──────┘  Channels: vivo.com.br ✓  WhatsApp ✓                           │
├──────────────────────────────────────────────────────────────────────────┤
│  ┌──────┐  [PRE-REGISTERED, NOT CLAIMED]  Aura     PER-ES-2026-000031    │
│  │ ---- │  Probable owner: Telefónica S.A. (public sources)              │
│  └──────┘                                                                │
├──────────────────────────────────────────────────────────────────────────┤
│  ┌──────┐  [NOT VERIFIED]  Aura Consultoria IA     PER-BR-2026-000877    │
│  │photo │  Natural person · AI assistant                                 │
│  └──────┘                                                                │
└──────────────────────────────────────────────────────────────────────────┘
```

- The level badge comes **before** the name, so a look-alike is easy to spot (SPEC 14).
- Unclaimed records show a neutral placeholder instead of a photo (SPEC 11.2).

## 3. Lookup of a channel with no record

```
┌──────────────────────────────────────────────────────────────────────────┐
│  ⚠  No registered persona uses +55 11 98888-7777                         │
│                                                                          │
│  If someone told you this is an official channel of a company,           │
│  be careful. Do not send money, passwords or documents.                  │
│                                                                          │
│  [Search the company's personas]     [Report this number]                │
└──────────────────────────────────────────────────────────────────────────┘
```

## 4. Public profile of a persona

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Census › Lookup › PER-BR-2026-000001                 [Share] [QR]       │
├────────────────────┬─────────────────────────────────────────────────────┤
│  ┌──────────────┐  │  Cláudio                         [VERIFIED ✓]       │
│  │              │  │  PER-BR-2026-000001                                 │
│  │    PHOTO     │  │  AI assistant · Portuguese                          │
│  │              │  │                                                     │
│  └──────────────┘  │  Status        Active                               │
│  [▶ Hear voice]    │  Active since  Jan 2026                             │
│                    │  Registered    13 Dec 2026                          │
│  ┌────────┐        │  Valid until   13 Dec 2027                          │
│  │ QR     │        │                                                     │
│  └────────┘        │  "AI assistant of Ok Computer Informática. Helps    │
│                    │   customers with digital certificates…"             │
├────────────────────┴─────────────────────────────────────────────────────┤
│  RESPONSIBLE OWNER                                                       │
│  OK COMPUTER INFORMATICA LTDA · CNPJ 00.000.000/0001-00                  │
│  Validated with e-CNPJ ICP-Brasil on 13 Dec 2026 · CNPJ active ✓         │
├──────────────────────────────────────────────────────────────────────────┤
│  OFFICIAL CHANNELS                                                       │
│  ✓ okcomputer.com.br          proven by DNS, 13 Dec 2026                 │
│  ✓ WhatsApp +55 51 0000-0000  proven by code, 13 Dec 2026                │
├──────────────────────────────────────────────────────────────────────────┤
│  WHAT THIS PERSONA NEVER DOES                                            │
│  ✗ Ask for passwords   ✗ Ask for card data   ✗ Sign contracts            │
├──────────────────────────────────────────────────────────────────────────┤
│  ENGINE (declared by the owner)                                          │
│  Anthropic · Claude · since Jan 2026                                     │
├──────────────────────────────────────────────────────────────────────────┤
│  HISTORY                                                                 │
│  13 Dec 2026  Registered                                                 │
│  13 Dec 2026  Owner validated (e-CNPJ)                                   │
│  13 Dec 2026  Channels proven: domain, WhatsApp                          │
├──────────────────────────────────────────────────────────────────────────┤
│  PUBLIC PROOF                                                            │
│  Key PER-BR-2026-000001#k1 · Ed25519 · fingerprint 3F:A1:…               │
│  Blockchain: Base · agentId 1 · last anchor 13 Dec 2026  [View proof]    │
├──────────────────────────────────────────────────────────────────────────┤
│  [Verify a message from Cláudio]      [Report misuse]                    │
└──────────────────────────────────────────────────────────────────────────┘
```

- Layout inspired by an identity record: photo on the left, the main data on the right, then sections in a fixed order.
- A red banner replaces the status line for `suspended` and `revoked`, with the reason.
- The "Report misuse" button goes to `abuseContact`.

**Card check.** When the profile is opened from a card's QR code (`?carteira=<code>`), a box above it shows the card's status: green if valid, blue if replaced, expired or the persona is not active, red if revoked, unknown or belonging to another persona (SPEC 12.4).

### 4.1 Profile of an unclaimed record

```
┌──────────────────────────────────────────────────────────────────────────┐
│  ⓘ This record was created by Census from public sources.                │
│    Magazine Luiza S/A has not claimed or endorsed it.                    │
│    [I am the owner]                         [Request removal]            │
├────────────────────┬─────────────────────────────────────────────────────┤
│  ┌──────────────┐  │  Lu                [PRE-REGISTERED, NOT CLAIMED]    │
│  │  (no image)  │  │  PER-BR-2026-000002                                 │
│  └──────────────┘  │  Probable owner (public sources):                   │
│                    │  MAGAZINE LUIZA S/A · CNPJ 47.960.950/0001-21       │
├────────────────────┴─────────────────────────────────────────────────────┤
│  No official channel has been proven yet.                                │
│  Sources: [Bain] [Meio & Mensagem]                                       │
└──────────────────────────────────────────────────────────────────────────┘
```

### 4.2 In memoriam profile (discontinued persona)

```
┌──────────────────────────────────────────────────────────────────────────┐
│  This AI persona was discontinued. The record stays as a memorial,       │
│  built from public sources.                                              │
├────────────────────┬─────────────────────────────────────────────────────┤
│  ┌──────────────┐  │  Tay                                [IN MEMORIAM]   │
│  │  grayscale   │  │  PER-US-2026-000024                                 │
│  │    photo     │  │  Created by: Microsoft Corporation                  │
│  └──────────────┘  │  Active: Mar/2016 to Mar/2016                       │
├────────────────────┴─────────────────────────────────────────────────────┤
│  What happened: short summary, based on the sources.                     │
│  Sources: [Wikipedia] [TechCrunch]                                       │
└──────────────────────────────────────────────────────────────────────────┘
```

Without a photo, the frame shows the user icon with "no image", also in gray.

## 5. Verify a message

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Verify a message                                                        │
│  Paste the verification link or the signed message:                      │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │ https://census.ia.br/m/7KQ2…                                       │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│  [Verify]                                                                │
├──────────────────────────────────────────────────────────────────────────┤
│  ✓ Authentic message from Cláudio (PER-BR-2026-000001)                   │
│    Sent 13 Dec 2026, 14:02 · key k1 · persona active                     │
│    Text: "Your certificate is ready for pick-up…"                        │
│    Compare this text with the one you received.                          │
└──────────────────────────────────────────────────────────────────────────┘
```

Possible results: authentic; invalid signature; authentic but the persona is now suspended or revoked; key compromised at the time of signing.

## 6. Registration and claim wizard

```
 1 Account ─── 2 Owner ─── 3 Persona ─── 4 Channels ─── 5 Contract ─── 6 Plan
```

1. **Account:** email and password; email confirmed by code.
2. **Owner:** CNPJ (data filled from Receita Federal) or CPF; choose whether a natural person's name is shown.
3. **Persona:** name, photo, description, purpose, kind, languages, engine, limits. Image rights declaration.
4. **Channels:** add domain, WhatsApp, email, profiles; each one shows its proof instructions (DNS record, code, bio token).
5. **Contract:** download the membership contract as a PDF, sign it without editing with the gov.br signature (assinador.iti.br, silver or gold account) or an ICP-Brasil certificate, and upload the signed PDF; the screen shows the result of the SPEC 6.2 check. Claiming a pre-registered persona also goes through this step.
6. **Payment:** the Verified annual fee, R$ 9.99, through Mercado Pago (Pix or card). The record becomes active only after payment. Persona keys are generated on the owner's side, and the public key is uploaded.

Claiming an unclaimed record uses the same wizard, starting at step 5 with the record's data already filled.

## 7. Owner area

### 7.1 Dashboard

```
┌──────────────────────────────────────────────────────────────────────────┐
│  [Census]   My personas   Billing   Team   API   Account     [Exit]      │
├──────────────────────────────────────────────────────────────────────────┤
│  OK COMPUTER INFORMATICA LTDA · Verified plan                            │
│                                                                          │
│  ⚠ 1 channel failed its last check (Cláudio · Instagram)    [Fix]        │
│  ⓘ Renewal of Cláudio due on 13 Dec 2027                                 │
│                                                                          │
│  Persona        Number               Level      Status   Valid until     │
│  Cláudio        PER-BR-2026-000001   Verified   Active   13 Dec 2027     │
│  Cláudia        PER-BR-2027-000412   Verified   Active   02 Mar 2028     │
│  [+ New persona]   [Claim an existing persona]                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Persona page (owner view)

Tabs: **Public profile · Channels · Keys · Private data · Documents · History**

| Tab | What the owner sees and does |
| --- | --- |
| Public profile | Edit name, photo, gallery, voice sample, description, limits, engine. Preview of the public page. Changes to name and engine enter the public history. |
| Channels | Add or remove channels, see proof status and next re-check, get DNS records and tokens. |
| Keys | List of persona keys with status; add a key, retire a key, report a compromised key. |
| Private data | Contact email and phone, address, natural-person name visibility switch. Visible only here. |
| Documents | Download the signed registration statements, the Receita Federal checks and invoices. |
| Public profile: ID card | Download the persona ID card as a signed PDF (SPEC 12.4). Only for a registered, active persona. Each download issues a new card and the previous one stops being valid. |
| History | Full history, including private events (logins, team changes). |

Actions: renew, pause (suspend at owner's request), transfer to another owner, close, request transfer of the on-chain token to own wallet.

### 7.3 Team and API (**[Suggestion]** future plan for companies)

- Team: invite users by email, roles `admin`, `editor`, `viewer`.
- API: create and revoke API keys, see usage, read the API documentation.

---

## 8. Visual notes **[Suggestion]**

- Sober and institutional, like registro.br and government registry sites: white background, one strong brand colour, plenty of space.
- Badge colours: Verified green, Not verified grey, Pre-registered blue-grey, Suspended and Revoked red. Colour is never the only signal; each badge has its text.
- The public profile prints well on one A4 page, so it can be attached to documents.
- Mobile first: most lookups will come from a phone, often from a WhatsApp link or a QR code.
