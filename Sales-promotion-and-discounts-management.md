# Sales promotions and discounts

Promotion scheme

<a class="CID10f50fcf-c245-4006-9af1-591f49c686c5" data-sessionid="50987937-02cd-401b-aed6-f927d2111207" data-shapeids="4" data-slideid=""> </a><div>

Criteria category​ | Cust Benefit type​ | Inclusion​ | Exclusion​
-- | -- | -- | --
No Criteria​ | a) Discount percent​​​​​ | a) Discount percent can be defined as % overall or it can be defined by product. If defined by product in the table, that % will be applied.​​If the discount % is not defined at product level but at the header level, any product not defined at product level the header level discount will be applicable.​ | Any product, brand, material Sub-Group can be excluded from the promotional scheme.​
​ | b) Discounted price​ | b) The same rule will be applicable to "discounted price".​ | ​
​ | c) Periodic bonus amount​ | c) In case of Periodic bonus amount​ | ​
Product minimum quantity​ | a) Discount percent​​ | Same to above 'discount percent rule', when the minimum quantity of the product is met​ | ​
​ | b) Discount price​ | Same to above 'discount price rule', when the minimum quantity of the product is met​ | ​
​ | c) Periodic bonus amount​ | Same to above 'bonus amount rule' , when the minimum quantity of the product is met​ | ​
​ | d) Flat rate​ | Flat rate include VAT.​ | ​
Minimum order size amount​ | a) Discount percent​​​c) Periodic bonus amount​ | a) The discount will be calculated on the whole order and be given in the sales order concerned.​​c) The discount will be calculated on the whole order but paid periodically​ | Any product or product group, customer or customer group can be included from the promotion through specific table​
Discount and order size slab rate​ | a) Discount percent​​c) Periodic bonus amount​ | a) The discount amount is calculated based on the sales order amount and % of discount defined.​ | Any specific product can be excluded from the slab rate through the specific table​

</div>

## Flat rate
When the flat rate is selected, the price without VAT is adjusted to keep the price including VAT.



## Monthly Sales Disc
This parameter has two options:
* DISCOUNT_IN_NEXT_INVOICE
* ISSUE_CREDIT_NOTE

This set of parameters is effective only when you have Criteria Category = "CriteriaCategory.MONTHLY_TOTAL_SALES_DISCOUNT" selected. If this option is selected, respective customers' monthly total sales is checked with the minimum amount defined in this promo scheme. If the sales are >= this minimum amount, this module will automatically calculate the monthly sales discount for the customer.

In terms of adjustment of this discount, here is how it works: When DISCOUNT_IN_NEXT_INVOICE is selected, next month's first invoice will be discounted by the monthly sales discount amount calculated.

When the option ISSUE_CREDIT_NOTE is selected, the system will automatically issue credit note (a background nightly job will do.)











