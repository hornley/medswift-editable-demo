# MedSwift pricing recommendation

**Planning estimate, Philippines · 23 October 2026**

## Recommendation

**Model:** annual, per-hospital-site subscription tiered by staffed bed capacity, plus a one-time setup and integration fee. Sell cards separately per issued card. Do not charge per emergency scan or per clinician seat.

The pricing below assumes a production service that delivers the PDF's emergency-record access, security, hosting, support, and agreed hospital interfaces. The current repository is only an editable browser prototype: it has no live RFID/NFC reader flow, backend, cloud sync, offline encrypted record store, audit trail, or HIS integration. These are target prices for a future production product, not a price for the prototype as it stands.

All figures are PHP, indicative, and exclude VAT if applicable, travel, hardware, and fees charged by a hospital's existing HIS vendor.

| Tier | Monthly installments¹ | Annual prepayment² | Intended fit |
|---|---:|---:|---|
| Clinic / pilot | ₱15,000–₱25,000/month | ₱153,000–₱255,000/year | One site, up to 25 staffed beds |
| Community hospital | ₱30,000–₱60,000/month | ₱306,000–₱612,000/year | One site, 26–100 staffed beds |
| Regional hospital | ₱75,000–₱150,000/month | ₱765,000–₱1,530,000/year | One site, 101–300 staffed beds |
| Large hospital / network | Custom | Custom | More than 300 beds, multiple sites, or high-availability requirements |

¹ Monthly installments require a 12-month agreement. ² Annual prepayment is 15% below twelve monthly installments. Every tier includes emergency-record access, standard roles, hosting, updates, and business-hours support; higher tiers accommodate more capacity and agreed support response.

Keep the core emergency feature set consistent across tiers. Let the value metric reflect hospital size and deployment burden, not usage in an emergency. Quarterly billing can also be offered against a 12-month commitment at the undiscounted rate.

## Setup, integration, and payment schedule

| One-time work | Planning range | Covers |
|---|---:|---|
| Base site setup | ₱100,000–₱250,000 | Tenant and roles, configuration, staff training, and a standard data-import template; no code-level HIS interface |
| One standard HIS interface | ₱350,000–₱900,000 | One documented HL7 or FHIR interface, field mapping, test environment, and user acceptance support |
| Legacy or multiple interfaces | ₱900,000–₱2,500,000+ | Custom or undocumented interfaces, multiple systems, on-premises network work, or substantial data cleanup; scope after discovery |

Bill implementation against milestones: **30% at kickoff, 40% when the interface is ready for user acceptance testing, and 30% at go-live acceptance**. Keep the recurring subscription separate. If the buyer needs subscription installments, bill quarterly in advance under a 12-month agreement; reserve the 15% discount for annual prepayment.

These integration figures are engineering allowances, not supplier quotes. Confirm the hospital's HIS product/version, interface documentation, sandbox access, network/security requirements, and external vendor fees before signing a fixed-price statement of work.

## Card cost

