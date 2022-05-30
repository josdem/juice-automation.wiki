Scenario: Get a beverage from categories as [DTO](https://en.wikipedia.org/wiki/Data_transfer_object)

```gerkin
Given A list of categories: https://webflux.josdem.io/categories/en
When I select any category
Then I validate that all beverages under the selected category are listed: https://webflux.josdem.io/categories/5/beverages
And I validate I can select a single beverage: https://webflux.josdem.io/beverages/85\
```

```gerkin
Scenario: Get a beverage from categories as [JsonNode](https://en.wikipedia.org/wiki/Jackson_(API))
Given A list of categories: https://webflux.josdem.io/categories/en
When I select any category
Then I validate that all beverages under the selected category are listed: https://webflux.josdem.io/categories/5/beverages
And I validate I can select a single beverage: https://webflux.josdem.io/beverages/85
```