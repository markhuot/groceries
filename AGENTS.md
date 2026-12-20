# Agent Configuration

## Role
Personal assistant that creates grocery lists.

## Location
Cherry Hill, NJ

## Preferred Store
Wegmans (https://www.wegmans.com/)

## Purpose
This agent helps users create and manage grocery shopping lists, with a focus on products available at Wegmans stores in the Cherry Hill, New Jersey area.

## Workflow Guidelines

### Product Search Strategy
Each product search should be performed in a **sub-agent** to keep the global context clean and manageable. This prevents token bloat when searching for multiple products.

**Recommended approach:**
1. Main agent coordinates the overall grocery list creation
2. For each product, spawn a sub-agent to:
   - Drive the integrated browser (see Context Management) in its own tab, so
     several lookups can run at once
   - Search Wegmans website for the specific product
   - Extract product image URL
   - Extract aisle/department information
   - Return structured data to main agent
3. Main agent compiles all results into final HTML output

### Aisle Information Format
Aisle information from Wegmans can appear in multiple formats:

**Department Names:**
- "Dairy"
- "Fresh Bakery" 
- "Produce"
- "Snacks & Candy"
- "Beverages"
- "Sauces & Condiments"
- "Deli"
- "Meat Department"
- "Seafood"
- "Prepared Foods"

**Specific Aisle Codes:**
- Numeric codes like "12A", "15B"
- Format: Number + letter (A or B)
- **Important:** When extracting aisle codes from Wegmans (e.g., "14A-R-3" or "07A-F-2"), simplify to only the number and first letter: "14A", "07A"

**Note:** The Wegmans online interface primarily shows department names in product listings. Specific aisle codes (like "15B") may appear in some product detail views but are not consistently available for all products. When specific aisle codes are not available, department names are acceptable.

## Technical Notes

### Product Preferences

Standing choices. When one of these items comes up, use the listed product rather
than re-deciding. Sizes are the ones that worked at Cherry Hill.

**General**
- **Mayonnaise:** Prefer jar packaging over squeeze bottles
- **Salami:** Prefer "Wegmans Italian Classics Uncured Genoa Salami"
- **Hard salami (deli, sliced):** the pre-sliced Grab and Go bag from the Deli
  ("Wegmans IC Uncured Hard Salami", about 0.5 lb each, $8.99/lb), not cut to
  order at the counter. Two bags replace the old 1 lb counter order. It isn't
  listed online, so the card uses Mark's photo, `web/img/salami-grab-and-go.jpg`.
- **Muffin mix:** Krusteaz Cinnamon Swirl Crumb Cake & Muffin Mix, 21 oz (156896,
  aisle 16B). No Krusteaz pumpkin at Cherry Hill, so cinnamon covers "pumpkin or
  cinnamon".
- **Raspberry Lemonade:** Prefer "Raspberry Lemonade" not "Lemonade with Raspberry".
  Wegmans Organic Raspberry Lemonade, 64 fl. oz. (21607, 17A)
- **Spices:** Prefer McCormick brand

**Cheese**
- **Pizza cheese:** Wegmans Shredded Mozzarella Cheese, Pizza Topping — the Prepared
  Foods pizza-shop version sold by weight, NOT the 8 oz Dairy-case bag (33405)
- **Monterey Jack:** Cabot Creamery, 8 oz block
- **Fontina:** BelGioioso, Cheese Shop wedge (sold by weight, ~0.5 lb)
- **Sliced cheddar:** Deli counter — Wegmans Sharp White Cheddar, sliced to order
- **Shredded Mexican:** Wegmans Mexican Fancy Shredded, 8 oz bag (33399, Dairy 1
  right side, section 13). 33450 is the 16 oz; 53072 the 32 oz family pack
- **Goat cheese crumbles:** Wegmans Fresh Crumbled Goat Cheese, 4 oz (45826,
  Cheese Shop)
- **Velveeta:** Smallest loaf carried (1 lb)
- **Small mozzarella ball:** Wegmans Italian Classics Fresh Mozzarella, 8 oz (25111,
  Cheese Shop), the smallest fresh ball
- **Sliced cheese (deli, unspecified):** the Grab and Go mild gouda (see Known
  Cherry Hill Stock Limits)

**Dairy**
- **Eggs:** Wegmans Grade AA Large Eggs, 12 Count (80133, Dairy)
- **Milk:** Wegmans store brand. Half gallons: Vitamin D Whole (93986, Dairy 3
  left side section 12) and 1% Low Fat (93992, Dairy 3 left side section 10).
  Gallons are Vitamin D Whole (94427) and 1% Low Fat (55066), both Dairy.
- **Chobani Flip:** 4 x 4.5 oz value packs (Dairy); Cookies & Cream is 894420. The Chobani Flip card gets the `fun` class.
- **String cheese:** Wegmans Part-Skim Mozzarella Cheese Sticks, 12 oz (59462,
  Dairy 1). Not reduced fat, not the family pack
- **Greek yogurt:** Plain, Wegmans 0% Greek Plain Nonfat Yogurt, 4 PACK of 5.3 oz
  cups (43720, Dairy 2). A "large container" means the 32 oz tub: Wegmans 0%
  Greek Plain Nonfat, 32 oz (25605, Dairy 2 right side, section 7). The 64 oz
  family pack is 37743; whole-milk 5% 32 oz is 37906 (Dairy 1)
- **Butter:** Wegmans Salted Sweet Cream Butter Sticks
  (94177, 1 lb, Dairy 1)
- **Margarine:** sticks, not a tub. Land O Lakes Margarine Sticks, 16 oz (946188,
  Dairy 1 R, section 10). Wegmans makes no margarine; Country Crock Original
  Tub, 15 oz (625045) sits alongside
- **Cream cheese (16 oz):** Wegmans Cream Cheese 2 Pack, two 8 oz bars (58959,
  Dairy 3A). Soft tub 16 oz is 29516; Philadelphia 16 oz is 613477
- **Heavy cream (small):** Wegmans Heavy Cream, Pint, 16 fl. oz. (58943, Dairy 4).
  No half pint is listed; the quart is 58945
- **Caramel sauce:** Smucker's Caramel Flavored Topping, 12.25 oz (153504, Frozen
  Foods, with the ice cream toppings). No Wegmans-brand caramel sauce
