# Trade-Screener
STOCK RISK SCREENER

WHAT IT DOES
Scores about 1,800 US companies for seven warning signs and opens a searchable report in your browser.
It shows where risk has been higher or lower. It does not say what to buy or sell.

FIRST TIME
1. Install Python 3.9 or later from python.org. On Windows, tick "Add python.exe to PATH".
2. Unzip this folder somewhere with at least 4 GB free.
3. Windows: double-click run_windows.bat
   Mac: right-click run_mac.command, choose Open. If it says a certificate failed, open
   Applications, then the Python folder, and double-click "Install Certificates.command".
4. Type a contact email when asked. The SEC (the US regulator) requires one for downloads.
   It is sent only to sec.gov and saved in settings.txt, where you can change it.

The first run downloads about 1.4 GB. Later runs only download what has changed.

WHAT YOU GET, IN THE OUTPUT FOLDER
report.html     the searchable report. Click a company to see its figures and source documents.
results.csv     the same results with every figure. Opens in Excel.
history         one dated copy per run. The report marks companies whose result changed since the last run.

OPTIONS (from a command window)
python screener.py --offline      reuse the last download, takes about a minute
python screener.py --min 1000     only companies worth US$1bn or more

WHEN TO RUN IT
March is the most useful month, because most companies file annual reports in February and March.
Once a quarter is enough for the rest of the year.

THE RULES
2 points each: using up cash after capital spending; share count up more than 5% in a year;
               operating profit under 1.5 times interest; price swings in the top fifth for its size.
1 point each:  gross margin down 3 points or more in two years; gross profit to assets in the bottom
               fifth of its industry; 12-month price change in the bottom fifth for its size.
0 points = low risk. 1 to 5 = middle. 6 or more = avoid. Fewer than 5 workable signs = not scored.
The success rates in the report only apply to these values, so changing them makes the rates wrong.

LIMITS
- Finance companies, property trusts and foreign companies without a US annual report are left out.
- Figures come from the latest annual report and can be up to 15 months old.
- Prices come from SEC records and run about two to five weeks behind.
- The rates come from testing June 2011 to June 2023. The future may differ.

VERSION 1.2 (1 January 2027)
- Company values corrected: reports filed in the wrong units, companies with several share classes,
  and US-traded shares that stand for more than one ordinary share. The scoring rules are unchanged.
- A dropped connection no longer leaves an empty file that breaks later runs.
- Already using an older version? Download stock_screener.zip again and replace screener.py.
