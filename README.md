# DRS Closure prototype (BTS closure for LM and FM)

Clickable prototype of the combined DRS Closure flow in Valmo Console, for LM as FM hubs. One page closes the pilot's whole day: LM undelivered shipments, picked up shipments (forward and RVP) and RTO undelivered shipments. It reuses the POD DRS Closure designs (Undelivered Inward Scan, Cash Collected revised model, Enter OTP modal) from the Ops-tech Integration Figma file.

Open `index.html` in a browser. It is one self-contained file and only loads the Figtree font from Google Fonts. Live copy: https://rto-drs-closure-bts.vercel.app/

## Flow

1. Open **POD** in the left pane. The **DRS Closure** tab opens (Live and POD Audit are unchanged).
2. Select a Delivery Executive. The page shows the Lost in field card (Undel, Picked up, RTO Undel), the scan bar, summary cards and the pending table.
3. The scan type dropdown has three values, and the table below follows it:
   - **Scan Undel Shipments**: "Undelivered shipments Inward Scan Pending"
   - **Scan Picked up Shipments** (forward and RVP): "Picked up shipments Inscan Pending", with a Type column
   - **Scan RTO Undel Shipments**: "RTO Undelivered shipments Inward Scan Pending"
4. Scan a waybill (click a waybill number to fill the scan box) or use Mark Lost on a row.
5. When nothing is pending in any of the three lists, the **Cash Collected** modal opens for the LM COD.
6. **Verify OTP** opens **Enter OTP to close DRS**, which shows COD collected and Lost in field for Undel, Picked up and RTO Undel. The button is **Close DRS**.

## Product rules in the prototype

- There is no Undo Lost. Mark Lost asks the captain to confirm first, because it can't be reversed on this page.
- Close DRS stays locked until every shipment in all three lists is inscanned or marked lost. The page also has a Close DRS button in case the modal is dismissed.
- Scanning a waybill under the wrong scan type shows an error asking the user to switch the type.
- COD collected can't be more than the expected cash. A shortfall is allowed and shown before the OTP step.
- In the demo, OTP `000000` shows the wrong-OTP error. Any other 6 digits closes the DRS.

## Assumptions to confirm

- The Cash Collected step stays, because the combined DRS still carries LM COD.
- Summary cards: Delivered, Undelivered, Picked up, RTO Undelivered, Pending, COD Amount to be Collected.

## Links

- Live artifact (private): https://claude.ai/artifact/Y5jkewuLwbGTvUykvUkCft
- Figma reference: Ops-tech Integration, page "POD ✅", section "POD_Final Designs"