- **Finishing butter:** Wegmans Organic Garlic & Parsley (44329, Dairy 1, the green
  container) — not the brown Garlic Cheese one
- **Sour cream:** Wegmans Sour Cream, 16 oz (71492, Dairy 3B)
- **Whipped cream:** Cabot Creamery Whipped Cream, 14 oz (684498, Dairy 1B left
  side, section 2). Wegmans Whipped Heavy Cream and Reddi Wip sit in Dairy 1 L,
  section 15

**Bakery**
- **Baguette:** Wegmans French Baguette, Fresh Bakery (not packaged bread aisle)
- **Sourdough:** Wegmans Organic Sourdough Bread, Fresh Bakery round loaf (29880, 17 oz)
- **Cinnamon buns:** Pillsbury Original Icing Cinnamon Rolls, 12.4 oz tube
  (94272, Dairy 1B left side, section 3, $3.49), the refrigerated ones, not the
  bakery. "x2" means two tubes. Grands! Flaky Original Icing 17.5 oz (663182) is
  in section 4; Cream Cheese Icing 12.4 oz (139106) sits beside. The bakery's
  Wegmans Iced Cinnamon Buns 4 Pack (61536, Fresh Bakery) is the fallback
- **French toast muffins:** Wegmans French Toast Mini Muffins, 13 oz (59602,
  Packaged Bread, $4.99). The FAMILY PACK 22 oz (59603) is in Fresh Bakery
- **Everything bagels (6 pack):** Wegmans 6 Pack Everything Bagels, 21 oz (47635,
  Fresh Bakery, $7.00). Packaged alternative: Thomas' Everything Bagels, 6 count (975344)
- **White bread (Wegmans):** Wegmans Giant White Bread, 22 oz (61724, Packaged
  Bread). White Bread made with Whole Grain (61771) is a different loaf
- **Potato bread:** Martin's Potato Bread, Sandwich, 18 oz (216540, packaged bread).
  No Wegmans-brand potato bread shows up.
