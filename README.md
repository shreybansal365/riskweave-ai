<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
    <img src="docs/assets/logo.svg" width="465" alt="RiskWeave AI">
  </picture>
</p>

<p align="center"><strong>Why did one unusual bank transfer go through while another was held?</strong></p>

RiskWeave AI gives fraud analysts a single timeline for a customer’s sign-in and payment. A customer replacing their phone can look suspicious even when the transfer is routine. A failed sign-in check followed by a large transfer to a new payee gives the analyst a different case to investigate.

**Built by Shrey Bansal.** The public demo uses two saved, synthetic cases and opens without a sign-in.

**[Explore the read-only cases](https://shreybansal365.github.io/riskweave-ai/)** · [Watch the narrated walkthrough](https://shreybansal365.github.io/riskweave-ai/walkthrough.html) · [Architecture and testing](#architecture-and-testing) · [Evaluation](#evaluation)

[![Analyst workspace showing the held ₹4,200 transfer, a risk score of 89, and its sign-in and payment evidence.](media/analyst-workspace.png)](https://shreybansal365.github.io/riskweave-ai/account-takeover.html)

## Two transfers, two decisions

| Synthetic payment | Recorded decision |
| --- | --- |
| [₹750 to a familiar payee](https://shreybansal365.github.io/riskweave-ai/legitimate-new-device.html). The customer has replaced their phone. The amount fits their payment history. | **23/100.** Permit the transfer and monitor the account. |
| [₹4,200 to a new payee](https://shreybansal365.github.io/riskweave-ai/account-takeover.html). A sign-in check failed and the amount is unusually high for this customer. | **89/100.** Hold the transfer and open a critical incident. |

### Follow the evidence behind the hold

At **2:38 p.m.** a multi-factor authentication check failed. A **₹4,200 transfer to a new payee** followed at **3:00 p.m.** RiskWeave links those two records as one of three pairs that contributed to the hold. The analyst can open each record directly from the decision.

<p align="center">
  <a href="https://shreybansal365.github.io/riskweave-ai/account-takeover.html#timeline">
    <img src="media/evidence-trail.png" width="640" alt="Selected views of the failed sign-in check at 14:38, the original transfer at 15:00 and the ₹4,200 hold.">
  </a>
</p>

These close-ups show the two selected timeline entries, 22 minutes apart. Open the [sign-in record](https://shreybansal365.github.io/riskweave-ai/account-takeover.html#record-2) or the [original payment](https://shreybansal365.github.io/riskweave-ai/account-takeover.html#record-9).

## Watch the investigation

[![Play the 46-second narrated walkthrough of the monitored payment and the held transfer.](docs/media/walkthrough-poster.jpg)](https://shreybansal365.github.io/riskweave-ai/walkthrough.html)

The walkthrough follows both payments from sign-in to decision. English captions and a [text transcript](media/transcript.md) are available.

### The analyst’s view on a phone

The ₹750 case puts the amount, score and recommendation first. An analyst can then inspect the same evidence history on a smaller screen. A later hold or release gets its own timeline entry, preserving the original payment instruction.

<p align="center"><img src="media/analyst-phone.png" width="285" alt="Phone view of the ₹750 payment. The score is 23 and the transfer is permitted under monitoring."></p>

## Architecture and testing

Python rules identify specific events, such as a failed authentication check. An Isolation Forest model adds a limited number of points when sign-in or payment behaviour departs from the customer’s usual pattern. Related signals can contribute additional points to the decision.

```mermaid
flowchart TD
    accTitle: How a payment becomes an investigation
    accDescr: Sign-in and payment activity feed the Python risk engine. PostgreSQL stores the decision and its evidence. The analyst workspace and the static demo both read saved results.
    A[Sign-in and device events] --> C[Python risk engine]
    B[Payments and account history] --> C
    C --> D[(PostgreSQL<br/>Decision and evidence)]
    D --> E[Analyst workspace]
    D --> F[Read-only case demo]
    classDef input fill:#e9f5f2,stroke:#387b74,color:#123e38
    classDef engine fill:#11263c,stroke:#11263c,color:#ffffff
    classDef stored fill:#f4f6f8,stroke:#526176,color:#18293d
    classDef output fill:#fbf1df,stroke:#9a762e,color:#503e19
    class A,B input
    class C engine
    class D stored
    class E,F output
```

The backend saves the decision with the records that explain it. FastAPI serves that record to the React and TypeScript analyst workspace, so revisiting a case shows what justified the original recommendation. The public demo presents two exported investigations and works offline.

| What was tested | Result in the verified build |
| --- | --- |
| Backend scoring, database writes and case history | 144 tests passed with PostgreSQL |
| Frontend components and application behaviour | 49 tests passed |
| Browser workflows | 102 checks passed across Chromium, Firefox and WebKit |

## Evaluation

A separate stress test scored 48 synthetic payments. All had unusual sign-in and payment activity. The labels were fixed before scoring.

| Recommendation | Authorised payments (24) | Simulated takeovers (24) |
| --- | ---: | ---: |
| Permit or permit under monitoring | 15 | 10 |
| Request additional verification | 9 | 2 |
| Hold for review | 0 | 12 |

Including points for related signals moved takeover holds from 4 to 12 at the same hold threshold. Ten takeovers still went through under monitoring. When the two scoring versions flagged comparable numbers of authorised payments, the additional points gave no consistent advantage. [How the 48 cases were tested](https://shreybansal365.github.io/riskweave-ai/methodology.html#stress-test)

## Offline use and permissions

Open `docs/index.html` in a local copy to explore both cases and play the recording offline. You may share the official link or keep an unmodified copy for review, including a hiring review.

The site’s HTML and CSS use Apache 2.0. For permission to republish the original portfolio writing, screenshots or recording, contact Shrey Bansal. The RiskWeave AI name and logo are reserved. [Code licence](LICENSE) · [Asset permissions and credits](NOTICE)
