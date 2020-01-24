## Assumptions

The estimate below assumes:

-   500 users in the tenant
-   Each user performs 5 profile updates per month
-   Each user uses messaging extension search up to 20 times per month

## SKU recommendations
The recommended SKU for a production environment is:

 - App Service: Standard (S1)
 
## [](/wiki/costestimate#estimated-load)Estimated load

**Data storage**: up to 1 GB usage of azure table storage and up to 1 GB usage of azure blob storage.

**Table data operations**:
- Storage is used to maintain the state of user profile activity information which eventually is used to refresh profile card.
- Total number of read calls in storage = 500 users * 5 profile updates/user/month = 2500 profile updates/month.
- Total number of write calls in storage = 500 users * 5 profile updates/user/month = 2500 profile updates/month.

**Blob data operations**:
- Blob stores bot state to check whether welcome card is sent to the user. Blob storage has container name as "bot-state".
- Total number of read calls in storage = 500 users * 1 welcome message = 500 operations (occurs just once during application installation)

## Estimated cost
**IMPORTANT:**  This is only an estimate based on the assumptions above. Your actual costs may vary.

Prices were taken from the  [Pricing](https://azure.microsoft.com/en-us/pricing/) on 23 January 2020, for the West US 2 region.

Use the  [Azure Pricing Calculator](https://azure.com/e/0d63cab8e31b4efb9d90d8619c7105ca)  to model different service tiers and usage patterns.

| Resource | Tier |Load|Monthly price|
|--|--|--|--
| Bot Channels Registration | F0 |N/A|Free
| App Service Plan|S1|744 hours|$74.40
| App Service (Messaging Extension)| -|  |(charged to App Service Plan)|
| Application Insights|-|< 5GB data|(free up to 5 GB)
| Storage account (Table)| Standard_LRS|< 1GB data, 5,000 operations|  $0.05 + $0.01 = $0.06 |
| Storage account (Blob) | Standard_LRS |< 1GB data, 5,000 write operations, 5,000 read operations | $0.05 |
|**Total**|||**$74.52**|