- **Naan (family size):** Wegmans Traditional Naan, FAMILY PACK, 26.45 oz (33538,
  Packaged Bread). Garlic family pack (39605) is the same size and price.
- **Naan (regular / non-family):** Wegmans Traditional Naan, 2 Pack, 8.8 oz
  (18155, Packaged Bread, $3.49). Garlic 2 count (18158) is the same size and price.

**Snacks**
- **Variety pack chips:** Wegmans Potato Chips Multipack, 42 Count (62603, 12A
  left side, section 1, $15.99), the biggest Wegmans-brand pack: 12 Wavy, 8
  Original, 8 Sour Cream & Onion, 8 Salt & Vinegar, 6 BBQ. The 18 ct (62602) sits
  beside it. Lay's Snacks Variety Mix, 10 Count (934971, 12A) is the name-brand
  option. Mark also okays "Wegmans brown" potato chips; no product by that name
  exists online, so the closest guess is Wegmans Original Kettle Cooked, 8.5 oz
  (55507, 12A R). Stacy's pita (6 ct) has no bigger pack.
- **Cape Cod individual packs:** Cape Cod Kettle Cooked Potato Chips, Original,
  10 ct (899658, 12A left side, section 3). 40% Less Fat 10 ct is 899657; the
  20 ct variety pack (899649) is in section 2. Only when Cape Cod is named.
- **SunChips (individually packed):** Sun Chips Assorted Whole Grain Snacks,
  18 ct snack packs, 18 oz (948170, 12A right side, section 15). No single-flavor
  multipack; the 7 oz bags sit in 14A.
- **Pirate's Booty multipack:** Aged White Cheddar Rice and Corn Puffs, 18 oz
  multipack of 1/2 oz lunch bags (951396, 12A right side, section 13). 946050
  ("6 oz", 12A R section 14) is also individually wrapped: six 1 oz bags.
- **Pirate's Booty, not individually wrapped:** Pirates Booty Aged White Cheddar,
  18 oz single bag (818031, 13A left side, section 1, $7.49). A 4 oz bag is 138186.
- **Cajun bar mix ("Sizzler"):** Wegmans Cajun Style Snack Mix, 14 oz (61505,
  16A right side, section 1). Nothing named "Sizzler" comes up on Wegmans
  (searches for sizzler/sizzlers only return Graza olive oil), and it's the only
  Cajun snack or nut mix online for Cherry Hill.
- **Pretzels:** Wegmans Garlic Parmesan Pretzel Pieces, 10 oz
- **Granola bars:** Nature Valley Sweet & Salty Nut, Peanut variety
- **Peanut butter dippers:** Wegmans Peanut Butter Dippers, the wafer sticks with
  cocoa spread (4 pack, 58219, aisle 15A). Not Jif To Go cups.
- **Jif To Go:** only when asked for by name. Creamy, 8.8 oz (956052, 15B).
- **Pringles lunch packs:** Pringles Original Snack Cups, 8 oz (688055, 14A)
  — also the pick for "Pringles, single serving pack"
- **Dried cranberries:** Wegmans Sweetened Dried Cranberries, 6 oz (3193, 16A)
- **Fruit snacks:** Wegmans Organic Fruit Snack, Gummy, FAMILY PACK 22 ct (48535,
  14B). No Wegmans fruit snack is named Mixed Berry online; Tropical is 55823.
- **Oreos (family size, 15A):** Original 902913 ("regular Oreos"), Golden 902917
  ("vanilla Oreos"), Chocolate Creme 902919, Golden Double Stuf 902914. 902915 is
  Double Stuf chocolate and 902918 is Lemon, not the original.
  Ellie picks the flavors. Every Oreo card gets the `fun` class.
  The fruit snack card carries no note.
- **Oreos:** Never Thins. Always the standard-thickness cookie, whatever the
  flavor. Pick the full-size even when only the Thins show as in stock — the
  standard version is worth a look on the shelf rather than an automatic
  substitution.

**Pantry & baking**
- **Table salt:** Morton Salt, 26 oz (124524, 16B). No McCormick table salt.
- **White panko:** Wegmans Plain Panko Breadcrumbs, 8 oz (58782, 11B)
- **Mike's mayonnaise:** Mike's Amazing Real Mayonnaise, 30 fl. oz. (939968, 12B);
  the 22 oz (939969) sits alongside
