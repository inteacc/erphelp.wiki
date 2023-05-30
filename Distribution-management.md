## Delivery order

A delivery order is created from a Sales Order. 

A sales order can be converted into a delivery order only when the sales order is not blocked due to credit control. It has to be released before proceeding to the next step if the credit check is configured at the Sales order level.

<img width="1788" alt="image" src="https://github.com/inteacc/inteaccerphelp/assets/96451852/b99a7fe0-0aaf-480a-99f0-c02f087b3b99">

There are different columns in a delivery order:
* Base quantity is the sales order quantity in the base unit of measure
* Quantity used is the sum of quantity picked/issued to the customer from the DO quantity
* Quantity available is a current on-hand stock that is available to promise. 
* Quantity is the quantity of this DO. 
* Balance quantity is Base quantity - DO quantity except current DO qty.

## Inventory replenishments
The plan for replenishment of inventory at DCs can be generated automatically, thanks to the DRP engine.
Here is how it works:
1. Create a Stock Transfer request, fill the header info only and save it. It will close the detail view of the screen back to list view. In the list view, select the respective transfer request and click on "run DRP". Once DRP execution is complete, you can open the detail view where you will see all the materials and their details balances, and quantity requested. You can then submit it.

2. After the requester DC submits the STR, it automatically appears visible to the supplying warehouse. The supplier warehouse then review and generate the STO (Stock transfer order) which is then used the warehouse operational team to issue goods transfer to the requester DC/Warehouse.

3. Requester and supplier warehouse both will have a complete visibility of requests, orders, delivery, in-transit and receipts of stock being transferred

## Configuration
### Replenishment plan of regional distribution centres
Update the Distribution config with the parameters below for all relevant DCs: