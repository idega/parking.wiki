| Nr. | HTTP method | URI | Explanation | Parameters | Example | Request (JSON) | Response (JSON) |
|-----|-------------|-----|-------------|------------|---------|----------------|-----------------|
| 1 | GET | /mobile/login | User authentication | Query: `username`; <br /> Query: `password` | http://parking5.sidan.is/mobile/login/?username=USER_NAME&password=PASSWORD | None | [JSON](https://raw.github.com/idega/parking/master/resources/json-examples/response/nr-1-authentication.json) |
| All other URIs start with `/parking/api/1.0` |
|-----|-------------|-----|-------------|------------|---------|----------------|-----------------|
| 2 | GET | /meters | Returns all meters | Header: `Authentication` | http://parking5.sidan.is/parking/api/1.0/meters | None | JSON |