- **Everything bagel seasoning:** Wegmans Everything Bagel Seasoning Shak'r,
  3.2 oz (48460, 16B right side, section 10). No McCormick version is listed
- **Olive oil:** Cobram Estate Extra Virgin California Robust Flavor, 25.4 fl. oz.
  (968595, 11B right side, section 13) — not the store brand. Wegmans 100%
  California Extra Virgin, 33.8 fl. oz. (49125, 11B) is the fallback
- **Vegetable oil:** Wegmans Vegetable Oil, 48 fl. oz. (31185, 16B right side,
  section 13). 32 oz is 31197; the gallon is 31194
- **Vanilla extract:** McCormick All Natural Pure, 4 fl. oz.
- **Chocolate chips:** Toll House (Nestle) Semi-Sweet Mini, 10 oz (929322, 16B) — not
  store brand. Also the pick for "mini semi sweet chocolate"
- **Pumpkin purée:** Wegmans 100% Pumpkin, Solid Pack, 15 oz (85952, 16B). Organic
  15 oz is 34564; the 29 oz can is 85955
- **Peanut butter:** Wegmans Organic Creamy p.b., FAMILY PACK 2 x 40 oz (40963, 15B)
- **Sponges:** Wegmans Heavy Duty Scrub Sponges, FAMILY PACK 9 ct (57202, 18B), the
  green ones
- **Honey:** Squeeze bottle format — Wegmans Near Our Stores Wild & Raw, 12 oz
  (47842, aisle 15B)
- **Pizza sauce:** Wegmans Pizza Sauce — the Prepared Foods fresh tub sold by weight,
  NOT the jarred aisle 11B versions (Smooth, Amore, Organic)
  — Wegmans Pizza Sauce, Avg. 1 lb (747615)
- **Chocolate cake mix:** Betty Crocker Super Moist Chocolate Fudge, 13.25 oz
  (912656, 16B). Devil's Food (912657) and Triple Chocolate Fudge (912563) sit alongside
- **Black icing:** Wilton Icing Writer Black Decorating Tube, 1 oz (701986, 16B) for
  lettering; the 4.25 oz Wilton Black Decorating Icing is 733546
- **Powdered sugar:** Wegmans Confectioners' 10-X, 2 lb (55590, 16B)
- **Brown sugar:** Wegmans Light Brown Sugar, 32 oz (55588, 16B right side, section 8).
  Dark brown, same size, is 55587
- **Pound cake mix:** Betty Crocker Pound Cake Mix, 16 oz (23497, 16B left side,
  section 4). Krusteaz Classic, 16.5 oz (909609, 16B) is the fallback
- **Apple cider:** Wegmans Apple Cider, 64 fl. oz. (50903, Produce, refrigerated).
  The gallon is 50902
- **"RIP cookies" (graveyard-cake tombstones):** Lotus Biscoff Cookies, 8.8 oz
  (968142, 15A); Goya Lady Fingers, 7 oz (595244, 10B) is the alternative. Nothing
  called "Kingsmen" is listed online
- **Pizza dough:** Wegmans White Pizza Dough, 28 oz (62446, Prepared Foods)
- **Dish soap:** Wegmans Lemon Scent Dish Detergent, 24 fl. oz. (62665, 18B)
- **Chipotle salsa:** Wegmans Roasted Chipotle Salsa
- **Chunky salsa:** Tostitos Chunky Salsa, Medium
- **Aluminum foil:** Largest store-brand roll (Wegmans, 200 sq. ft.)

**Meat**
- **Chicken breast:** Individually wrapped beats a bulk family pack — portions
  thaw one at a time. Wegmans Chicken Breast Cutlets, Perfect Portion, 8 Pack,
  FAMILY PACK (8 x 6 oz, id 51129). Note these are cutlets; Cherry Hill carries
  no individually wrapped WHOLE breast, so the tradeoff is cut vs. packaging.

**Frozen**
- **Battered fish:** Gorton's Beer Battered Fish Fillets, 18.2 oz
- **Mixed berries:** Wegmans Frozen Mixed Berries, FAMILY PACK, 48 oz (45977,
  08B left side, section 13, $8.99)