Use genuine **NXP MIFARE DESFire EV2 or EV3** cards. The chip supports cryptographic functions ([NXP DESFire](https://www.nxp.com/products/rfid-nfc/mifare-hf/mifare-desfire%3AMC_53450)), but that alone does not secure the whole service. Store only an opaque patient token on the card; keep clinical details in the protected system.

| Card amount | Planning estimate | Notes |
|---|---:|---|
| Blank-card reference | About ₱174–₱176 each | A Philippine supplier lists a DESFire EV2 2K card at ₱174, but it is sold out. A US supplier lists an EV3 2K card at US$2.79, minimum 100; at the BSP 21 Oct 2026 weighted rate of ₱63.057/US$, that is about ₱176 before freight and import costs. |
| Landed and personalized cost | **₱250–₱450 each** | Budget allowance for card, printing/encoding, freight/import handling, and a small defect reserve. Obtain a quantity-specific local quote before procurement. |
| Suggested hospital price | **₱350–₱600 each** | Includes personalization and a modest handling/warranty margin. Quote replacement cards on the same schedule. |

Readers, workstations, card printers, and deployment labor are separate. Do not place health information, insurance IDs, or emergency notes directly on the card.

## First quote to test

For a single-site, 60-bed community hospital with one documented HIS interface and 100 personalized cards, a defensible first-year planning quote is:

- Subscription: **₱40,000/month for 12 months** or **₱408,000 prepaid for the year**
- Base setup: **₱150,000**
- One standard integration: **₱350,000–₱900,000**
- 100 cards sold at ₱350–₱600: **₱35,000–₱60,000**
- **Estimated first year: ₱1,015,000–₱1,590,000 with monthly subscription billing**, or **₱943,000–₱1,518,000 with annual prepayment**, excluding VAT, reader equipment, travel, and third-party HIS fees

In later years, the recurring baseline is the subscription; integrations are not charged again unless the hospital changes systems or requests new interface work.

## Market evidence and positioning

- CareClinic publicly lists clinic plans at ₱995/month and ₱1,995/month, with patient and staff limits, modules, and API access. This is a useful local clinic-software anchor, but it is not a direct equivalent to hospital emergency access plus custom integration. [CareClinic pricing](https://www.careclinic.ph/pricing)
- West Visayas State University Medical Center's 2024 bid set a ₱14.7 million budget for a comprehensive HIS, and Quezon City's 2025 HIMS award was ₱25 million. These are whole-system procurements, not direct MedSwift comparables; they show the much broader scope and budget of full HIS programs. [WVMC bid](https://notices.philgeps.gov.ph/GEPS/Tender/PrintableBidNoticeAbstractUI.aspx?refid=11366077) · [Quezon City award](https://quezoncity.gov.ph/public-notice/health-25-it-1393-line-1-supply-delivery-installation-testing-and-commissioning-of-a-hospital-information-management-system-hims-for-quezon-city-hospitals-and-the-implementation-in-the-rosari/)
- A local DESFire EV2 card listing is ₱174, currently sold out. [CCS card listing](https://ccs.com.ph/products/nxp-philips-mifare-desfire-2k-ev2-pvc-card)
- A DESFire EV3 2K card listing is US$2.79 with a 100-card minimum. [ID Zone listing](https://www.idzone.com/mifare-cards.html)
- BSP's 21 October 2026 bulletin gives a USD weighted average of ₱63.057. [BSP exchange rates](https://www.bsp.gov.ph/SitePages/Statistics/exchangerate.aspx)
- The National Privacy Commission describes patient health information as sensitive personal information under the Data Privacy Act. A production deployment needs its privacy, security, access-control, incident-response, and vendor arrangements budgeted before real records are processed. [NPC advisory](https://privacy.gov.ph/wp-content/uploads/2022/01/AONo_2018-056.pdf) · [Data Privacy Act](https://privacy.gov.ph/DATA-PRIVACY-ACT/)

## Assumptions to validate before launch

- The hospital pays for faster access to emergency-critical information and reduced manual lookup; MedSwift has not yet demonstrated time saved, avoided duplicate tests, or improved outcomes. Measure those in a pilot before using value-based claims.
- The tier ranges are estimates because a directly comparable MedSwift product does not publish Philippine pricing. Interview hospital administrators, emergency-department leads, IT/HIS teams, and procurement officers; test the proposed ranges and ask which scope they would remove at each price.
- Card landed cost and integration effort vary materially by quantity, vendor, network, data quality, and legacy-system access. Get written supplier and HIS-vendor quotes before a fixed offer.
- The prototype's browser localStorage is not suitable for production medical records. Do not sell or deploy the production service for real patient use until its security and privacy design is implemented and reviewed.

## Pricing test

Run a paid, single-emergency-department pilot and measure record-retrieval time, successful lookups, staff adoption, and interface uptime. Use the pilot to compare the community tier's low, midpoint, and high annual prices with hospital administrators and IT/procurement leads. Convert only after the hospital accepts the security and integration scope; crediting the pilot fee against year one can reduce purchase friction without setting a low permanent subscription price.
