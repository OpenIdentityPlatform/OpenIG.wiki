```
{
	"name": "10-api",
	"condition": "${matches(request.uri.path, '^/api')}",
	"monitor": true,
	"timer": true,
	"handler": {
		"type": "Chain",
		"config": {
			"filters": [
				{
					"type": "TokenTransformationFilter",
					"config": {
						"openamUri": "${system['openam']}",
						"realm": "/staff",
						"instance": "jwt",
						"from": "OPENAM",
						"to": "OPENIDCONNECT",
						"idToken": "${request.headers['Authorization'][0]}"
					}
				},
				{
					"type": "HeaderFilter",
					"config": {
						"messageType": "REQUEST",
						"remove": [
							"Authorization"
						]
					}
				},
				{
					"type": "ConditionalFilter",
					"config": {
						"condition": "${not empty contexts.sts.issuedToken}",
						"delegate": {
							"type": "HeaderFilter",
							"config": {
								"messageType": "REQUEST",
								"add": {
									"Authorization": [
										"Berear ${contexts.sts.issuedToken}"
									]
								}
							}
						}
					}
				}
			],
			"handler": {
				"type": "DispatchHandler",
				"config": {
					"bindings": [
						{
							"handler": "ClientHandler",
							"capture": ["filtered_request"],
							"baseURI": "${system['endpoint.api']}"
						}
					]
				}
			}
		}
	}
}
```