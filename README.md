# PowerStation

PowerStation is software for energy traders, schedulers and originators in the North American wholesale power markets. This plugin connects Antigravity to the PowerStation MCP server, so the agent answers from live PowerStation data, as you and within your own PowerStation permissions.

## What you can ask

- **Transmission (OASIS):** search transmission service requests across about 60 providers, read one request, list your own requests and long-term book, check posted available capacity, find capacity into a delivery point, list posted paths and offerings. With the right permission and your explicit request: reserve, confirm or withdraw a transmission request.
- **Trans Hub:** list your triggers; turn a trigger on or off.
- **Power prices:** hourly day-ahead and real-time LMPs for PJM, MISO, SPP, ERCOT, CAISO, NYISO, ISO-NE and IESO interties, or their daily and monthly averages.
- **Deal Rizz (read only):** search and read your company's deals, audit book hierarchies, search schedules and e-tags.
- **Origination:** public FERC Electric Quarterly Report data (organizations, contracts, transaction and capacity price summaries), buyers at a delivery point, new players in a region, and public RFPs.
- **Support:** raise a PowerStation support ticket from the chat.

## Before you start

- You need a PowerStation account. Sign up at https://www.powerstationplatform.com.
- Some tools are free with an account. Others need a PowerStation subscription (Pro Trader or Enterprise) or a product permission. A tool your account cannot use returns a short "access required" message.

## Sign-in

The first time a tool runs, Antigravity opens the PowerStation sign-in page. Sign in with your own PowerStation account. Antigravity registers itself with PowerStation (OAuth 2.1 with PKCE); there is no key to copy and no shared account.

## Safety

Tools that change data are marked, so the agent asks before it acts. A transmission reservation is a real market action on OASIS; the agent previews it and repeats the details back before it submits. Read-only tools never change anything.

## Privacy and support

- Privacy policy: https://www.termsfeed.com/live/f1ac739e-1c87-4c6c-b87f-88f99e969b7c
- Support: support@powersysops.com, or ask the agent to raise a support ticket.
