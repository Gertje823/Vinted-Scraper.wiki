## Chrome
1. Open Chrome and log into your Vinted account
2. Pres f12 to open the Chrome DevTools
3. Go to the Application tab
4. Click on Cookies in the left sidebar and select `https://www.vinted.com` 
5. Find the `_vinted_fr_session` cookie and copy the Value field
6. Now you can run the script `python scraper.py -p -u <YOUR_USERID> -s '<YOUR_VINTED_SESSION_COOKIE>'` 