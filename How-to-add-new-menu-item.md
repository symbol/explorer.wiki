You can configure **Add** or **Remove** items on the [menu.json][menu.json]


```json
{
    "items": [
        { "to": "/", "text": "home", "icon": "IconHome" },
        { "to": "/blocks", "text": "blocks", "icon": "IconBlocks" },
        { "to": "/transactions", "text": "transactions", "icon": "IconTransactions" },
        { "to": "/accounts", "text": "accounts", "icon": "IconAccounts" },
        { "to": "/namespaces", "text": "namespaces", "icon": "IconNamespaces" },
        { "to": "/mosaics", "text": "mosaics", "icon": "IconMosaics" },
        { "to": "/nodes", "text": "nodes", "icon": "IconNodes" },
        { "to": "/statistics", "text": "statistics", "icon": "IconStatistics" }
    ]
}
```

Name  | Type  | Description
---|---|---
to | string | link for directions to the target path.
text | string | display name on the menu.
icon | string | Icon for a menu item, you can configure the [menu icon][Menu Components].


[menu.json]: https://github.com/nemgrouplimited/symbol-explorer/blob/63d6b6a819c12b08b453e258beaeed689e389464/src/config/menu.json#L2
[Menu Components]: https://github.com/nemgrouplimited/symbol-explorer/tree/main/src/components/menu

