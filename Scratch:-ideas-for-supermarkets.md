For supermarkets, recommenders must remind, and not much help discover new products, like in books and movies. In addition, a promotional message _must_ include items previously bought (unlike books...). 

When there are not enough data to use NN or statistical cuts, a simple co-occurrence recommender might suffice, although with a workflow like the following --

1. Products from different manufacturers or in different formats must be aggregated. For example, "Pampers 10kg", "Huggies 5kg" and "Pampers 5kg" must all appear as "diapers"
2. Customers buy each product with different periods. For each product, we need to measure 1) the average period  for all customers and 2) the average period, if available, for each customer
3. Given a customer with the items A, B, C in previous basket, we simply get the corresponding 3 columns in the co-occurrence matrix and sort them descending. The first row will be A, B, C, the second raw say E, F, G.
4. If we want to recommend 3 products we'll take A, B, C, D, E, F, G and look at when the customer last bought each product, and if it has been previously recommended and bought.
5. Products recommended and not bought a certain number of times have to be inserted in a "no-list" for such user and excluded
6. For each products we check when the customer bought them last time and weight them with floor( (today - last_purchase)/ period) where period is the "personal" period of purchase for such product for this customer or, if not available, the global one.
7. Once we have taken out items in the no-list and sorted by the period-weight, we'll have something like "diapers, milk, wine, cheese". It's up to the super-market to decide which specific brand / format must be recommended.
