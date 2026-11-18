# Vehicle File

🇩🇪 [Deutsche Version](Fahrzeugakte)

The vehicle file is the digital service book and folder for your car: invoices, inspection reports and other papers in one place, plus expenses, a maintenance plan and a cost overview. You'll find it under **More → Vehicle File**. New since 4.980 (build 1), see [New in the Beta](New-in-the-Beta).

> ⚠️ **Beta:** Not yet tested on the device with real invoices and reports. See [Known Limitations](Known-Limitations).

## Adding your vehicle

Under **Add Vehicle**, enter make, model, engine code, fuel, first registration, licence plate and VIN. Make, model, engine code and year determine the maintenance intervals. Since 4.980 (build 2, beta) you can also add the emission class and emission sticker (for [low-emission zones](Navigation-Guide#on-the-road-by-car-beta)), insurance and your breakdown service number. The file manages **one** vehicle; trips in other people's vehicles are still not counted.

## Filing documents

**Add Document** offers three ways: **Scan Document** (multi-page too), **From Photos** or **Import File** (PDF or image).

**File Document** then opens. The app recognizes the text on the device and categorizes the document automatically:

1. "Recognizing text …"
2. "Apple Intelligence is categorizing the document …" (without Apple Intelligence: "Categorizing document …")
3. **"Analysis complete"** with the result, e.g. *Recognized: Tire invoice · Reifen Muster GmbH · 11/3/2026* – or a notice that nothing clear or no text was recognized.

The app suggests the **type** (invoice, tire invoice, inspection report, registration, insurance, warranty), **title** (garage, test centre) and **date**. Anything you change yourself is no longer overwritten. The recognized text is then searchable in the document list.

## Expenses and costs

The **expense log** records each expense with date, odometer, category, vendor, amount, VAT and line items. For repairs and tires a **warranty** of 24 months is pre-filled.

In a document, **Create Expense from This Document** fills in the expense straight from the receipt: date, garage, odometer, amounts and line items are read – with Apple Intelligence, otherwise via text recognition. Parts and labor are recognized separately; each line item carries its type (parts, labor, other), and subtotals don't count as line items. The category follows the content: wheel change → tires, oil change or inspection → service, HU → inspection, otherwise repair. If a garage invoice includes the main inspection, only the HU/AU fee counts as inspection; the other line items count as repair, service or tires. Everything is only a suggestion; uncertain fields are marked, and nothing is saved until you've checked it.

The **cost overview** shows the total per year, the monthly trend, cost per kilometre and the split by category. Refuelling from the fuel log is included automatically. The **business share** comes from trips with the purpose "Business"; parking and tolls don't count toward total costs. This is not tax advice.

## Maintenance plan

The **maintenance plan** covers oil change, inspection, timing belt, brake fluid, coolant, spark plugs, filters, brakes, HU/AU, tire change and more. Due is whatever comes first – date or kilometres. The date for kilometre-based items is projected from your mileage over recent months.

Intervals are **guide values** and can be overridden at any time; when in doubt, the service book applies. A saved invoice line "oil change" ticks off the oil change automatically. With the **Reminders** switch the app notifies you 30 days before an item is due, after trips when few kilometres remain, and before a warranty ends.

## Taking over from documents

After filing an invoice, tire invoice or inspection report, **Found in this document** opens. For older documents: open the document → **Add to vehicle file**. Everything recognized is preselected; deselect what's wrong. Nothing is saved until you tap **Accept**.

- **Expense:** only if the document doesn't have one yet.
- **Maintenance plan:** completed items from the invoice line items (oil change, brake pads front/rear, brake discs, coolant, wheel change …). An inspection report without significant defects resets the HU.
- **Tires:** size, brand, DOT and season. A set with the same size and season is updated, otherwise a new one is created; a wheel change records it as mounted. If no season is found, the app assumes summer and marks it.
- **Damage history:** inspection defects from the report and repairs from invoices (blue, "Repair") for each component. Open defects on the same component can be marked as fixed when the document is saved as an expense.
- Anything already in the vehicle file is not added again.

## History

- **Damage history:** Inspection defects and repairs per component – automatically from documents (see above) or with **Take Defects from Report**. Defects can be marked as fixed; recurring defects on the same component are highlighted.
- **Tires:** Tire sets with DOT age, tread depth, storage location and kilometres driven. **Mount** records the wheel change. For each wheel (FL, FR, RL, RR) you can take or pick a photo of the sidewall; manufacturer, model, size, DOT week and season are read, and you enter the tread depth per wheel. Differing wheels are marked. The app warns about old tires and low tread, based on the oldest tire and the lowest tread depth.
- **Fault codes:** In the expense form, OBD fault codes can be linked as "fixed by this repair".

## Export

- **Vehicle history (PDF):** vehicle data, maintenance status, workshop history, inspection defects, costs per year and tires – optionally with all receipts. Meant for selling, insurance or warranty claims.
- **Costs as CSV:** in the cost overview, with the business share; uses German Excel formatting (semicolon, decimal comma).

## Recalls (beta)

Under **Due Items → Recalls** the app opens the recall database of the German Federal Motor Transport Authority (KBA) in the browser and copies your VIN to the clipboard first. You record the result yourself; open recalls appear in red in the file. Every three months the app reminds you to check again. The KBA offers no interface, so the app does not check by itself.

## Accident help (beta)

**More → Accident help** (or via Siri) collects what you need after an accident: direct dial for 112, breakdown service (default ADAC) and insurer from the file, your location with address and coordinates, a checklist for securing the scene and an accident report with other party, witnesses and photos – shareable as PDF.

## Widget, Siri and departure coach

- **Next Maintenance** widget for the lock and home screen.
- Siri: "When is my next service due with JourneyPulse" and "What did the car cost this year with JourneyPulse".
- The [departure coach](Navigation-Guide#departure-coach) mentions maintenance due soon.

## Privacy and backup

Documents, text recognition and Apple Intelligence run entirely on the device; nothing is sent to a server. The app's iCloud backup also includes documents, fuel receipt photos and accident report photos. See [Privacy](Privacy).