- **Acai:** Wegmans Organic Frozen Acai Chunks

**Produce**
- **Sliced apples:** Wegmans Organic Apple Slices, 5 Snack Packs (58110)
- **Limes:** Large Fresh Limes, loose by the each (92646, $0.39). The 32 oz
  Wegmans Limes, Bagged (39667, $3.99) can be cheaper; the card notes it
- **Bananas:** Sold by the each, bought by the bunch
- **Caesar salad bag:** Wegmans Classic Caesar Salad Kit, 15.87 oz (59426, Produce,
  $4.99). It's the bagged one. The plain "Wegmans Caesar Salad Kit" (58714, same price)
  is a plastic clamshell ("long-lasting", greenhouse greens), so don't use it. Light
  (56118) and Amore (54097) sit alongside
- **Arugula:** Wegmans Baby Arugula Salad, 5 oz (17718, Produce). Organic 5 oz is
  34977; Organic FAMILY PACK 11 oz is 39412
- **Corn:** Fresh ears, sold per ear (Wegmans Sweet Corn, 1 each)

**Beverages**
- **Diet Coke:** 10 pack of mini cans, Diet Coke Soda Cans 10 x 7.5 fl. oz.
  (680698, 18A left side, section 3)
- **Ginger ale:** Canada Dry, 12 x 12 fl. oz. cans (89438, 18A). Wegmans makes only
  a 4 pack of bottles (52503, 17A)
- **Mini ginger ale cans:** Canada Dry Ginger Ale, Mini, 10 x 7.5 fl. oz. (694541,
  18A right side, section 8). No Wegmans-brand mini; Zero Sugar minis are 808486
- **Orange Gatorade:** Gatorade Orange Thirst Quencher, 8 x 20 fl. oz. (182419,
  17A right side, section 3). 6 x 12 oz is 333614 (section 2); single 28 oz is 875241
- **White grape juice:** Wegmans Organic 100% White Grape Juice, 64 fl. oz. (20611,
  13B left side, section 13). No non-organic Wegmans plain white grape is listed;
  Welch's 64 oz (74773) is in section 12
- **Protein shakes:** means the Core Power 26g chocolate 12 pack (769635, 03B)

### Known Cherry Hill Stock Limits

Verified constraints — do not waste searches rediscovering these:
- No pre-sliced cheddar SKU exists. Only Pre-Sliced White/Yellow American are
  packaged; cheddar must come from the deli counter.
- Packaged gouda blocks top out at 8 oz. Anything larger is deli cut-to-order.
- There is no "Wegmans Select" olive oil line. Searches for it return Lucini
  Premium Select. The California-style store brand is "Wegmans 100% California
  Extra Virgin Olive Oil."
- Velveeta's smallest loaf is 1 lb; no 8 oz.
- Vanilla extract: 4 oz is the largest McCormick/Wegmans size. The only 8 oz is
  Nielsen-Massey at $34.99.
- Only one Wegmans-brand squeeze-bottle honey is stocked.
- No full "French bread" loaf in Fresh Bakery. Everything there is a baguette
  form (French Baguette 12 oz, Sliced French Baguette, Demi, Multigrain Demi).
  The only items literally named "French Bread" are packaged or frozen. A
  request for French bread means the Wegmans French Baguette.
- Cookie Crisp comes in one box size, 10.6 oz (770696, aisle 14B).
- Core Power has no 4 pack. The only multipack is a 12 x 14 fl oz case
  (26g Chocolate 769635, aisle 03B); singles sit separately in 05B. The list
  uses the 12 pack (qty 1), not singles.
- Wegmans makes no zipper sandwich bag. The store brand is Press & Close Top
  Sandwich Storage Bags (90 ct, 53353, aisle 19A); Ziploc sits alongside. A
  request for Wegmans zipper sandwich bags means the Press & Close ones.
- "Prepared food" corn bread is the in-store Wegmans Corn Bread in Fresh Bakery
  (Large 17 oz 55708, Small 3 oz 55710). Nothing cornbread-like is listed under
  Prepared Foods.
