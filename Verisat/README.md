git add .
### 📖 README for **Verisat**

# Verisat Smart Contract

**Verisat** is a Clarity-based smart contract for tracking the **provenance, ownership, and authentication** of digital artwork on the Stacks blockchain. It ensures transparent verification of authenticity through trusted authentication houses while maintaining a complete historical record of an artwork’s lifecycle.

---

## 🚀 Features

* **Artwork Registration** – Artists or curators can register digital artworks with unique IDs.
* **Status Tracking** – Each artwork can transition through statuses (`Created`, `Authenticated`, `Sold`, `Archived`).
* **Authentication System** – Trusted authentication houses (e.g., Sotheby’s, Christie’s) can validate an artwork.
* **Revocation of Authentication** – Authentications can be revoked by the curator or the authentication house itself.
* **Provenance History** – Every status change is permanently recorded for provenance tracking.
* **Curator Controls** – The contract curator manages authentication houses and has elevated privileges.

---

## 📂 Data Structures

* **artwork-records** → Stores creator, current status, and history of changes.
* **artwork-authentications** → Records authentication details including the house, timestamp, and validity.
* **authentication-houses** → Maintains a whitelist of approved authentication houses.

---

## 🔑 Constants

### Status

* `STATUS_CREATED (u1)`
* `STATUS_AUTHENTICATED (u2)`
* `STATUS_SOLD (u3)`
* `STATUS_ARCHIVED (u4)`

### Authentication Types

* `AUTH_SOTHEBYS (u1)`
* `AUTH_CHRISTIES (u2)`
* `AUTH_PHILLIPS (u3)`
* `AUTH_BONHAMS (u4)`

### Errors

* `ERR_UNAUTHORIZED (u1)`
* `ERR_INVALID_ARTWORK (u2)`
* `ERR_STATUS_UPDATE_FAILED (u3)`
* `ERR_INVALID_STATUS (u4)`
* `ERR_INVALID_AUTHENTICATION (u5)`
* `ERR_AUTHENTICATION_EXISTS (u6)`

---

## ⚙️ Public Functions

* **`register-artwork (artwork-id uint, initial-status uint)`**
  Registers a new artwork.

* **`update-artwork-status (artwork-id uint, new-status uint)`**
  Updates the status of an artwork.

* **`add-authentication-house (authenticator principal, auth-type uint)`**
  Adds a new authentication house (curator only).

* **`add-authentication (artwork-id uint, auth-type uint)`**
  Adds authentication proof for an artwork.

* **`verify-artwork-authenticity (artwork-id uint, auth-type uint)`**
  Checks whether an artwork is authenticated.

* **`revoke-authentication (artwork-id uint, auth-type uint)`**
  Revokes authentication for an artwork.

---

## 📖 Read-Only Functions

* **`get-artwork-history (artwork-id uint)`**
  Returns the full status history of an artwork.

* **`get-artwork-status (artwork-id uint)`**
  Returns the current status of an artwork.

* **`get-authentication-details (artwork-id uint, auth-type uint)`**
  Returns authentication details for a given artwork and authentication type.

---

## 🛠️ Usage Flow

1. **Curator deploys contract** → Becomes the contract curator.
2. **Artists register artworks** → Start with `STATUS_CREATED`.
3. **Curator adds authentication houses** → Sotheby’s, Christie’s, etc.
4. **Authentication houses authenticate artworks** → Adds verifiable provenance.
5. **Collectors or artists update statuses** → From created → sold → archived.
6. **Provenance remains publicly accessible forever.**

---

## 🧪 Example Workflow

1. Artist registers artwork `u101` with status `STATUS_CREATED`.
2. Curator adds Christie’s (`principal`) as `AUTH_CHRISTIES`.
3. Christie’s authenticates artwork `u101`.
4. Artwork status updated to `STATUS_AUTHENTICATED`.
5. Buyer purchases artwork → status set to `STATUS_SOLD`.
6. Public can verify authentication and ownership history at any time.

---

##