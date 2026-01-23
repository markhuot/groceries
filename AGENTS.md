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
   - Open a new tab per-sub-agent and make sure you are only interacting with your specific tab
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
- **Mayonnaise:** Prefer jar packaging over squeeze bottles
- **Salami:** Prefer "Wegmans Italian Classics Uncured Genoa Salami"
- **Raspberry Lemonade:** Prefer "Raspberry Lemonade" not "Lemonade with Raspberry"
- **Spices:** Prefer McCormick brand

### Wegmans Website Navigation
- Location is pre-set to Cherry Hill, NJ
- Use ChromeDevTools MCP for browser automation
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
- Main agent should compile all results into final HTML output
- **Important:** Wegmans limits concurrent traffic - process products sequentially (one at a time), not in parallel
- Use TodoWrite tool to track progress through all product lookups

### HTML Output Format
The final grocery list should be saved to `/Users/markhuot/Sites/groceries/grocery-list.html`.

**Important:** All updates should ALWAYS be made to `grocery-list.html`. This is the canonical grocery list file.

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

**Quantity Format:**
- Quantity can represent number of items (e.g., "1", "2", "4") or weight (e.g., "1lb", "2lbs")
- Format: "[Quantity/Weight] [Product Name]"
- Examples: "1 Bacon", "1lb Cheddar Cheese", "2 Wegmans Organic Raspberry Lemonade"

### Updating Products
When user requests changes to existing products:
1. Spawn new sub-agents to look up the updated products (same process as initial lookup)
2. Spawn a separate sub-agent to update the `grocery-list.html` file with the new product information
3. Remove entire category sections if all products in that category are removed

**Important:** 
- Both product lookups AND HTML updates should be performed in sub-agents to keep the main agent's context clean and prevent token bloat
- Always update `grocery-list.html` - this is the only grocery list file that should exist
