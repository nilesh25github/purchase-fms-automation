# Purchase FMS | From indent to inventory

**[Email me](mailto:nileshenh@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nilesh-s-94b448200) · [Download résumé](https://github.com/nilesh25github/nilesh25github/raw/refs/heads/main/Nilesh-Sharma-Resume.pdf)**

**Nilesh Sharma · Google Apps Script · Business automation**

I designed this workflow to answer three questions across purchasing, quality and warehouse teams. What is still due from the vendor? What failed inspection? What can enter stock?

## Watch the 63-second walkthrough

**No login needed.** See how a sample order moves from a purchase request to inspection and inventory. The video is silent and includes on-screen explanations.

https://github.com/user-attachments/assets/0322dfc4-b196-481a-b58b-185d3158bdd3

[Download the MP4](https://github.com/nilesh25github/purchase-fms-automation/raw/refs/heads/main/walkthrough.mp4)

## 1. Purchase dashboard

Compare purchase requests, orders, receipts and pending approvals before reviewing individual orders.

![Purchase dashboard](01.jpg)

## 2. Raise an indent

Start a request with a delivery location. Add the materials and quantities the team needs.

![Raise an indent](02.jpg)

## 3. Create a purchase order

Choose a vendor and review pending indents. The form also supports additional material lines.

![Create a purchase order](03.jpg)

## 4. Follow up with suppliers

Filter the queue to compare planned dates, pending quantities and follow-up status.

![Follow up with suppliers](04.jpg)

## 5. Receive materials at the gate

Select a vendor to find pending orders. In our example, 92 of 100 ordered units arrive.

![Receive materials at the gate](05.jpg)

## 6. Check quality by lot

Inspect each lot. If six units fail inspection, only 86 of the 92 received units are ready for stock.

![Check quality by lot](06.jpg)

## 7. Prepare a vendor return

Separate the six rejected units from the eight still due. Review the return queue for the rejected material.

![Prepare a vendor return](07.jpg)

## 8. Review debit notes

Accounts checks pending debit notes. A return and an undelivered quantity need separate follow-up.

![Review debit notes](08.jpg)

## 9. Assign shelves and receive stock

After labelling, barcoding and tagging, assign a shelf to the 86 accepted units.

![Assign shelves and receive stock](09.jpg)

## Workflow



```mermaid
flowchart TD
 A[Raise indent] --> B[Create purchase order]
 B --> C[Vendor communication and follow-up]
 C --> D[Gate receipt including partial deliveries]
 D --> E[Check invoice and compare goods with PO]
 E --> F[Record purchase bill]
 F --> G[Allocate lot and check quality]
 G -->|Rejected| H[Prepare return to vendor]
 H --> I[Debit note review]
 G -->|Accepted| J[Label, barcode and tag]
 J --> K[Assign shelf and move into inventory]
```


## Live application

[Open the live Purchase FMS demo](https://script.google.com/macros/s/AKfycbwUvo3YE47GdeThxByeKvy85NsLI5KEYn2Pg5DpsyknjAjyOHvY7L1I0uKux8n6P3IfOA/exec) · Sign-in required · [Request a walkthrough on LinkedIn](https://www.linkedin.com/in/nilesh-s-94b448200)

The quantities in the walkthrough are illustrative. This gallery documents the original application. It contains no production source code.

## Let's connect

Open to full-time, remote and freelance opportunities in analytics, BI and business automation.

**[Email me](mailto:nileshenh@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nilesh-s-94b448200) · [Download résumé](https://github.com/nilesh25github/nilesh25github/raw/refs/heads/main/Nilesh-Sharma-Resume.pdf)**

Email: nileshenh@gmail.com
