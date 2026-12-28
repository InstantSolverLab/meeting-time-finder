# Meeting Time Finder

Find a fair meeting time across time zones. See everyone's day side by side, get the best times suggested, then copy them or save the meeting to your calendar.

**[Open the tool](https://instantsolverlab.github.io/meeting-time-finder/)**: free, with no account and nothing to install.

Everything runs in your browser. The places, names and times you enter are never uploaded.

## What it does

- **Compares days side by side.** Each person gets a row, lined up hour by hour and coloured by how well it suits them.
- **Suggests the best times.** It lists up to six, looking up to 14 days ahead. If nothing suits everyone, it shows the least disruptive options.
- **Fits real schedules.** Set each person's name, working hours and working days.
- **Handles optional people.** They stay on the chart but don't limit the suggestions.
- **Warns about clock changes.** For a weekly meeting, it shows whose local time will move over the next six months, and when.
- **Shares the result.** Copy everyone's local time, save a calendar file (`.ics`) or print an hour-by-hour table.

## How to use it

1. Open the tool. Your own city is on the top row, with a second city to compare.
2. Type a city, country or short form such as `PST`, then press Enter. You can add up to 20 places.
3. Choose the date and the meeting length.
4. Click **Edit** on a row to change that person's name, hours or working days, or to mark them optional.
5. Pick one of the **Best times**, drag the frame across the chart, or click any hour.
6. Name the meeting, then click **Copy times** or **Save to calendar (.ics)**.

| Colour | Meaning |
| --- | --- |
| Green | Working hours |
| Yellow | Up to two hours outside working hours |
| White | Early or late |
| Grey | Night or a day off |

## Using it offline

Once the page has loaded, you can disconnect and keep using it. Keep the tab open, because refreshing or reopening the web page needs a connection.

For a copy that opens offline any time, do one of these:

- Open the tool and save the page from your browser as **Webpage, HTML only**.
- Download [`index.html`](index.html) from this repository.

Then double-click the saved file to open it in your browser.

## Good to know

- **"Everyone in hours" doesn't count optional people.** Check their row before you send the invitation.
- **The calendar file holds one meeting.** If yours is weekly, set it to repeat in your calendar app.
- **Holidays aren't included.** The tool only knows the working days you set.
- **Time zone rules come from your browser.** Keep it up to date so that recent clock-change rules are included.

## Privacy

The tool has no server, analytics or tracking, and it makes no network requests after the page loads. Your places and settings are remembered in your own browser. **Start over** removes your places, and clearing the site's data in your browser removes everything.

The web version is hosted on GitHub Pages, so GitHub receives the normal request when you open the page, as with any website.

## For developers

The whole tool is one file, `index.html`, written in plain HTML, CSS and JavaScript. It has no dependencies and no build step. To change it, edit the file and open it in a browser.

It has 240 cities built in, plus the other time zones your browser supports. Time calculations use the browser's `Intl` API.

## Feedback

Found a bug, or is a city missing? [Open an issue](https://github.com/instantsolverlab/meeting-time-finder/issues).

## License

[MIT](LICENSE)
