# AML Detection Scenarios

Transaction monitoring scenarios for anti-money laundering and counter-terrorism financing, written from the mobile money and betting sector rather than from a textbook.

Most published AML material assumes a Western retail bank. In a market where more than half of GDP moves through mobile money and cash-out happens at a kiosk, the typologies look different and so should the detection.

---

## Why this exists

I handle AML and CTF compliance for betting and gaming operators. The scenarios here are the patterns that actually generate alerts, with the thresholds and the false positives that come with them.

Compliance teams tend to write rules from regulation. Security teams tend to write rules from behaviour. The useful ones sit in between.

---

## Scenarios

| Scenario | Typology | Signal |
|---|---|---|
| Structuring | Placement | Multiple deposits just under a reporting threshold |
| Rapid pass-through | Layering | Funds in and out within a short window, minimal retention |
| Mule network | Layering | Many-to-one then one-to-many, with shared device or IP |
| Agent concentration | Placement | Cash-out volume at one agent far above local peers |
| Betting round-tripping | Integration | Large stake, minimal play, rapid withdrawal |
| Dormant reactivation | Placement | Long-idle account resumes at unusual volume |
| Cross-border velocity | Layering | Rapid sequence of international transfers below thresholds |

Each is documented with the logic, the tuning starting point, the false positives it will generate, and the regulatory reference.

---

## The Kenyan context

Three things make this market distinct.

**The agent layer is where the money exits.** Every fraud and laundering chain ends with cash coming out at a physical agent. That layer receives far less monitoring attention than the digital layer, and it is where concentration analysis pays off most.

**Betting is a laundering vector, not just a fraud target.** Deposit, place minimal-risk bets, withdraw as apparently legitimate winnings. Round-tripping detection matters more here than in most sectors.

**SIM registration is the identity control.** A documented scheme using 123,000 fraudulently registered SIM cards moved KSh 500 million through overdraft facilities. If registration integrity is weak, KYC downstream is decorative.

---

## Tuning

Every threshold here is a starting point, not a recommendation. Thresholds that are not calibrated to your own customer base produce either an unmanageable alert queue or a false sense of coverage.

The method: run each scenario over 90 days of historical data, measure the alert volume, and adjust until the queue is one your team can actually clear. A scenario generating more alerts than you can investigate is not a control.

---

## Regulatory reference

- Proceeds of Crime and Anti-Money Laundering Act (POCAMLA)
- Central Bank of Kenya AML/CFT guidelines for payment service providers
- Financial Reporting Centre suspicious transaction reporting obligations
- Virtual Asset Service Providers Act, for crypto-adjacent flows

---

## License

MIT. Maintained by [Ongalo Glenn](https://glenn456.github.io) — security analyst, Nairobi.
