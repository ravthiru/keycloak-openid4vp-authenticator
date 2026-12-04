# Keycloak OpenID4VP & mDL Authenticator SPI

[![Keycloak](https://shields.io)](https://keycloak.org)
[![Standard](https://shields.io)](https://openid.net)
[![License](https://shields.io)](LICENSE)

A drop-in **Keycloak Authentication & Protocol Mapper SPI** that enables passwordless login, progressive KYC onboarding, and step-up MFA using **Mobile Driver Licences (mDLs)** and **Verifiable Credentials (VCs)**.

Built for enterprise IAM architects, this extension bridges modern digital identity wallets (ISO/IEC 18013-7 & OpenID4VP) directly into standard OIDC and SAML enterprise workflows—without requiring changes to downstream applications.

---

## ✨ Key Features

* **Cross-Device & Same-Device Flows:** Renders a dynamic QR code for desktop logins and a native deep-link trigger for mobile browsers.
* **Selective Disclosure (Zero-PII Ready):** Request only the exact claims required (e.g., `age_over_18` instead of full date of birth) to minimize data breach liability.
* **Step-Up MFA & First Broker Login:** Use as a standalone passwordless authenticator, an account-linking step during onboarding, or an `acr_values`-triggered step-up check for high-risk transactions.
* **Custom OIDC Protocol Mapper:** Inject verified credential claims and cryptographic audit metadata directly into outbound JWT Access/ID tokens—with optional **Zero-Storage mode** (no PII persisted in the Keycloak database).
* **Pluggable Verifier Engine:** Abstracted verification provider interface supporting local trust-list validation or external verifier backends (e.g., MATTR, SpruceID, or custom OpenID4VP verifiers).

---

## 🏗️ How It Works

```text
+-------------+       1. Login / Step-Up        +----------------------+

|  User / App | ------------------------------> |   Keycloak Server    |
+-------------+                                 |  (OpenID4VP SPI)     |
       |                                        +----------------------+

       |  2. Scan QR / Deep Link                           |
       v                                                   | 3. Verify Signature &
+-------------+     4. Signed VP (mDL Claims)              |    Issuer Trust List

| Digital ID  | -----------------------------------------> v
|   Wallet    |                                 +----------------------+
+-------------+                                 | Verifier Engine /    |

                                                | Public Trust List    |
                                                +----------------------+
```

1. **Authorization Request:** Keycloak generates an OpenID4VP presentation request based on the admin-configured claims template.
2. **Wallet Consent:** The user scans the QR code using an ISO 18013-7 / OpenID4VP compatible wallet and approves selective disclosure of requested attributes.
3. **Cryptographic Verification:** The SPI validates the wallet's response against the issuing authority's public certificates (e.g., Austroads DTS, eIDAS, or custom trust lists).
4. **Token Issuance:** Verified claims are mapped to the Keycloak session and issued to the target application as standard OIDC claims or SAML assertions.

---

## 🚀 Quick Start (Local Docker Setup)

### Prerequisites
* Java 17 or 21
* Maven 3.9+
* Docker & Docker Compose

### 1. Build the SPI JAR
```bash
git clone https://github.com
cd keycloak-openid4vp-authenticator
mvn clean package
```

### 2. Run with Keycloak
Copy the compiled provider JAR into Keycloak's `providers/` directory and start the server:

```bash
docker run -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  -v $(pwd)/target/keycloak-openid4vp-authenticator.jar:/opt/keycloak/providers/keycloak-openid4vp-authenticator.jar \
  quay.io/keycloak/keycloak:latest start-dev
```

---

## ⚙️ Configuration in Keycloak Admin Console

1. Log into the **Keycloak Admin Console** (`http://localhost:8080/admin`).
2. Navigate to **Authentication** -> **Flows**.
3. Duplicate the default `Browser` flow (e.g., `Browser - mDL Verification`).
4. Click **Add execution** and select **`OpenID4VP / mDL Authenticator`**.
5. Set the requirement to `Required` or `Alternative` and click the **Settings (gear icon)** to configure:
   * **Verifier Backend URL & API Key** (or enable Sandbox/Mock Mode for local testing)
   * **Document Type (`docType`):** e.g., `org.iso.18013.5.1.mDL`
   * **Requested Claims:** Comma-separated list (e.g., `given_name, family_name, age_over_18`)
   * **Zero-Storage Mode:** Toggle `ON` to pass claims solely via transient session notes to the OIDC Token Mapper without saving PII to Keycloak's user database.
6. Bind the new flow under **Authentication** -> **Bindings**.

---

## 🧩 Repository Structure

```text
keycloak-openid4vp-authenticator/
├── spi-core/               # Keycloak AuthenticatorFactory, Authenticator & Session state
├── spi-mappers/            # Custom OIDC ProtocolMappers for transient/persistent claims
├── verifier-client/        # Pluggable OpenID4VP / ISO 18013-7 verification interfaces
├── theme-resources/        # FreeMarker (.ftl) templates & JS polling/QR components
└── docker-compose.yml      # Local dev environment with Keycloak + Mock Wallet Verifier
```

---

## 🗺️ Roadmap

- [x] Core Keycloak Authenticator SPI & FreeMarker QR UI
- [x] Configurable Selective Disclosure (`org.iso.18013.5.1.mDL`)
- [x] Zero-PII-Storage OIDC Protocol Mapper
- [ ] Infinispan distributed cache support for clustered HA deployments
- [ ] Multi-trust-list resolver (Austroads Digital Trust Service, EU eIDAS 2.0, US AAMVA)
- [ ] Cryptographic Audit Receipt generator (AML/CTF compliance logging)

---

## 🤝 Contributing & Commercial Support

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request.

For enterprise SLA support, multi-region trust-list integrations, or custom IAM deployment assistance, contact **[your-email@yourdomain.com]**.

## 📄 License

Distributed under the Apache 2.0 License. See `LICENSE` for more information.
