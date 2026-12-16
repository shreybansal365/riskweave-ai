<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
    <img src="docs/assets/logo.svg" width="465" alt="RiskWeave AI">
  </picture>
</p>

<p align="center"><strong>Why did one unusual bank transfer go through while another was held?</strong></p>

RiskWeave AI helps fraud analysts decide when an unusual sign-in warrants interrupting a bank transfer. Both cases start with a new device. Follow the sign-in checks, payee history and amounts to see why the two payments receive different treatment.

**Built and maintained by Shrey Bansal.** The public demo uses two saved, synthetic cases and opens without a sign-in.

**[Explore the read-only cases](https://shreybansal365.github.io/riskweave-ai/)** · [Watch the narrated walkthrough](https://shreybansal365.github.io/riskweave-ai/walkthrough.html) · [Architecture and testing](#architecture-and-testing) · [Evaluation](#evaluation)

[![Analyst workspace showing the held ₹4,200 transfer, a risk score of 89, and its sign-in and payment evidence.](media/analyst-workspace.png)](https://shreybansal365.github.io/riskweave-ai/account-takeover.html)

## Two transfers, two decisions

| Synthetic payment | Recorded decision |
| --- | --- |
| [₹750 to a familiar payee](https://shreybansal365.github.io/riskweave-ai/legitimate-new-device.html). The customer completes the sign-in check on a replacement phone. The amount fits their history. | **23/100.** Permit the transfer and monitor the account. |
| [₹4,200 to a new payee](https://shreybansal365.github.io/riskweave-ai/account-takeover.html). A sign-in check failed and the amount is unusually high for this customer. | **89/100.** Hold the transfer and open a critical incident. |

### Follow the evidence behind the hold

A multi-factor authentication (MFA) check failed at **14:38 India Standard Time**. A ₹4,200 transfer request followed **22 minutes later**. The amount was at least five times the customer’s median payment. Pairing the failed check with that unusually high amount added **6 points** to the risk score.

<p align="center">
  <a href="https://shreybansal365.github.io/riskweave-ai/account-takeover.html#evidence">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="media/evidence-trail.png">
      <img src="media/evidence-trail.gif" width="640" alt="Explore the held ₹4,200 transfer. A failed check at 14:38 and the payment at 15:00 form one of three evidence pairs that added 18 points to the final score of 89.">
    </picture>
  </a>
</p>

Open the [failed check at 14:38](https://shreybansal365.github.io/riskweave-ai/account-takeover.html#record-2) or the [transfer at 15:00](https://shreybansal365.github.io/riskweave-ai/account-takeover.html#record-9). Choose **Back to evidence**, then **View score breakdown**. The three pairs added **18 points** in total, bringing the score to **89/100** after rounding. The score is a risk index. It does not measure the probability of fraud.

## Watch the investigation

[![Play the 70-second narrated walkthrough of the monitored payment and the held transfer.](docs/media/walkthrough-poster.jpg)](https://shreybansal365.github.io/riskweave-ai/walkthrough.html)

Follow the cursor from the **₹750 payment** at 0:07 to the **₹4,200 transfer** at 0:28. At 0:41, the timeline shows the failed sign-in check. At 0:56, the score breakdown shows where the extra points came from. Turn on English captions or [read the transcript](media/transcript.md).

### The analyst’s view on a phone

The ₹750 case puts the amount, score and recommendation first. An analyst can then inspect the same evidence history on a smaller screen. A later hold or release gets its own timeline entry, preserving the original payment instruction.

<p align="center"><img src="media/analyst-phone.png" width="285" alt="Phone view of the ₹750 payment. The score is 23 and the transfer is permitted under monitoring."></p>

## Architecture and testing

Python rules identify specific events, such as a failed authentication check. An Isolation Forest model adds a limited number of points when sign-in or payment behaviour departs from the customer’s usual pattern. Related signals can contribute additional points to the decision.

<p align="center">
  <img src="media/investigation-flow.svg" width="520" alt="Sign-in events and payment history feed the Python risk engine. PostgreSQL saves the decision and its evidence. FastAPI serves the analyst workspace, and a static export supplies the read-only demo.">
</p>

**Analyst workspace.** PostgreSQL stores each decision with its supporting records. FastAPI serves the original recommendation and subsequent analyst actions to the React and TypeScript workspace. An analyst can find a case by its displayed reference, inspect the transfer and see whether a later review changed the payment status.

**Public walkthrough.** This repository contains two exported investigations, screenshots, a short animation and the narrated walkthrough. Both the hosted and offline versions read saved results. The scoring engine and writable case management stay in the private application.

| What was tested | Result in the verified build |
| --- | --- |
| Backend scoring, database writes and case history | 148 tests passed with PostgreSQL |
| Frontend components, application behaviour and build configuration | 57 tests passed |
| Browser workflows | 114 checks passed across Chromium, Firefox and WebKit |

## Evaluation

A separate stress test scored 48 synthetic payments. All had unusual sign-in and payment activity. The labels were fixed before scoring.

| Recommendation | Authorised payments (24) | Simulated takeovers (24) |
| --- | ---: | ---: |
| Permit or permit under monitoring | 15 | 10 |
| Request additional verification | 9 | 2 |
| Hold for review | 0 | 12 |

At a fixed hold threshold, including points for related signals increased simulated takeover holds from 4 to 12. Ten takeovers still went through under monitoring. When both versions flagged comparable numbers of authorised payments, the extra points gave no consistent advantage. These results describe the [48 designed cases](https://shreybansal365.github.io/riskweave-ai/methodology.html#stress-test) and do not establish performance on real bank transfers.

## Offline use and permissions

Open `docs/index.html` in a local copy to explore both cases and play the recording offline. You may share the official link or keep an unmodified copy for review, including a hiring review.

The site’s HTML and CSS use Apache 2.0. For permission to republish the original portfolio writing, screenshots, animation or recording, contact Shrey Bansal. The RiskWeave AI name and logo are reserved.

[Code licence](LICENSE) · [Asset permissions and credits](NOTICE) · [Report a security issue](SECURITY.md)
