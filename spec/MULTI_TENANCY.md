# Multi Tenancy

Hierarchy tenant -> outlet -> device; immutable IDs independent of IP. Enrollment binds device credential to tenant/outlet/role; rotate and revoke independently. Derive scope from verified identity. Every query, cache, export, notification and audit lookup scoped; enforce database constraints and preferably defense-in-depth row policies. Support RBAC: viewer, engineer, tenant admin; least privilege, MFA via approved identity provider. No cross-tenant access by default. Test guessed IDs, forged tenant payloads, exports, revoked credentials and notification routing.
