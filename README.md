<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
    <img src="docs/assets/logo.svg" width="465" alt="RiskWeave AI">
  </picture>
</p>

<p align="center"><strong>Why did one unusual bank transfer go through while another was held?</strong></p>

RiskWeave AI gives a fraud analyst the sign-in history, payment evidence and reason for a transfer decision in one investigation. A new phone can belong to the right customer. A failed authentication challenge followed by an unusual payment deserves a closer look.

**Built by Shrey Bansal.** [Explore the two investigations](https://shreybansal365.github.io/riskweave-ai/) · [Watch the narrated walkthrough](https://shreybansal365.github.io/riskweave-ai/walkthrough.html)

[![RiskWeave analyst workspace showing a held ₹4,200 transfer, its risk score of 89, and the sign-in and payment evidence.](media/analyst-workspace.png)](https://shreybansal365.github.io/riskweave-ai/account-takeover.html)

## Two transfers, two decisions

| | A customer replaces their phone | A simulated account takeover |
| --- | --- | --- |
| Payment | ₹750 to a familiar payee | ₹4,200 to a new payee |
| Evidence | The device is new. The payment fits the customer's history. | A failed authentication challenge and an unusually large transfer are among three pairs of related signals. |
| Decision | **23 / 100.** Permit the transfer and monitor the account. | **89 / 100.** Hold the transfer and open a critical incident. |
| Follow the case | [Inspect the monitored payment](https://shreybansal365.github.io/riskweave-ai/legitimate-new-device.html) | [Inspect the held transfer](https://shreybansal365.github.io/riskweave-ai/account-takeover.html) |

## Watch the investigation

[![Play the 46-second narrated walkthrough of the two transfer decisions.](docs/media/walkthrough-poster.jpg)](https://shreybansal365.github.io/riskweave-ai/walkthrough.html)

The recording follows both payments from the first sign-in signal to the final action. English captions and a [transcript](media/transcript.md) are available.

## Inside the analyst workspace

An analyst can move from a decision to its supporting sign-in and payment records, read them in time order, and record a case disposition. A later analyst action has its own timeline entry. On a phone the amount, score and treatment come first.

<p align="center"><img src="media/analyst-phone.png" width="285" alt="Phone view of the analyst application with the guarded score of 23 and the permitted payment."></p>

```mermaid
flowchart TD
    A[Sign-in and device events] --> C[Backend risk engine]
    B[Transfer and customer history] --> C
    C --> D[(Decision and evidence in PostgreSQL)]
    D --> E[React analyst workspace]
    D --> F[Saved cases for the public demo]
```

| Component | Engineering detail |
| --- | --- |
| **Risk engine** | Python rules score sign-ins and payments independently. A fixed-seed Isolation Forest adds bounded anomaly points. Related signals can add points to the combined decision. |
| **Decision service** | FastAPI exposes the stored result and its supporting records. PostgreSQL persists both. Replaying the same synthetic scenario returns the same logical case. |
| **Investigation** | React and TypeScript display the backend decision and an ordered evidence timeline. The analyst can review a case, add a note and track a simulated hold or release. |
| **Public demo** | Two saved investigations run as static pages with local assets. Anyone can explore them without an account or a running API. |

## Evaluation

In a 48-case stress test, every payment had unusual signals in both domains. Half were authorised and half were simulated takeovers.

| Recommendation | Authorised payments | Simulated takeovers |
| --- | ---: | ---: |
| Permit or permit under monitoring | 15 | 10 |
| Request additional verification | 9 | 2 |
| Hold for review | 0 | 12 |

At the fixed hold threshold, adding interaction points increased takeover holds from 4 to 12. When the number of authorised payments challenged was held comparable, the advantage varied. Ten takeovers still went through under monitoring. These counts describe the designed synthetic cases. [Read the methodology](https://shreybansal365.github.io/riskweave-ai/methodology.html)

The public repository contains the walkthrough, saved case summaries and portfolio media. For an offline visit, open `docs/index.html` from a local copy. [Asset and licence notices](NOTICE)
