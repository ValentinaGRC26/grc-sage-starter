# Week 2: Build Amara's risk register

You already met Amara's bakery in the course. Today you give her risks a money value instead of just a colour. It takes about 45 minutes.

## What you will build

A small risk register in Excel or Google Sheets with about six risks. Each risk shows what it is expected to cost per year, before and after Amara's controls.

## Files in this folder

| File | What it is |
| --- | --- |
| `amara-bakery-context.md` | The facts about the bakery. Read this first |
| `bakery-register-template.xlsx` | Your template, with the formulas already built in |

## Steps

1. **Read the facts (5 min).** Open `amara-bakery-context.md`. It has the numbers you need.
2. **Get the template.** Click `bakery-register-template.xlsx`, then the download icon at the top right of the file page. Open it in Excel. In Google Sheets, use File, then Import.
3. **Study the two worked rows.** R01 and R02 are done for you (grey rows). Read across each one. Ask yourself why each blue number is what it is. Leave them in.
4. **Add four more risks (R03 to R06).** Ideas: card details kept in a spreadsheet, a fake supplier invoice, a stolen laptop, ransomware, the payment provider going down, the loyalty app leaking birthdays. Pick any four, or invent your own.
5. **Fill the blue cells for each one.** Write a risk statement ("Because of ..., ... could happen, leading to ..."), an owner, how often it happens, and a minimum, most likely and maximum loss. Then list the controls and how much they cut frequency and impact.
6. **Check your work.** Column P must say OK on every row you filled. Column N turns Green, Amber or Red.
7. **Answer four questions** in a short README next to your file:
   - Which risk is biggest before controls?
   - Which is biggest after controls?
   - What would you do about any Amber or Red risk?
   - In the course, three of these risks scored 16 (password guessed), 15 (card details in a spreadsheet) and 8 (host down on a Saturday). Do the money figures agree with those scores?
8. **Upload your own copy** to your `grc-portfolio` repo. The Week 2 guide I sent you has the steps.

## Tips for estimating

- Use ranges. You are not predicting, you are being honest about what you do not know.
- Make the minimum and maximum wide enough that you are 90% sure the real loss lands between them.
- Frequency is events per year. 1 means once a year. 0.5 means once every two years. 0.1 means once in ten years.
- If you are stuck on a number, write down why you picked it. The reason matters as much as the number.

## Reminders

- Do your work in your own `grc-portfolio`, not in your fork.
- Fictional data only. See `DATA-RULES.md` at the top of this repo.
