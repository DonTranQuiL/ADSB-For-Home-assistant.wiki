# 🔓 Advanced ADS-B Power User Filters

Are you a hardcore aviation enthusiast? Do you want absolute, surgical control over your API calls? The **Advanced ADS-B Filter** is built specifically for you.

### What is it?
By default, the integration uses simple checkboxes (Commercial, Private, Helicopter) to decide which flights get FlightRadar24 enrichment. 

However, ADS-B transponders broadcast a raw "Emitter Category" (e.g., A1 for Light, A3 for Large, A5 for Heavy). You can instruct SkyRadar Fusion to ignore the simple checkboxes and strictly filter based on these raw codes.

### How to Enable Advanced Mode
1. Go to **Settings > Devices & Services > SkyRadar Fusion** and click **Configure**.
2. Locate the text field named **Advanced ADS-B Filter**.
3. Enter a comma-separated list of categories you want to enrich (e.g., `A3, A5`).
4. Click **Submit**.

*Boom! The simple checkboxes are now bypassed. The integration will only fetch FR24 data for aircraft broadcasting an A3 or A5 category.*

### To Disable
Simply clear the text box and hit Submit. The integration will revert to using the standard checkboxes.