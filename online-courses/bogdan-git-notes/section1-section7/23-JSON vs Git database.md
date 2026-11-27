Hash is generated based on input.

JSON - JavaScript Object Notation

JSON is a format with key value pairs used for data exchange between different servers. For ex., you can retrieve some data via API from server to web browser or you can send data from database in JSON format to another server and so on. Keys should be unique in JSON.

```json
{
	"id": "1234567",
	"name": "Mike",
	"age": 25,
	"city": "New York",
	"hobbies": ["Skateboarding", "Running"]
}
```

Git also stores keys and values and keys in git is equal to hash of each object. Folder name + File name = hash of the file. In JSON, it is possible to have the same values in different key value pairs. In git, it is not possible. It is because key in git is generated based on value. Git database is a set of key value pairs.