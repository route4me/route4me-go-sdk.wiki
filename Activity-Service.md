Activity service let's you fetch events associated routes.

## Creating Service

```go
import (
	"github.com/route4me/route4me-go-sdk"
	"github.com/route4me/route4me-go-sdk/activity"
)

func main() {
	client := route4me.NewClient("your-api-key")
	service := &activity.Service{Client: client}
}
```

## Endpoints

### Getting activities

In order to fetch activities of a specific route you need to know it's `route-id`.

```go
activities, err := service.Get(&activity.Query{RouteID:"route-id"})
if err != nil {
	t.Error(err)
}
//do something with activities, it's []Activity
```

You can look at service's [test file](https://github.com/route4me/route4me-go-sdk/blob/master/activity/activity_test.go) for more implementation details.
