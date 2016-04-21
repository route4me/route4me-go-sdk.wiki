Zones service let's you manage Avoidance Zones on your route4me account.

## Creating Service

```go
import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/zones"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &zones.Service{Client: client}
}
```

## Endpoints

### Adding zone

Territory shapes are specified [here](https://github.com/route4me/route4me-go-sdk/blob/master/zones/models.go#L22)

```go
zone := &zones.AvoidanceZone{
	Name:  "Some zone",
	Color: "beeeee", //hexadecimal color
	Territory: Territory{
		Type: zones.Circle, //Type of an area
		Data: []string{"37.569752822786455,-77.47833251953125", "5000"},
	},
}
newZone, err := service.Add(zone)
if err != nil {
	//handle errors
	return
}
```
### Getting zones

By specifying `DeviceID` member in `Query` struct you can filter avoidance zone returned.

```go
zones, err := service.GetAll(&Query{})
if err != nil {
	//Handle error
	return
}
//do something with zones, it's a []AvoidanceZone
```

### Getting zone

To get a specific zone you have to obtain its `zoneid` first.

```go
zone, err := service.Get(&Query{ID: "zoneid"})
if err != nil {
	//handle error
	return
}
//do something with the zone
```

### Deleting zone

To remove a specific zone you have to obtain its `zoneid` first.

```go
success, err := service.Delete(&Query{ID: "zoneid"})
if err != nil || !success {
	//handle issues
	return
}
```

### Updating zone

To update a specific zone you have to obtain its `zoneid` first.
Update overrides the previous entry based on the aforementioned `zoneid`.

```go
zone := //get zone using Get, GetAll or constructing yourself.
contact, err := service.Update(zone)
if err != nil {
	t.Error(err)
	return
}
```

You can look at service's [test file](https://github.com/route4me/route4me-go-sdk/blob/master/zones/zones_test.go) for more implementation details.
