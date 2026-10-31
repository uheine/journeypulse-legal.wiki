# Optional Services

🇩🇪 [Deutsche Version](Optionale-Dienste)

JourneyPulse works without any keys of your own. You can add three more services. Each one needs its own account with the provider and a personal key (API key) that you enter in the app.

| Service | What you get | Cost | Get a key |
|---|---|---|---|
| [Tankerkönig](#tankerkönig-fuel-prices) | Fuel prices, nearby fuel stations, fuel stop suggestions | Free | [Sign up](https://onboarding.tankerkoenig.de) |
| [Open Charge Map](#open-charge-map-charging-stations-abroad) | Charging stations outside Germany too | Free | [Create account](https://openchargemap.org/loginprovider/register) |
| [HERE Traffic](#here-traffic-live-traffic) | Live traffic reports as an additional warning source | Free allowance, paid above it; **payment details required** | [Create account](https://platform.here.com/sign-up) |

Good to know:

- Accounts and terms are directly between you and the provider. JourneyPulse is not involved.
- With every request, the provider receives your key and your location or the requested map area. See [Privacy](Privacy).
- Don't share or publish your key.
- When pasting, make sure no space is copied along with it.
- To switch a service off, simply delete the key from its field in the app.

These instructions reflect the providers' pages as of October 2026. Menus and terms may change there.

## Tankerkönig (fuel prices)

**What it does:** The app pre-fills the current price for a new refuelling, shows [nearby fuel stations](Recording-Trips) with prices and can suggest cheap fuel stops on your route. Without a key, you enter prices by hand. Prices cover fuel stations in Germany.

1. Open the **[Tankerkönig sign-up form](https://onboarding.tankerkoenig.de)** (in German).
2. Enter your first name (*Vorname*), last name (*Nachname*) and email address. Tankerkönig asks for real names.
3. Choose **Smartphone-App** as the category (*Kategorie*). You can enter "JourneyPulse" as the description (*Beschreibung*).
4. Accept the terms of use and privacy policy, then submit the form.
5. Tankerkönig reviews the application by hand and then sends the key **by email**. This can take a while.
6. In JourneyPulse, open **More → Refuel**, go to the **Tankerkönig price lookup** section and paste the key into **API key (optional)**.

**To check:** Open **More → Refuel → Filling stations nearby**. Prices should now appear there.

What you should know:

- People working in the petroleum industry or as its service providers may not sign up.
- If sign-up fails because of maintenance work, try again later.
- Lost your key? On the **[Tankerkönig API page](https://creativecommons.tankerkoenig.de)** you can have it sent again via *API-Key vergessen*. Don't request a second key without talking to Tankerkönig first.
- The provider limits the radius search to 25 km.

## Open Charge Map (charging stations abroad)

**What it does:** For Germany the app uses the charging station register of the Bundesnetzagentur, which you can download without a key. With a key, the app adds Open Charge Map stations to the radius search and also finds charging stations abroad when planning a route.

1. **[Create an Open Charge Map account](https://openchargemap.org/loginprovider/register)**. If you already have one, **[sign in](https://openchargemap.org/profile)**.
2. Choose **my apps** from the profile menu.
3. Choose **Register An Application** and enter a name, for example "JourneyPulse personal".
4. Copy the API key shown.
5. In JourneyPulse, open **Settings → EV & Charging**, go to **Charging station data** and paste the key into **OpenChargeMap API key (optional)**.

**To check:** Open **More → Refuel → Charging stations nearby**. Entries from Open Charge Map should now appear there too.

The information comes from the community or is imported from other providers. From 4.971 (build 2), a station's detail view names the provider and license under "Data source". The app doesn't show yet whether a station is free or occupied. More in Open Charge Map's **[API documentation](https://openchargemap.org/develop/api)**.

## HERE Traffic (live traffic)

**What it does:** HERE provides live traffic reports as an additional source for your [warnings](Warnings).

> **Read before signing up:** HERE requires payment details for the account. According to HERE, there is no charge within the monthly free allowance, but there is above it. The current allowance is listed in the **[HERE pricing overview](https://platform.here.com/pricing)**. The app does not limit your costs, so keep an eye on your usage in your HERE account. If you'd rather not provide payment details, skip this service: Autobahn GmbH provides roadworks, closures and traffic reports on German federal motorways without a key.

1. **[Create an account on the HERE platform](https://platform.here.com/sign-up)** and enter your billing and payment details there.
2. Open the **[Access Manager](https://platform.here.com/access/apps)**.
3. On the **Apps** tab, choose **Register new app**, enter a name and confirm with **Register**.
4. Select the new app and open the **Credentials** tab.
5. Choose **API Keys → Create API key** and copy the key.
6. In JourneyPulse, open **Settings → Warnings & sounds → Data sources & filters**.
7. Under **Sources**, turn on **HERE Traffic (Live) active** and paste the key into the field below it.

**To check:** The app shows **no error message** if the key is wrong. You simply get no reports from HERE. If they stay away, check the key and whether requests are arriving in your HERE account.

If your key ever falls into the wrong hands, create a new one on the same tab, enter it in the app and delete the old one. More in the **[HERE documentation on API keys](https://docs.here.com/identity-and-access-management/docs/plat-using-apikeys)**.

## What about the other data sources?

Overpass, Unfallatlas and Autobahn GmbH don't need a key. Mobilithek doesn't use a key either, but feed addresses that you have to enter yourself. See [Warnings](Warnings).
