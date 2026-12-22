# Wealthsimple CSV Exporter

![Version](https://img.shields.io/badge/version-0.4.0-green.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

A simple bookmarklet to export your Wealthsimple transaction history to CSV format, compatible with budgeting tools like YNAB, Excel, and Google Sheets. Works with any Wealthsimple account.

## Features

- **One-Click Export**: Export transactions directly from your Wealthsimple activity page
- **CSV Format**: Date, Payee, Amount columns in a clean CSV format
- **YNAB-Compatible**: Dates formatted as YYYY-MM-DD for easy import
- **Smart Date Handling**: Automatically converts "Today", "Yesterday", and relative dates
- **Skips Pending**: Only exports completed transactions
- **Clean Currency Parsing**: Handles various negative sign symbols (−, –, —)
- **Keeps Repeat Purchases**: Identical transactions on the same day are each exported
- **Privacy-Friendly**: Runs entirely in your browser—no data sent anywhere

## Installation

1. **Show your bookmarks bar** if it's hidden:
   - Chrome/Edge: Press `Ctrl+Shift+B` (Windows) or `Cmd+Shift+B` (Mac)
   - Firefox: Press `Ctrl+Shift+B` (Windows) or `Cmd+Shift+B` (Mac)
   - Safari: `View` → `Show Favorites Bar`

2. **Select the below link and drag in to your bookmarks bar:**


```
javascript:(()%20%3D%3E%20%7B%0A%09%2F*%0A%09%20*%20Wealthsimple%20Transaction%20Export%20Bookmarklet%0A%09%20*%20Version%3A%200.4.0%0A%09%20*%20Features%3A%0A%09%20*%20-%20Exports%20to%20CSV%20(Date%2C%20Payee%2C%20Amount)%0A%09%20*%20-%20Formats%20Date%20as%20YYYY-MM-DD%20(compatible%20with%20YNAB%2FExcel)%0A%09%20*%20-%20Skips%20%22Pending%22%20transactions%0A%09%20*%20-%20Handles%20%22Today%22%2F%22Yesterday%22%20and%20standard%20dates%0A%09%20*%20-%20Parses%20transaction%20rows%20directly%20from%20innerText%20(robust%20to%20DOM%20changes)%0A%09%20*%20-%20Preserves%20distinct%20transactions%20even%20when%20their%20date%2C%20payee%2C%20and%20amount%20match%0A%09%20*%2F%0A%0A%09function%20cleanAmount(str)%20%7B%0A%09%09%2F%2F%20Normalize%20various%20minus%2Fdash%20characters%2C%20remove%20commas%2C%20strip%20non-numeric%0A%09%09return%20parseFloat(%0A%09%09%09str%0A%09%09%09%09.replace(%2F%5B%E2%88%92%5Cu2212%5Cu2013%5Cu2014%5D%2Fg%2C%20%22-%22)%0A%09%09%09%09.replace(%2F%2C%2Fg%2C%20%22%22)%0A%09%09%09%09.replace(%2F%5B%5E%5Cd.-%5D%2Fg%2C%20%22%22)%2C%0A%09%09)%3B%0A%09%7D%0A%0A%09function%20formatDate(dateStr)%20%7B%0A%09%09const%20today%20%3D%20new%20Date()%3B%0A%09%09let%20date%3B%0A%09%09if%20(dateStr%20%3D%3D%3D%20%22Today%22)%20%7B%0A%09%09%09date%20%3D%20today%3B%0A%09%09%7D%20else%20if%20(dateStr%20%3D%3D%3D%20%22Yesterday%22)%20%7B%0A%09%09%09date%20%3D%20new%20Date(today)%3B%0A%09%09%09date.setDate(today.getDate()%20-%201)%3B%0A%09%09%7D%20else%20%7B%0A%09%09%09date%20%3D%20new%20Date(dateStr)%3B%0A%09%09%09if%20(!%2F%5Cd%7B4%7D%2F.test(dateStr))%20%7B%0A%09%09%09%09date.setFullYear(today.getFullYear())%3B%0A%09%09%09%09%2F%2F%20Activity%20is%20never%20in%20the%20future%2C%20so%20a%20later%20date%20is%20from%20last%20year.%0A%09%09%09%09if%20(date%20%3E%20today)%20date.setFullYear(today.getFullYear()%20-%201)%3B%0A%09%09%09%7D%0A%09%09%7D%0A%09%09const%20year%20%3D%20date.getFullYear()%3B%0A%09%09const%20month%20%3D%20String(date.getMonth()%20%2B%201).padStart(2%2C%20%220%22)%3B%0A%09%09const%20day%20%3D%20String(date.getDate()).padStart(2%2C%20%220%22)%3B%0A%09%09return%20%60%24%7Byear%7D-%24%7Bmonth%7D-%24%7Bday%7D%60%3B%0A%09%7D%0A%0A%09%2F%2F%20Transaction%20buttons%20contain%20the%20payee%20and%20amount%20together%20on%20both%20the%0A%09%2F%2F%20activity%20and%20account-details%20pages%2C%20without%20matching%20nested%20amount%20text.%0A%09const%20candidates%20%3D%20%5B...document.querySelectorAll(%22button%22)%5D.filter(%0A%09%09(el)%20%3D%3E%0A%09%09%09el.innerText%20%26%26%0A%09%09%09el.innerText.includes(%22CAD%22)%20%26%26%0A%09%09%09el.innerText.includes(%22%24%22)%20%26%26%0A%09%09%09!el.innerText.includes(%22Pending%22)%2C%0A%09)%3B%0A%0A%09%2F%2F%20Matches%20date%20headers%20like%20%22Today%22%2C%20%22Yesterday%22%2C%20or%20%22August%2028%2C%202026%22%0A%09%2F%2F%20Month%20names%20are%20spelled%20out%20so%20payees%20like%20%22Pizza%2073%22%20are%20not%20taken%20for%20dates.%0A%09const%20headingRegex%20%3D%0A%09%09%2F%5E(Today%7CYesterday%7C(January%7CFebruary%7CMarch%7CApril%7CMay%7CJune%7CJuly%7CAugust%7CSeptember%7COctober%7CNovember%7CDecember)%20%5Cd%7B1%2C2%7D(%2C%20%5Cd%7B4%7D)%3F)%24%2F%3B%0A%0A%09const%20rows%20%3D%20%5B%5D%3B%0A%0A%09function%20findDateForElement(el)%20%7B%0A%09%09let%20node%20%3D%20el%3B%0A%09%09while%20(node)%20%7B%0A%09%09%09%2F%2F%20Check%20previous%20element%20siblings%20first%0A%09%09%09let%20sib%20%3D%20node.previousElementSibling%3B%0A%09%09%09while%20(sib)%20%7B%0A%09%09%09%09const%20h%20%3D%20sib.querySelector(%22h1%2C%20h2%2C%20h3%2C%20h4%2C%20h5%2C%20h6%22)%3B%0A%09%09%09%09const%20text%20%3D%20h%0A%09%09%09%09%09%3F%20h.innerText.trim()%0A%09%09%09%09%09%3A%20sib.innerText%20%26%26%20sib.innerText.trim()%3B%0A%09%09%09%09if%20(text%20%26%26%20headingRegex.test(text))%20return%20formatDate(text)%3B%0A%09%09%09%09sib%20%3D%20sib.previousElementSibling%3B%0A%09%09%09%7D%0A%09%09%09node%20%3D%20node.parentElement%3B%0A%09%09%7D%0A%09%09return%20null%3B%0A%09%7D%0A%0A%09function%20isAmountOnlyLine(s)%20%7B%0A%09%09if%20(!s)%20return%20false%3B%0A%09%09s%20%3D%20s.trim()%3B%0A%09%09return%20%2F%5E%5B-%2B%E2%88%92%E2%80%93%E2%80%94%E2%80%95%5D%3F%5Cs*%5C%24%5B%5Cd%2C%5D%2B(%3F%3A%5C.%5Cd%7B1%2C2%7D)%3F%5Cs*CAD%24%2Fi.test(s)%3B%0A%09%7D%0A%0A%09for%20(const%20el%20of%20candidates)%20%7B%0A%09%09const%20currentDate%20%3D%20findDateForElement(el)%3B%0A%09%09if%20(!currentDate)%20continue%3B%0A%0A%09%09const%20text%20%3D%20el.innerText%20%26%26%20el.innerText.trim()%3B%0A%09%09if%20(!text)%20continue%3B%0A%0A%09%09const%20parts%20%3D%20text%0A%09%09%09.split(%2F%5Cn%2B%2F)%0A%09%09%09.map((s)%20%3D%3E%20s.trim())%0A%09%09%09.filter(Boolean)%3B%0A%09%09%2F%2F%20Skip%20elements%20that%20are%20just%20the%20amount%20(they%20cause%20duplicate%20rows).%0A%09%09if%20(parts.length%20%3D%3D%3D%201%20%26%26%20isAmountOnlyLine(parts%5B0%5D))%20continue%3B%0A%0A%09%09const%20payee%20%3D%20parts%5B0%5D%3B%0A%09%09%2F%2F%20If%20the%20first%20line%20is%20itself%20a%20date%20header%2C%20skip%20%E2%80%94%20it's%20not%20a%20transaction%0A%09%09if%20(headingRegex.test(payee)%20%7C%7C%20isAmountOnlyLine(payee))%20continue%3B%0A%09%09const%20amountPart%20%3D%20parts.find(isAmountOnlyLine)%3B%0A%09%09if%20(!payee%20%7C%7C%20!amountPart)%20continue%3B%0A%0A%09%09const%20amount%20%3D%20cleanAmount(amountPart)%3B%0A%09%09if%20(Number.isNaN(amount))%20continue%3B%0A%0A%09%09rows.push(%0A%09%09%09%5BcurrentDate%2C%20%60%22%24%7Bpayee.replace(%2F%22%2Fg%2C%20'%22%22')%7D%22%60%2C%20amount%5D.join(%22%2C%22)%2C%0A%09%09)%3B%0A%09%7D%0A%0A%09if%20(rows.length%20%3D%3D%3D%200)%20%7B%0A%09%09const%20url%20%3D%20window.location.href%3B%0A%09%09const%20dollarCount%20%3D%20(document.body.innerText.match(%2F%5C%24%2Fg)%20%7C%7C%20%5B%5D).length%3B%0A%09%09let%20msg%20%3D%20%22No%20completed%20transactions%20found.%5Cn%5Cn%22%3B%0A%09%09if%20(!url.includes(%22wealthsimple.com%22))%20%7B%0A%09%09%09msg%20%2B%3D%0A%09%09%09%09%22You%20don't%20appear%20to%20be%20on%20Wealthsimple.%5CnNavigate%20to%20my.wealthsimple.com%2Factivity%20first.%22%3B%0A%09%09%7D%20else%20if%20(dollarCount%20%3D%3D%3D%200)%20%7B%0A%09%09%09msg%20%2B%3D%0A%09%09%09%09%22No%20dollar%20amounts%20found%20on%20page.%5CnMake%20sure%20you're%20on%20the%20Activity%20page.%22%3B%0A%09%09%7D%20else%20%7B%0A%09%09%09msg%20%2B%3D%0A%09%09%09%09%22Tip%3A%20Scroll%20down%20to%20load%20more%20transactions%20before%20clicking.%5Cn%5Cn%22%20%2B%0A%09%09%09%09%22If%20transactions%20are%20visible%20but%20not%20exporting%2C%20please%20report%20at%3A%5Cn%22%20%2B%0A%09%09%09%09%22github.com%2Fdizzlkheinz%2Fwealthsimple-csv-exporter%2Fissues%22%3B%0A%09%09%7D%0A%09%09alert(msg)%3B%0A%09%09return%3B%0A%09%7D%0A%0A%09const%20csvContent%20%3D%20%60Date%2CPayee%2CAmount%5Cn%24%7Brows.join(%22%5Cn%22)%7D%60%3B%0A%09const%20blob%20%3D%20new%20Blob(%5BcsvContent%5D%2C%20%7B%20type%3A%20%22text%2Fcsv%3Bcharset%3Dutf-8%3B%22%20%7D)%3B%0A%09const%20url%20%3D%20URL.createObjectURL(blob)%3B%0A%09const%20link%20%3D%20document.createElement(%22a%22)%3B%0A%09link.href%20%3D%20url%3B%0A%09link.download%20%3D%20%22wealthsimple_activity.csv%22%3B%0A%09document.body.appendChild(link)%3B%0A%09link.click()%3B%0A%09document.body.removeChild(link)%3B%0A%09URL.revokeObjectURL(url)%3B%0A%7D)()%3B
```
3. **Name it**: You might want to call it `WS Export CSV`

## Usage

1. Log in to [Wealthsimple](https://my.wealthsimple.com/)
2. Navigate to your Activity/Transactions page
3. Filter your accounts as needed using Wealthsimple's built-in filters
4. **Important**: Scroll down to load all the transactions you want to export (Wealthsimple loads them dynamically)
5. Click the bookmarklet in your bookmarks bar
6. A CSV file will automatically download

## CSV Output Format

The exported CSV contains three columns:

```csv
Date,Payee,Amount
2025-11-22,"Starbucks",-5.67
2025-11-21,"Direct Deposit - Employer",2500.00
2025-11-20,"Transfer to Savings",-500.00
```

- **Date**: YYYY-MM-DD format (sorts correctly in Excel/Sheets)
- **Payee**: Transaction description (quoted for CSV safety)
- **Amount**: Positive for income, negative for expenses

## Privacy & Security

- All code runs entirely in your browser
- No data is sent to any external server
- The bookmarklet only reads visible transaction data
- Source code is fully visible in `wealthsimple_csv_export_readable.js`

## Changelog

### 0.4.0

- **Fixed**: Read transactions from the current activity feed and from account-details pages, including feeds that group transactions by date. Thanks to [@ChrisCScott](https://github.com/ChrisCScott).
- **Fixed**: Transactions with the same date, payee and amount are all exported. Earlier versions kept only the first.
- **Fixed**: Dates shown without a year are no longer placed in the future when exporting in a new year.

### 0.3.0

- **Fixed**: Rebuilt the scraper for Wealthsimple's latest activity-feed redesign. Date headers are no longer `<h2>` tags (the only remaining `<h2>` is "Filters"), which broke the previous version with a "Could not find activity feed" error. The feed is now located structurally — the element with the most `$… CAD` transaction rows — instead of by tag name or CSS class, so it should survive future markup redesigns.
- **Changed**: Migrated the Biome config to the v2 schema (the stale config had stopped the linter from running) and formatted `package.json`.

### 0.2.0

- **Fixed**: Updated the bookmarklet for an earlier site redesign — date headers and transactions became flat sibling elements, so parsing now reads transaction data directly from `innerText`.

### 0.1.0

- Initial release: one-click CSV export of activity (Date, Payee, Amount), `YYYY-MM-DD` dates, skips pending transactions, and normalizes negative-sign symbols.

## Contributing

Found a bug or have a feature request? Open an issue or submit a pull request!

## License

MIT License - feel free to use, modify, and share!

## Disclaimer

This is an unofficial tool and is not affiliated with Wealthsimple. Use at your own risk. Always verify exported data for accuracy.