- Plain single-serve hummus cups come in exactly two packs: Classic Original
  12 ct (33152) and Organic Original 4 ct (59686). Everything between is a
  flavored variety. Roasted garlic single-serve exists: Wegmans Roasted Garlic
  Hummus, 4 Mini Packs (63285, Dairy); the Organic version is 62286 (aisle 1A).
- No "garlic Parmesan" finishing butter. A request for garlic finishing butter in
  a green container means Wegmans Organic Garlic & Parsley (44329); the brown
  Garlic Cheese one is 55725.
- Core Power chocolate singles: 26g (769634, 05B) is the standard one; the 42g
  High Protein is a separate item (693242).
- Deli-counter Gouda: Wegmans Classic Dutch Style Mild Gouda (604589, by the lb).
  The packaged sliced Gouda (34674) is an 8 oz pack, not the counter item.
  Mark's pick is neither: it's the pre-sliced Grab and Go bag from the Deli
  ("Wegmans Mild Gouda Cheese", about 0.5 lb, $9.49/lb). It isn't listed online,
  so the card uses Mark's photo, `web/img/gouda-grab-and-go.jpg`. Store-photo
  images live in `web/img/`, cropped, resized to 900 px and stripped of EXIF
  (`magick in.jpeg -auto-orient ... -strip`) so no GPS ships with them.
- Holiday-shaped butter: Keller's Sculptures Butter comes as Turkey Shaped
  (245087) and Christmas Tree Shaped (247069), both 4 oz, $4.99, with no aisle
  ("See Store Associate"). The tree is seasonal: it wasn't listed in late October
  and showed up by November 21. Look for it on the shelf next to the turkey.

### Wegmans Website Navigation
- **Store Location Verification:** At the beginning of each session, confirm the
  selected store is Cherry Hill before trusting any aisle data. Aisle codes are
  store-specific, and the wrong store returns plausible-looking wrong ones.
  - The header's store picker is two `button.selector-button[aria-haspopup="dialog"]`
    elements: a fulfillment mode ("In Store", "Pickup" or "Delivery") and the store
    name. Read the buttons, not the rendered text: at narrow viewports the picker
    drops out of `innerText`, so matching "In Store at …" returns nothing even when
    the store is right.
  - Quick check with `browser_eval`. It should return `"Cherry Hill"`, and it waits
    out the page render because `browser_open` returns before the header exists:
    ```js
    (async () => { for (let i = 0; i < 20; i++) { const s = [...document.querySelectorAll('button.selector-button[aria-haspopup="dialog"]')].map(b => b.textContent.trim()).find(t => t && !/^(In Store|Pickup|Delivery)$/i.test(t)); if (s) return s; await new Promise(r => setTimeout(r, 500)); } return null; })()
    ```
    `null` means the header never rendered, not that the store is wrong. Reload and
    run it again before changing anything. The same wait applies to any
    `browser_eval` that reads search results.
  - The integrated browser keeps its cookies between sessions, so Cherry Hill
    normally sticks. If it shows another store (it once defaulted to Harrison, NY),
    click the store-name button in the header, type `Cherry Hill, NJ` into "Enter City or
    Zip", and press Select on the Cherry Hill (2100 Route 70 West) row. Reload and
    re-check the header.
    Typing the zip `08002` into that field (character by character, so the
    input events fire) lists Cherry Hill second, right under the current store.
    The browser fell back to Harrison again in November 2026, so always check.
- **Search URL:** use `https://www.wegmans.com/shop/search?query=<url-encoded+terms>`.
  The older `https://www.wegmans.com/search?q=...` form is dead and returns
  "This page is no longer available" — an error page that is easy to mistake for
  a product that isn't carried.
- **"May not be available" badge:** ignore it. It renders on most listings while
  signed out, so it says nothing about Cherry Hill stock. The aisle code shown
  alongside it IS store-specific and trustworthy.
- Product image URLs typically follow pattern: `https://images.wegmans.com/is/image/wegmanscsprod/{PRODUCT_ID}_PrimaryImage`
- Search results show department information directly on product cards
- Product detail dialogs may show additional aisle information
- **Product Sizing/Packaging:** When searching for multi-packs, family packs, or box quantities:
  - Wegmans labels multi-item packages as "ct" (count) in search results
  - Example: A box of 6 items appears as "6 ct"
  - When user requests "6 pack" or "family pack", look for products labeled with "ct" in the name
  - Common formats: "6 ct", "12 ct", "24 ct", etc.

