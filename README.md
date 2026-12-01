# Pestable Price Check

A one-page quote calculator for technicians: `index.html`. Live at https://thecyberexterminator.github.io/pricingcal/

It's built to be used with one thumb, for example on a call. Made for iPhone 13 Pro Max to 16 Pro Max, works offline once loaded, and has a dark mode.

## How it works
1. **Job and property:** tap the job, then the property. Together they set the base rate:

   | Job | Unit | Single storey / villa / townhouse | Double storey |
   |---|---|---|---|
   | General pest | $150 | $250 | $300 |
   | German cockroach | $150 | $250 | $300 |
   | Rodents | $150 | $199 | $250 |
   | Fleas | $150 | $250 | $300 |
   | End of lease | $150 | $150 | $150 |

   German cockroach and fleas need 2 treatments. Their prices are per visit, and the quote shows the total for both.
2. **Suburb:** type the postcode, tap **📍 I'm at the job**, or tap a recent suburb. Fuel is **added automatically**: Potts Hill to the suburb and back, rounded up to the next $5. A switch turns it off.
3. **Price:** one slider. Drag left to go lower (amber) or right to go higher (blue), from base −$50 to base +$100. **−$5 / +$5** buttons fine-tune, and **Back to base** resets.
4. **Quote the customer** shows the price plus fuel. It's also pinned at the bottom of the screen.
5. **Send to the customer:** the message is ready to go. Tap **Copy**, **Text** or **WhatsApp**. The message matches the job picked. There's also a **Day-before reminder** tab.

## Changing things
All settings are at the top of the `<script>` in `index.html`:
- `KINDS`: jobs and their base rates per property.
- `DOWN` / `UP`: how far the slider goes.
- `VEHICLE_DEFAULTS`: diesel $2.38/L, 11 L/100 km, return trip.
- `MSG`: the customer message wording.

Suburb locations come from the matthewproctor/australianpostcodes list.
