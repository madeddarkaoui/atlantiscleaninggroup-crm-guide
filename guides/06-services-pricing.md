# 06 — Services and pricing

[All guides](../README.md) · [Video tutorial](../videos/01-carpet-cleaning.mp4)

The administrator manages the catalog used by internal and website bookings. Published revisions determine the actual available options and prices.

## 1. Select or add a service

1. Open **Services & Pricing**. Search the left-hand catalog and select a service to open its workspace.
2. To add a service, choose **Add service**, enter the customer-facing name and select **Create service**. The CRM generates its stable code.
3. To change the name or manual-review policy, expand **Service settings** and save. Existing codes remain fixed.
4. To archive or restore services, use the status filter and the catalog checkboxes, then choose **Archive selected** or **Restore selected**. Existing quotes retain their history.

![Service catalog and Items & Pricing tab](../images/01-catalog.png)

Use the panel icon at the top of the Service catalog to collapse it while editing. Select **Show service catalog** to reopen it. The main navigation can also be collapsed independently using the icon beside the logo. Your selected service and draft remain available.

![Pricing workspace with both panels collapsed](../images/34-expanded-workspace.png)

[Watch the workspace and draft deletion tutorial](../videos/07-workspace-and-draft-deletion.mp4)

## 2. Edit a draft

The published item table appears immediately when a configuration exists. Choose **Edit published options in a draft** or **Create booking options** to make changes. Choose **Edit as new draft** to revise a previously saved draft. The six tabs organize the configuration.

| Tab | Purpose |
|---|---|
| Overview | Customer-facing category and service minimum |
| Sub-services | Optional service types such as Residential and Commercial |
| Items & Pricing | Booking units, item prices, durations and area packages |
| Add-ons | Applicable treatments and their pricing |
| Questions | Customer questions, required answers and conditions |
| Settings | Website visibility, published option requirements and confirmation policy |

Keep automatic confirmation disabled until the owner approves both durations and scheduling policies.

## 3. Sub-services and booking items

1. In **Sub-services**, choose **Add sub-service**. Enter a name, optional description, active status and approved minimum. Enable phone review for a bespoke commercial quote. Save the entry to the draft.
2. Go to **Items & Pricing** and select the booking scope, such as Residential. Choose direct service options for services without sub-services.
3. Choose **Add booking item** or **Edit** beside an existing item. The focused editor allows you to set the name, booking unit, price or phone quote, duration and active status. The stable code is generated for new entries and preserved when editing an existing entry.
4. Open **Advanced settings** for stable codes, quantity limits, area weights, exclusive groups and size presets. Click **Save to draft**. Use the three-dot menu beside Edit to reorder or remove entries.

![Sub-services table](../images/19-subservices.png)

![Booking item editor](../images/02-item.png)

![Advanced settings](../images/24-advanced-settings.png)

### Pricing rules

- Choose **Price per unit** and enter approved dollars, including decimals such as 22.10. Choose **Phone quote** when the price is unknown.
- For carpet items with an area weight, the shared area package controls their price. Expand **Area package pricing (optional)** to edit the approved tiers and additional area amount. A large room may count as two areas where configured. Separately priced items such as hallways use their own price.
- Set minutes and duration basis only when approved. Unknown durations require scheduling review.
- Square-foot items accept size presets and customer measurements. Presets are expressed in feet.
- Do not publish training prices. All figures in the accompanying recordings use isolated test data.

## 4. Treatments and questions

In **Add-ons**, choose the scope, add an entry and configure its name, pricing method, approved amount and applicable items. Leave pricing manual when the quote requires a phone call. Required treatments should only be used when the business actually requires them.

![Add-ons table](../images/20-addons.png)

In **Questions**, choose the scope, add an entry, choose its response type and specify whether an answer is required. Single and multiple choice questions support answer options. A question can appear only when a selected item applies.

![Questions tab](../images/21-questions.png)

![Question action menu](../images/25-question-actions.png)

## 5. Preview, save and publish

1. Choose **Preview booking** to inspect the draft's customer-facing fields. Estimates in the live booking flow still use published pricing.
2. Use the sticky **Save draft** button to persist the complete revision. Saving a single entry in its editor does not publish the service.
3. To save and publish the current changes, choose **Review & publish**, inspect the confirmation, then **Save and publish**. You can also open Saved drafts and publish an approved saved revision. Test the options in **Customers & Booking** and the public booking page.
4. Correct published configuration by opening a new draft, applying the correction, saving and publishing the approved replacement.
5. To remove an unwanted saved revision, expand **Saved drafts**, choose **Delete draft** and confirm. For simple rates, expand **Legacy pricing · simple rate records**, locate the unpublished rate under **Rate drafts**, and choose **Delete draft**. Published and superseded revisions remain protected.

![Customer-facing draft preview](../images/03-draft-preview.png)

![Sticky draft actions](../images/23-sticky-actions.png)

![Review and publish](../images/26-review-publish.png)

![Saved revision confirmation](../images/11-saved-draft.png)

Expand **Legacy pricing · simple rate records** for services that still use simple rates. Review the service's published booking configuration to determine which pricing applies.


![Legacy pricing disclosure](../images/27-legacy-pricing.png)

When a description contains a dollar amount that differs from its configured unit price, the editor displays a review reminder. Correct the description as part of the draft.

![Description price warning](../images/32-description-warning.png)