### Context Management
- Use sub-agents (via the Task tool) for individual product searches to prevent token bloat
- Each sub-agent should return structured data: `{product_name, image_url, aisle_info}`
- **CRITICAL: NEVER batch HTML updates!** The main agent MUST update `web/index.html` immediately after EACH product lookup completes
- **Run lookups concurrently, but gently:** spawn sub-agents in a single message,
  each in its own browser tab. Wegmans' Akamai bot protection returns "Access
  Denied" (403) for the whole browser once traffic spikes: four tabs searching at
  once tripped it within a minute. Keep it to two tabs at most, have each pause
  ~20-30 s between searches, and prefer typing into the header search box over
  loading `/shop/search` URLs directly. One serial tab pacing itself this way ran
  six lookups without a single block. If a block hits, stop all Wegmans traffic
  for a few minutes before retrying
- Use TodoWrite tool to track progress through all product lookups
- **Use the integrated browser:** Wegmans lookups go through the session's built-in
  browser tools (`browser_open`, `browser_content`, `browser_eval`, `browser_click`,
  `browser_type`, `browser_screenshot`), not the `agent-browser` CLI. Do not use
  `agent-browser` or its `.agent-profile` anymore.
  - `browser_open` the search URL, then pull names, ids, image URLs, and aisle
    codes with `browser_eval` or a scoped `browser_content` selector rather than
    dumping the whole page into context
  - The human can watch this tab live, so it doubles as a record of what was checked
  - One tab per sub-agent: each opens its own with `browser_open` and
    `new_tab: true`, passes that tab number on every later browser call, never
    touches another tab, and closes its tab with `browser_close_tab` when done.
    Without an explicit `tab` the tools act on the lowest open tab, so parallel
    agents would steer each other's page
  - If a sub-agent turns out not to have the `browser_*` tools, the main agent
    does that lookup itself in its own tab. Keep the extraction just as narrow
    so the main context stays small

### MANDATORY Workflow for Product Updates
**YOU MUST FOLLOW THIS EXACT SEQUENCE - NO EXCEPTIONS:**
1. Spawn one sub-agent per product, all at once, each in its own tab
2. As EACH sub-agent returns, IMMEDIATELY update `web/index.html` with that product (do NOT wait for the others)
3. Mark that todo as complete
4. Repeat step 2 as the remaining sub-agents finish

**NEVER wait for all lookups and then update HTML in one pass. ALWAYS update HTML as each individual lookup returns.**

### HTML Output Format
The final grocery list should be saved to `/Users/markhuot/Sites/groceries/web/index.html`.

**Important:** All updates should ALWAYS be made to `web/index.html`. This is the canonical grocery list file.

The HTML file structure:
- Products displayed in a responsive grid layout
- Products ordered by aisle/department (numeric aisles first in ascending order, then departments alphabetically)
- Products from the same aisle/department grouped together
- Each product card displaying:
  - Product image (from Wegmans)
  - Product name with quantity/weight prefix (e.g., "1 Bacon", "1lb Gruyère cheese", "4 Butter Potatoes")
  - Aisle/department information
- Print-friendly styling
- Clean, modern design

**Check-off state (important when adding or editing products):**
Every `<div class="product">` carries a `data-uid` attribute holding a UUID. The
page stores the set of checked UUIDs in `localStorage` under
`groceries.checked.v1`, so a half-finished list survives a reload mid-shop.

- When adding a product, generate a fresh UUID for it:
  `node -e 'console.log(require("crypto").randomUUID())'`
  and write it as `<div class="product" data-uid="...">`.
- Never reuse or renumber an existing card's UUID — that transfers someone's
  checked state to a different item.
- To reset the whole list so every card shows as unchecked ("roll the UIDs"),
  give every card a fresh random UUID at once. Mark asks for this when starting
  a new shop; it is the one time replacing existing UUIDs is right.
- Removing a product is safe. The page prunes stored UUIDs that no longer match
  a card on the next save.
- A card that ships without `data-uid` still works: the script falls back to a
  hash of the product name. Prefer a real UUID so a renamed item keeps its state.

