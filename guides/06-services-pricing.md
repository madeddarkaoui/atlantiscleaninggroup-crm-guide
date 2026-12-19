# 06 — Services, sub-services and booking configuration

[All guides](../README.md) · [Video tutorial](../videos/01-carpet-cleaning.mp4)

This workspace controls the published catalog used by the website and the internal booking form. Only administrators should manage these settings.

## Edit a service or add a new one

1. Open **Services & Pricing**.
2. Find the service using the catalog search. Select its name, or click the three dots and **Edit service & pricing**. The editor scrolls into view.
3. Edit the service name and **Always send for manual review** when appropriate, then **Save service**.
4. For a new service choose **Add service**. Enter a unique stable service code (for example carpet-cleaning) and the customer-facing name, then **Create service**.
5. To remove a service from active use, choose **Archive service** or select several records and **Archive selected**. Use the Archived status filter and **Restore service** if needed.

## Choose the booking structure

There are two supported structures. Use direct options if all customers see the same menu, or optional sub-services when the menu differs by service type.

- Carpet Cleaning → rooms, hallway, stairs
- Carpet Cleaning → Residential → rooms, hallway, stairs
- Carpet Cleaning → Commercial → measured carpet area and treatments

## Configure optional sub-services

1. Scroll to **Booking configuration**. Click **Edit published options in a draft** or **Create booking options**.
2. Set **Customer-facing category** (for example Floor cleaning), the approved service minimum if applicable and **Show on the website**.
3. Keep **Automatically confirm when an arrival window is available** unchecked unless the owner has approved automatic confirmation.
4. Under **Sub-services (optional)** choose **Add sub-service**.
5. Enter **Residential** as the customer-facing name and **residential** as the stable code. Keep **Active** checked.
6. If existing direct options are suitable, use **Copy direct booking options** to bring them into the new sub-service.
7. Click **Add sub-service** again to create **Commercial** with code **commercial**. Check **Always validate the price by phone** for a bespoke commercial estimate.
8. Configure each sub-service's own items, treatments and questions. If a sub-service has no active items, it can use a flat price and job duration or be quoted by phone. Its minimum is optional.

![Residential sub-service editor](../images/01-residential.jpeg)

![Commercial sub-service with phone validation](../images/02-commercial.jpeg)

## Add booking items

Under **Service items and variations**, click **Add booking item**. Use a meaningful name and stable unique code containing lowercase letters, numbers and hyphens.

| Field | What to enter |
|---|---|
| Customer-facing name | Standard carpeted room, hallway, stair step, dining chair |
| Stable code | standard-room, hallway, stair-step, dining-chair |
| Description | Clarify what is included in this item |
| Booking unit | Item, Room, Stair step or Square foot |
| Exclusive group | Optional. Assign the same group, such as stairs, to alternative ways of booking the same item |
| Duration basis | Per billable unit or Fixed for this item selection |
| Unit price ($) | Actual approved amount in dollars per selected unit; leave blank for telephone quote |
| Minutes per unit / selection | Actual work duration according to the duration basis |
| Minimum / maximum quantity | Allowed customer quantity or area bounds |
| Size presets | For square-foot items, optional reusable dimensions in feet |

![Booking item configuration](../images/03-booking-item.jpeg)

Example — use a Room booking unit to charge per carpeted room. Use Square foot for a rug or measured floor area. For an actual price of $22.10, enter 22.10 in the unit price field. The gray placeholder 22.10 in an empty field is only an example; it is not a saved price. Enter a realistic maximum area for square-foot options. Keep manual price or duration blank when unknown.

## Add treatments

1. Under **Add-ons and treatments**, click **Add entry**.
2. Enter the customer name and stable code, such as Pet odor removal and pet-odor-removal.
3. Check Active only for treatments the company offers.
4. Select the pricing method — fixed, per item, per room, per square foot, or manual.
5. Enter approved dollars, minutes and permitted quantities if applicable. With manual or blank price, arrange a phone quote.
6. Select the applicable items. When none are selected, the treatment applies to all. Check **Required when applicable** only for a mandatory treatment.

## Booking questions

1. Under **Booking questions**, click **Add entry**.
2. Enter the question and stable code (for example Do you have pets? and pets).
3. Choose the response type — Yes / No, text, number, single choice or multiple choice.
4. Add answer options for single or multiple choice.
5. Choose **Show only when this item is selected** or Always, and set **Required answer** if appropriate.

Use **Move up**, **Move down** and **Remove** to organize entries. Keep codes stable after publication so existing quotes can still refer to their saved configuration.

## Save and publish

1. Review visibility, real prices, quantities, minutes, treatments and questions.
2. Click **Save draft**. A stored draft does not change customer options yet.
3. To change a saved draft, choose **Edit as new draft**. Select **Publish** on the correct revision when approved.
4. Open the [website booking page](https://atlantiscleaninggroup.com/booking/) and enter a valid ZIP. Verify the service, available sub-services, displayed item choices, treatments and estimate. Also test **Customers & Booking**.
5. If a correction is needed, edit the published configuration in a new draft, save and publish the corrected revision.

## Existing simple rate

The **Published rate** and **Rate drafts** panels manage the existing basic pricing unit and minimum charge, where used. Enter actual dollar values in **Unit rate ($)** and **Minimum charge ($)**, click **Save rate draft**, then **Publish rate** after approval. Review the separate booking configuration when a service has item-level options.

Do not change production prices for training. Use draft edits or a staging system.
