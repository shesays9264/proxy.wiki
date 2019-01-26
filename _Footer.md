{
	"job": {
		"setting": {
			"speed": {
				"channel": 64
			}
		},
		"content": [{
			"reader": {
				"name": "mysqlreader",
				"parameter": {
					"username": "username",
					"password": "password",
					"connection": [{
						"querySql": [
							"SELECT sw.receive_code AS receiveCode FROM table sw WHERE sw.enabled_flag = 1;"
						],
						"jdbcUrl": [
							"jdbc:mysql://ip:3306/fms"
						]
					}]
				}
			},
			"writer": {
				"name": "elasticsearchwriter",
				"parameter": {
					"endpoint": "http://ip:9200",
					"index": "fms_approve",
					"accessId": "admin",
					"accessKey": "1111",
					"cleanup": false,
					"discovery": false,
					"batchSize": 5000,
					"splitter": ",",
					"column": [{
							"name": "id",
							"type": "id"
						},
						{
							"name": "id",
							"type": "string"
						}
					]
				}
			}
		}]
	}
}