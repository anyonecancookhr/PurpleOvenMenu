Purple Oven Website: Quick-Reference Cheat Sheet

Here is a complete summary of where to go and what to change for everyday updates—Google Sheets inventory, menu prices, products, menu images, and basic rules.

1. Updating Google Sheets (Daily Inventory / Sold-Out Items)

You do not need to touch the website code or re-publish the sheet. Changes go live automatically in 1–5 minutes.

To block an item for Auto-Pay on a specific date:

Open your Google Sheet → Inventory tab.

Column A (Date): Double-click to pick the customer's Pick-Up Date from the pop-up calendar.

Column B (Product Name): Choose the item from the dropdown.

Column C (Status): Select Confirm First.

To re-open an item: Change Column C back to Available, or delete the row.

To add a new product to the dropdown: Add its exact name to the Menu List tab (Column A), then in the Inventory tab check Data > Data validation on Column B so the range includes your new row.

2. Updating Prices in index.html

All items and their prices are stored in JavaScript arrays inside the <script> tag of index.html. Open index.html in a code/text editor (Notepad++, VS Code, etc.) and press Ctrl+F (Cmd+F on Mac).

Standard Menu Items

Look for const purpleOvenMenuData = [ (contains Cakes, Bars, Cookies, etc.).

Search for the item name, e.g., "Classic Sans Rival".

Change the number next to price:. Do not add commas or currency symbols:

Correct: { name: "Classic Sans Rival - whole", price: 1300 },

Incorrect: price: "1,300" or price: ₱1300

Assorted Boxes (Base Price)

Inside purpleOvenMenuData, assorted boxes have an extra type attribute:

{ name: "Assorted Little Cakes/Pies - box of 6", price: 1320, type: "assorted_box_6" }


Change price: 1320 to update the base/minimum price of the box.

Items Inside Assorted Dropdowns (Assorted Pools)

The individual items inside the assorted dropdowns get their prices from two lists right above purpleOvenMenuData:

const assortedPool = [...] (For Little Cakes & Pies)

const cookiePool = [...] (For Cookies)

const assortedPool = [
    { name: "Little Carrot Cake", price: 220 }, // Change 220 to your new price
    // ...
];


3. Adding or Hiding a Product in index.html

Hide temporarily: Put // at the very start of the item's line:

// { name: "Merry Cherry Torte - whole", price: 1350 },


Add a new item: Copy an existing line inside the right category in purpleOvenMenuData, paste it below, and change the name and price. (Keep a comma , at the end of every line except the last one in that list).

4. Updating Menu Images ("See Our Menu")

The app displays a gallery of menu images when customers click See Our Menu. Inside function renderMenu() (around line 348), you will see:

const menuFiles = Array.from({ length: 10 }, (_, i) => `PO_Menu-images-${i}.jpg`);


This automatically looks for 10 images named sequentially in the same folder as your website: PO_Menu-images-0.jpg through PO_Menu-images-9.jpg.

Option A (Easiest — Replace the files):

Save your new menu images as .jpg.

Name them exactly PO_Menu-images-0.jpg, PO_Menu-images-1.jpg, etc.

Upload and replace the old files in your web hosting / GitHub folder.

Option B (List custom filenames in the code):
Change the menuFiles line to a manual list (put quotes around each filename and separate them with commas):

const menuFiles = [
    "menu_page1.png",
    "menu_page2.png",
    "promo_banner.jpg"
];


5. Changing Quick Rules in index.html

Daily 2:00 PM Cut-Off: Search for hkTime.getHours() >= 14 (2 places: inside initDatePicker and submitOrder). Change 14 to another 24-hour number (e.g., 15 for 3 PM, 12 for noon).

60-Day Advance Limit: Inside initDatePicker, change + 60 in hkTime.getDate() + 60 to however many days ahead you want to allow.

Restricted Products (Rule 1): Search for RULE 1: RESTRICTED PRODUCTS and add || name.includes("Product Name").

Per-Product Bulk Limits (Rule 2): Search for productAutoConfirmLimits and change the number next to any product name (e.g., "Classic Sans Rival - whole": 3,).

Bank Account Name: Search for Anyone Can Cook Inc to update the BDO account name.

💡 Important Tips for Coding & Updating

Always keep a backup of index.html before making changes. If you accidentally delete a comma , or a bracket }, the menu might stop loading.

No Commas in Prices: JavaScript needs raw numbers for math (e.g., 1200, not 1,200).

Save, Upload & Clear Cache: After editing index.html or images, save and re-upload to GitHub, then hard-refresh your browser (Ctrl+Shift+R on Windows / Cmd+Shift+R on Mac) or open an Incognito window to see the changes immediately.
