Routing service is the main service you will use. It provides a wrapper for most of the route4me functionality:
- Managing(running, updating, removing, fetching) optimizations
- Managing(adding, updating, removing, fetching) routes

## Creating Service

```go
import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/routing"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &routing.Service{Client: client}
}
```

## Addresses
Examples written below assume that you have an []*Address under `addresses` variable. It's a recurrent theme.
You can find the struct definition [here](https://github.com/route4me/route4me-go-sdk/blob/master/routing/address.go). Member names should be self-descriptive. If something's unclear leave an issue or contact support.

## Routes

### Getting Route

In order to get a route you need its ID (`route-id`). Not specifying the ID field will result in an error being returned.

```go
route, err = service.GetRoute(&RouteQuery{ID: route-id})
if err != nil {
	//handle errors
	return
}
```

### Getting Team Routes

```go
routes, err := service.GetTeamRoutes(&RouteQuery{Limit: 10, Offset: 5})
if err != nil {
	//handle errors
	return
}
//do something with routes
```

### Getting Route ID from `Optimization Problem ID` (`problem-id`)

```go
routeID, err := service.GetRouteID("problem-id")
if err != nil {
	t.Error(err)
	return
}
//Do something with routeID
```

### Deleting Routes

In order to delete routes You need to know their ids (`route-id`). You can fetch them by calling [`GetTeamRoutes()`](https://github.com/route4me/route4me-go-sdk/wiki/Routing-Service#getting-team-routes).

```go
routes, err = service.DeleteRoutes([]string{"route-id"})
if err != nil {
	//handle errors
	return
}
```

## Optimizations

### Run

#### Multiple



You can look at service's [test file](https://github.com/route4me/route4me-go-sdk/blob/master/routing/routing_test.go) for more implementation details.
