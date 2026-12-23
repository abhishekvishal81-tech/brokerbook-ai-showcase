<p align="center">
  <img src="brokerbook-showcase.svg" alt="BrokerBook.ai conceptual workflow: register, verify visit, record booking and calculate commission." width="100%">
</p>

# BrokerBook.ai

**A real-estate brokerage workflow prototype**

BrokerBook.ai explores a straightforward solution to a common brokerage problem: keeping track of who first registered a prospective buyer, whether a site visit happened, and what commission becomes due after a booking.

## Prototype capabilities

| Workflow | What the prototype demonstrates |
| --- | --- |
| Buyer registration | Capture a buyer's name, phone number and referring broker. |
| Broker attribution | Check for a duplicate buyer phone number in the same device's records. |
| Site visit | Advance a registration using a locally displayed demonstration code. |
| Booking | Record a sale value and commission rate; calculate brokerage amount. |
| Commission overview | View due amounts grouped by broker. |
| Follow-up | Mark a lead as lost, revise commission or remove a demo record. |

## Architecture and status

The Android proof of concept uses a lightweight WebView interface with device-local storage. The demonstration supports a single-device workflow. It does **not** yet provide a shared multi-broker database, verified SMS/OTP, production authentication or real payment processing.

The diagram above illustrates the demonstrated workflow; it is not an application screenshot. This public portfolio repository contains project documentation only. The original prototype artifact and implementation remain private.

## Next steps

- Secure multi-broker access and server-side buyer attribution.
- Consent-based customer registration and verified visit confirmation.
- Reliable audit history, reconciliation, and privacy/security review.
- Validation with synthetic data before any production pilot.

**Created by Abhishek Vishal.**
