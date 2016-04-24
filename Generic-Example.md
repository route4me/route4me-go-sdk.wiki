You can use SDK's wrapper to execute requests to route4me service.
Creating and passing structs with `http` tag on parameters will result in those parameters being placed in the QueryString.
```go
client := &route4me.NewClient("11111111111111111111111111111111")
parameters := &struct{
	Limit int `http:"limit"`
	Offset int `http:"offset"`
}{
	Limit: 10,
	Offset: 5,
}
response := &routing.DataObject[]{}
err := client.Do(http.MethodGet, "/api.v4/route.php", parameters, response)
if err != nil {
	//handle errors
	return
}
//Do something with data object
```