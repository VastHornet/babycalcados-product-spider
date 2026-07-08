[Babycalcados Product Spider](https://apify.com/getdataforme/babycalcados-product-spider?fpr=data)

The **Babycalcados Product Spider** is an Apify Actor that scrapes product details from Babycalcados.com.br. It extracts comprehensive information like product names, prices, stock levels, and categories for children's footwear, perfect for e-commerce data analysis.

## Input Parameters

The Actor requires a JSON input with the following parameters:

| Parameter | Type | Description | Required | Default |
| --- | --- | --- | --- | --- |
| Urls | Array | List of product URLs to scrape (e.g., ["[https://www.babycalcados.com.br/](https://www.babycalcados.com.br/)..."]) | Yes | [] |

Example input:

```
{
  "Urls": [
    "https://www.babycalcados.com.br/babouche-grandene-kids-marvel-new-step-azul-navy-98g57701/p"
  ]
}
```

## Features

- **Detailed Product Scraping**: Extracts product names, prices, stock levels, and categories.
- **Stock Availability**: Provides SKU-specific stock data for inventory tracking.
- **Structured Output**: Delivers clean JSON with product IDs, EANs, and brand details.
- **Efficient and Scalable**: Optimized for fast scraping on the Apify platform.
- **Targeted for Children's Footwear**: Focused on Babycalcados' product catalog.

## Output

The Actor returns a JSON array of product details with the following fields:

```
[
  {
    "pageCategory": "Product",
    "pageDepartment": "Infantil",
    "pageUrl": "http://www.babycalcados.com.br/babouche-grandene-kids-marvel-new-step-azul-navy-98g57701/p",
    "pageTitle": "Babouche Grandene Kids Marvel New Step Azul Navy - td2154",
    "skuStockOutFromShelf": [],
    "skuStockOutFromProductDetail": [
      "70685",
      "70686"
    ],
    "shelfProductIds": [],
    "accountName": "td2154",
    "pageFacets": [],
    "productId": "11127",
    "productReferenceId": "98g57701",
    "productEans": [
      "7900204368384",
      "7900204368407",
      "7900204368377",
      "7900204368391"
    ],
    "skuStocks": {
      "70684": 10,
      "70685": 0,
      "70686": 0,
      "70687": 100,
      "70688": 10,
      "70689": 10
    },
    "productName": "Babouche Grandene Kids Marvel New Step Azul Navy",
    "productBrandId": 2000158,
    "productBrandName": "GRENDENE KIDS",
    "productDepartmentId": 31,
    "productDepartmentName": "Infantil",
    "productCategoryId": 32,
    "productCategoryName": "Babuche",
    "productListPriceFrom": "89.99",
    "productListPriceTo": "89.99",
    "productPriceFrom": "89.99",
    "productPriceTo": "89.99",
    "sellerId": "1",
    "sellerIds": "1"
  }
]
```

## Use Cases

- **E-commerce Monitoring**: Track product availability and pricing for children's footwear.
- **Inventory Management**: Analyze stock levels for specific SKUs.
- **Market Research**: Gather data on product categories and brands for competitive analysis.
- **Price Comparison**: Monitor pricing trends on Babycalcados.com.br.

## Support

For bug reports or custom needs, contact us at **[support@getdataforme.com](mailto:support@getdataforme.com)** or use our contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/).

Please include a clear subject line in your message to help us assist you faster.