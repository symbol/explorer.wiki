Explorer is allowed to update the node list.

To configurate file `/src/config/setup.json` 

**Note:** `/src/config/setup.json` will auto-generate from [setup.json.mt](https://github.com/nemfoundation/symbol-explorer/blob/master/src/config/setup.json.mt) once you start your project.

## Update Node endpoint

```json
"peersApi": {
 "defaultNode":"http://api-explorer-01.eu-west-1.testnet-0951-v1.symboldev.network:3000",
 "nodes": [
		"http://api-explorer-01.eu-west-1.testnet-0951-v1.symboldev.network:3000",
		"http://api-01.us-west-1.testnet-0951-v1.symboldev.network:3000"
	  ]
}
```

Edit `peersApi.nodes` array to set up the custom node list.

Set `peersApi.defaultNode` property to the default node url.
