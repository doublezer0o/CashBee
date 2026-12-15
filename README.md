# CashBee

CashBee is an Android local-demo wallet prototype.

## Current prototype features
- Create multiple local test accounts on one device
- Log in to each account with a 4-digit demo PIN
- Separate simulated balances
- Simulated Send Money between local accounts
- Transaction IDs and transaction history
- CashBee-branded mobile interface

## Important limitations
This is a local prototype only. All balances and transfers are fictional, stored in local app storage, and have no cash value. It does not connect to banks, mobile financial services, payment gateways, or any real-money network. It is not suitable for production use.

The current demo stores PINs locally for testing. Do not use a real or reused PIN. Production authentication, server-side ledger, audit logs, fraud controls, secure key management, and legal approvals are required before any real-money service can be launched.

## Build
GitHub Actions builds a debug APK on every push to `main`. Download the `CashBee-debug-apk` artifact from the Actions run.
