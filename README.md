# Purchase FMS | From indent to inventory

**[Email me](mailto:nileshenh@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nilesh-s-94b448200) · [Download résumé](https://github.com/nilesh25github/nilesh25github/raw/refs/heads/main/Nilesh-Sharma-Resume.pdf)**

**Nilesh Sharma · Google Apps Script · Business automation**

## 🎬 Complete Purchase FMS Demo

Follow a sample order from purchase request through inspection to inventory, with English narration. No app login is required.

https://github.com/user-attachments/assets/8f08d522-6724-480c-b7c1-2b1dff496c4d

[Download the full video demo (MP4, 14:21)](https://github.com/nilesh25github/purchase-fms-automation/raw/refs/heads/main/walkthrough.mp4)

I designed this workflow to answer three questions across purchasing, quality and warehouse teams. What is still due from the vendor? What failed inspection? What can enter stock?

## Purchase process flow

```mermaid
flowchart TD
 A[Raise an indent] --> B[Create a purchase order]
 B --> C[Confirm delivery with the supplier]
 C --> D[Record goods received at the gate]
 D -->|Balance still due| C
 D -->|Delivered units| E[Check invoice and match goods to order]
 E --> F[Record the bill and allocate a lot]
 F --> G{Quality inspection}
 G -->|Accepted| H[Label, barcode and tag]
 H --> I[Assign a shelf and update inventory]
 G -->|Rejected| J[Prepare a vendor return]
 J --> K[Review the debit note]
 style G fill:#fff1ca,stroke:#ae7712,color:#352308
 style I fill:#daf4e7,stroke:#217449,color:#103e29
 style K fill:#ffe5eb,stroke:#953454,color:#551531
```



## Application screenshots

Click any screenshot to open the full-size view.

### 1. Purchase dashboard

Compare requests, purchase orders, receipts and pending approvals. The chart shows the value of orders by vendor.

[![Purchase dashboard with Purchase FMS navigation](fms-1.png)](fms-1.png)

### 2. Raise an indent

Choose a delivery location, enter the material and quantity, then assign the next step.

[![Raise an indent with Purchase FMS navigation](fms-2.png)](fms-2.png)

### 3. Create a purchase order

Select a vendor and review pending indents, rates and taxes before issuing the order.

[![Create a purchase order with Purchase FMS navigation](fms-3.png)](fms-3.png)

### 4. Follow up with suppliers

Compare promised delivery dates with outstanding quantities and prioritize overdue orders.

[![Follow up with suppliers with Purchase FMS navigation](fms-4.png)](fms-4.png)

### 5. Receive materials at the gate

Record how many units arrived against each order. If 50 of 250 units arrive, the supplier still owes 200.

[![Receive materials at the gate with Purchase FMS navigation](fms-5.png)](fms-5.png)

### 6. Check quality by lot

Record rejected units and the reason for rejection. In a sample lot of 100, rejecting 10 leaves 90 for inventory.

[![Check quality by lot with Purchase FMS navigation](fms-6.png)](fms-6.png)

### 7. Prepare a vendor return

Filter by vendor to find rejected goods awaiting return. This vendor has no pending returns.

[![Prepare a vendor return with Purchase FMS navigation](fms-7.png)](fms-7.png)

### 8. Review debit notes

Accounts can review rejected quantities and see which debit notes are overdue.

[![Review debit notes with Purchase FMS navigation](fms-8.png)](fms-8.png)

### 9. Assign shelves and receive stock

The warehouse team assigns accepted goods to a shelf. The completed view shows who handled the batch and when.

[![Assign shelves and receive stock with Purchase FMS navigation](fms-9.png)](fms-9.png)

## Live application

[Open the live Purchase FMS demo](https://script.google.com/macros/s/AKfycbwUvo3YE47GdeThxByeKvy85NsLI5KEYn2Pg5DpsyknjAjyOHvY7L1I0uKux8n6P3IfOA/exec) · Sign-in required · [Request a walkthrough on LinkedIn](https://www.linkedin.com/in/nilesh-s-94b448200)

The quantities in the walkthrough are illustrative. This gallery documents the original application. It contains no production source code.

## Let's connect

Open to full-time, remote and freelance opportunities in analytics, BI and business automation.

**[Email me](mailto:nileshenh@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nilesh-s-94b448200) · [Download résumé](https://github.com/nilesh25github/nilesh25github/raw/refs/heads/main/Nilesh-Sharma-Resume.pdf)**

Email: nileshenh@gmail.com