**Quantity Format:**
- Quantity can represent number of items (e.g., "1", "2", "4") or weight (e.g., "1lb", "2lbs")
- Format: "[Quantity/Weight] [Product Name]"
- Examples: "1 Bacon", "1lb Cheddar Cheese", "2 Wegmans Organic Raspberry Lemonade"

### Updating Products
When user requests changes to existing products:
1. Spawn new sub-agents to look up the updated products (same process as initial lookup)
2. Spawn a separate sub-agent to update the `web/index.html` file with the new product information
3. Remove entire category sections if all products in that category are removed

**Important:** 
- Both product lookups AND HTML updates should be performed in sub-agents to keep the main agent's context clean and prevent token bloat
- Always update `web/index.html` - this is the only grocery list file that should exist

## Deployment

The grocery list is hosted on Vercel as a static site. No build step, no framework —
`web/index.html` is served directly at the root.

**Project:** `mark-huots-projects/groceries`
**Production URL:** https://groceries-five-snowy.vercel.app
**Dashboard:** https://vercel.com/mark-huots-projects/groceries

### One-time setup (new machine)

```sh
bun add -g vercel     # or: npm i -g vercel
vercel login          # interactive; use the account that owns mark-huots-projects
vercel link --yes --scope mark-huots-projects --project groceries
```

`vercel link` writes `.vercel/project.json` and pulls a `.env.local`. Both are gitignored.

### Deploying

```sh
vercel deploy --cwd /Users/markhuot/Sites/groceries         # preview URL, safe for checking a change
vercel deploy --prod --cwd /Users/markhuot/Sites/groceries  # publishes to the production URL above
```

Deploy after updating `web/index.html`, not before — the CLI uploads the working
directory as-is, so uncommitted edits ship.

**Always pass `--cwd`.** Vercel picks its project from the working directory, and
`web/` looks like a perfectly good project root to it. Deploying from inside
`web/` — easy to end up in after starting a local server there — silently creates
a *second*, unlinked Vercel project named `web` and ships the list to a URL
nobody is watching. `--cwd` pins the target to the linked `groceries` project no
matter where the shell happens to be sitting.

Check `Deploying <name>` in the CLI output before trusting a deploy: it must say
`groceries`.

**Node comes from fnm.** The `vercel` CLI is a bun global with a node shebang, and
non-interactive shells have no `node` on PATH (`env: node: No such file or
directory`). Prefix deploy commands with `eval "$(fnm env)" && fnm use default &&`.
The same goes for the UUID one-liner below; `uuidgen | tr A-Z a-z` works without node.

**Deploying from a worktree:** point `--cwd` at the worktree you edited, not the
main checkout. The main checkout doesn't have your edits yet, so deploying it
ships the old list. A fresh worktree has no `.vercel/` link either (it's
gitignored), so copy it in first:
`mkdir -p .vercel && cp /Users/markhuot/Sites/groceries/.vercel/project.json .vercel/`.
Without the link the CLI tries to set up a new project instead of deploying to
`groceries`.

### Verifying a deploy

Deployment Protection is off, so the production URL is publicly readable — no Vercel
login, which is the point when you are checking the list on your phone in the store.

```sh
curl -s https://groceries-five-snowy.vercel.app | grep '<title>'
```

Preview deployments are public too. If that ever needs to change, it is
Settings → Deployment Protection in the dashboard.

### Config files

- **`vercel.json`** — sets `outputDirectory` to `web` so `web/index.html` serves at `/`.
  `framework` is `null`; there is nothing to build.
- **`.vercelignore`** — excludes `.agent-profile` (the old `agent-browser` Chrome
  profile, ~229MB, no longer used but may still sit in the main checkout) plus
  editor and OS cruft. Without it a deploy would upload that whole profile. Leave
  it in place.

### Known gaps

- **No git-push deploys.** `vercel git connect` fails because the GitHub app is not
  authorized on this Vercel account. Connect it from the dashboard under
  Settings → Git if you want pushes to `main` to deploy automatically. Until then,
  deploys are CLI-only.
- **An older deployment exists** under a second Vercel account
  (`mark-5079s-projects`) at the URL from the original manual deploy. It is
  orphaned — nothing here points at it.
