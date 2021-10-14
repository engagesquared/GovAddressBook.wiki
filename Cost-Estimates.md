**IMPORTANT:** This is only an estimate. GovAddressBook has been priced for a proof-of-concept situation however could scale up for production amounts, pending forecasted usage.

Your actual costs may vary. Prices listed in AUD.

Prices were taken from the [Azure Pricing Overview](https://azure.microsoft.com/en-us/pricing/) on 13 October 2021, for the Australia East region.

Use the [Azure Pricing Calculator](https://azure.com/e/5947a260f6ca4b3aa916f6ec3035fa4f) to model different service tiers and usage patterns.

Resource                                    | Tier          | Load              | Monthly price
---                                         | ---           | ---               | --- 
Azure Cognitive Search                      | Basic         | 1 Unit x 744 Hours| $103.17
App Service Plan                            | S2            | 744 hours         | $257.42
App Service (Teams App + External API)      | -             |                   | (charged to App Service Plan) 
Azure Function                              | Consumption   | 10000 executions  | (free up to 1 million executions)
SQL Database                                | Standard S0 DTU | 744 hours       | $22.66
Application Insights                        | -             | < 5GB data        | $2.20
**Total**                                   |               |                   | **$385.49**
